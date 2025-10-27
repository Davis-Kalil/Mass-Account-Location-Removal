# **Reliability & Error Handling --- Location Editor Automation**

### **Purpose**

This document details the reliability systems, error-handling logic, and
data protection mechanisms built into the **Location Editor
Automation**.\
Its goal is to demonstrate how the workflow maintains stability and
accuracy while integrating live data from multiple APIs (Google Ads,
internal CRM, and Google Sheets).

## **1. Design Philosophy**

Reliability was a core design principle from the start.\
The automation operates across hundreds of campaigns, so it must:

-   **Handle inconsistent data gracefully\
    > **

-   **Prevent destructive edits** (false location removals)

-   **Recover automatically from transient API or data issues\
    > **

-   **Log all issues transparently** for QA review

This makes the system production-safe for high-frequency use in
multi-account advertising environments.

## **2. Error Taxonomy**

Each failure type is standardized under \_errorType to simplify
debugging and reporting.\
Below is the current taxonomy used across workflow branches:

  ------------------------------------------------------------------------
  **Error Type**     **Meaning**       **Typical Cause** **Action Taken**
  ------------------ ----------------- ----------------- -----------------
  NO_OUTPUT          Expected node     API returned an   Logs placeholder
                     produced no data  empty array or    row with
                                       timeout           \_errorType

  NO_JSON_BLOCK      Upstream node     Broken response   Skips entry and
                     sent invalid JSON or formatting     flags for review
                                       issue             

  PARSE_ERROR        Unable to parse a Unexpected CRM or Records null
                     data block        Ads API payload   object with
                                                         warning

  BAD_CONTENT        Data retrieved    Partial or        Ignored for
                     but missing key   malformed API     safety; not
                     fields            data              processed

  MISSING_CRM_DATA   Campaign found    New campaign,     Flags with
                     but no CRM match  paused, or        \_reason = \"No
                                       deleted customer  CRM match\"

  RATE_LIMITED       API throttling    High query volume Delays node and
                     from Google Ads   during parallel   retries with
                                       runs              backoff

  WRITE_ERROR        Sheet or CRM log  Temporary         Retries
                     write failed      connectivity      automatically;
                                       issue             logs error
                                                         locally
  ------------------------------------------------------------------------

Each error type appears in both the audit log and debug log, ensuring
full traceability.

## **3. Resilience Strategies**

### **A. Defensive Validation**

Every record is validated before being acted on.

-   Missing campaign IDs → automatically excluded

-   Null customer data → skipped with \_errorType = \"MISSING_CRM_DATA\"

-   Non-numeric radius or city errors → sanitized and logged

### **B. Idempotent Execution**

Running the same dataset multiple times yields the same output.

-   Prevents duplicate removals

-   Ensures data consistency between Google Ads and CRM states

### **C. Fallback Chains**

If one data source fails, the workflow continues using the next
available one:

-   Missing CRM → Ads data still processed, but no deletions occur

-   Google Ads timeout → CRM-only verification continues

-   Write failure → Data buffered and reattempted at end of run

### **D. API Retry Logic**

Integrations use incremental retry delays (1s, 3s, 5s, up to 3 attempts)
for transient API errors.\
This avoids unnecessary termination of long-running processes.

## **4. Debug Logging System**

All detected anomalies are written to a dedicated **Debug Logs** tab in
Google Sheets (see example below).\
Each record contains identifiers, timestamps, and diagnostic
information.

  -------------------------------------------------------------------------------------------------
  **Timestamp**          **Campaign   **Customer   **\_errorType**    **\_reason**   **Resolved**
                         ID**         ID**                                           
  ---------------------- ------------ ------------ ------------------ -------------- --------------
  2025-10-20T14:58:00Z   1234567890   1234567890   MISSING_CRM_DATA   No CRM match   FALSE
                                                                      found          

  2025-10-20T14:59:12Z   1234567891   1234567891   RATE_LIMITED       Temporary API  TRUE
                                                                      limit          
  -------------------------------------------------------------------------------------------------

**Debug Log Features:**

-   Automatically clears entries older than 7 days.

-   Each run appends new results chronologically.

-   A manual review checkbox (Resolved = TRUE/FALSE) helps QA teams
    > track follow-ups.

**5. Safety Mechanisms**

  -----------------------------------------------------------------------
  **Mechanism**           **Purpose**             **Behavior**
  ----------------------- ----------------------- -----------------------
  Location Removal Guard  Prevents accidental     Skips if location
                          removals                shared by multiple
                                                  active customers

  Data Consistency Check  Validates cross-source  Confirms
                          integrity               campaign--customer
                                                  linkage before any edit

  Change Preview Mode     Optional dry-run        Allows verification
                                                  before applying updates

  Critical Error Stop     Fails gracefully        Halts only on
                                                  unrecoverable
                                                  structural issues

  Audit Snapshot          Keeps copy of last      Enables rollback if
                          known valid state       unexpected deletions
                                                  occur
  -----------------------------------------------------------------------

## **6. Monitoring and QA**

-   Daily Health Runs: Scheduled tests verify API connectivity and
    > Sheets permissions.

-   Manual QA Review: Analysts can audit flagged records in the Debug
    > Logs tab.

-   Slack/Webhook Integration (optional): Alerts team when error count
    > exceeds defined thresholds.

-   Automated Metrics Tracking: Counts total \_errorType entries and
    > compares against historical averages to detect anomalies.

## **7. CRM and API Reliability**

This workflow interfaces with multiple APIs:

-   Google Ads API for campaign and location data

-   Internal CRM API for financial and account status information

-   Google Sheets API for logging and reporting

-   Each endpoint uses independent authentication, so a single failure
    > cannot compromise the entire run.\
    > This architecture demonstrates practical experience handling
    > multi-API data pipelines reliably and safely.

## **8. Example Error Record**

{

\"timestamp\": \"2025-10-20T14:58:00Z\",

\"campaignId\": \"1234567890\",

\"customerId\": \"1234567890\",

\"\_errorType\": \"MISSING_CRM_DATA\",

\"\_reason\": \"No CRM record found for this campaign\",

\"resolved\": false

}

## **9. Recovery & Reprocessing**

-   Failed entries can be reprocessed manually using a dedicated "Retry"
    > workflow branch.

-   The automation identifies all unresolved \_errorType entries and
    > reattempts the source fetch.

-   Each retry appends a new log row, maintaining full audit history.

**10. Visual Example --- Debug Log Snapshot**

  ------------------------------------------------------------------------------------------------
  **Timestamp**          **Campaign   **Customer   **\_errorType**   **\_reason**   **Resolved**
                         ID**         ID**                                          
  ---------------------- ------------ ------------ ----------------- -------------- --------------
  2025-10-20T14:58:00Z   1234567890   1234567890   NO_OUTPUT         Empty Ads API  TRUE
                                                                     result         

  2025-10-20T14:59:30Z   1234567891   1234567891   BAD_CONTENT       Malformed CRM  FALSE
                                                                     data           
  ------------------------------------------------------------------------------------------------

## **11. Version & Author**

Version: 1.0.0

Last Updated: 2025-10-20

Author: Davis Kalil
