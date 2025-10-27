# **Data Flow --- Location Editor Automation**

### **Purpose**

This document outlines how data moves through the **Location Editor
Automation** workflow --- from initial imports to final outputs. It
provides a clear picture of how campaign, CRM, and geographic data
interact, transform, and produce actionable outputs for downstream
systems.

## **1. End-to-End Overview**

The automation connects three primary data sources:

1.  **Google Ads API** -- Provides campaign and proximity targeting data
    > (campaignId, customerId, location criteria).

2.  **Internal CRM API** -- Supplies customer balance, account status,
    > and assigned service areas.

3.  **Google Sheets Audit Log** -- Records final results for review and
    > team QA.

The workflow consumes this data, compares live customer conditions to
campaign targeting, and outputs structured recommendations for which
locations should be retained or removed.

## **2. Data Flow Diagram**

Shown below: ![](media/image1.png){width="6.5in"
height="1.7222222222222223in"}

This visualization demonstrates the major process phases --- data
collection, normalization, comparison, validation, and output logging.

**3. Step-by-Step Flow**

+----------+-----------------+-----------------------------------------+
| *        | **Process       | **Key Transformations / Outputs**       |
| *Stage** | Description**   |                                         |
+==========+=================+=========================================+
| 1\. Data | Pulls live      | \- Retrieves campaigns from Google Ads  |
| Import   | campaign and    | API.                                    |
|          | customer data.  |                                         |
|          |                 | \- Fetches customer balances and        |
|          |                 | statuses from the internal CRM          |
|          |                 | endpoint.- Normalizes data into arrays  |
|          |                 | of { campaignId, customerId, city,      |
|          |                 | radius, balance, status }.              |
+----------+-----------------+-----------------------------------------+
| 2\.      | Converts        | \- Converts proximity targets and city  |
| Fl       | complex         | names to lowercase.                     |
| attening | location        |                                         |
| &        | structures into | \- Trims whitespace and standardizes    |
| Norma    | consistent      | radius units.                           |
| lization | row-based       |                                         |
|          | records.        | \- Outputs clean array: \[ {            |
|          |                 | campaignId: \"1234567890\", customerId: |
|          |                 | \"1234567890\", city: \"seattle\",      |
|          |                 | radius: 20 } \].                        |
+----------+-----------------+-----------------------------------------+
| 3\.      | Joins CRM +     | \- Merge key: (campaignId +             |
| Matching | campaign data   | customerId).                            |
| &        | on common keys. |                                         |
| Co       |                 | \- Compares CRM locations vs. Google    |
| mparison |                 | Ads proximity criteria.                 |
|          |                 |                                         |
|          |                 | \- Identifies non-matching or duplicate |
|          |                 | entries.                                |
|          |                 |                                         |
|          |                 | \- Tags with \_criteriaTotal and        |
|          |                 | \_nonMatchingCount.                     |
+----------+-----------------+-----------------------------------------+
| 4\.      | Determines      | \- If a location has only one customer  |
| Va       | whether a       | and that customer's status = \"Paused\" |
| lidation | location should | or balance \< threshold, mark \_changed |
| Logic    | be kept or      | = true.- \_reason = \"Single-customer   |
|          | removed.        | inactive or low balance\".              |
+----------+-----------------+-----------------------------------------+
| 5\.      | Builds          | \- Produces uniform JSON structure for  |
| Output   | standardized    | each reviewed campaign                  |
| Fo       | object for      |                                         |
| rmatting | logging and     | .-Example:json\<br\>{\<br\>             |
|          | re-use.         | \"campaignId\": \"1234567890\",\<br\>   |
|          |                 | \"customerId\": \"1234567890\",\<br\>   |
|          |                 | \"\_changed\": true,\<br\>              |
|          |                 | \"\_reason\": \"Inactive customer -     |
|          |                 | location removed\"\<br\>}               |
+----------+-----------------+-----------------------------------------+
| 6\.      | Writes to       | \- Logs \_changed, \_reason,            |
| Write /  | Google Sheets   | \_criteriaTotal, and                    |
| Postback | audit tab or    | \_nonMatchingCount.- Optionally posts   |
|          | CRM             | update summary to internal dashboard or |
|          | integration.    | triggers downstream workflow for        |
|          |                 | reactivation.                           |
+----------+-----------------+-----------------------------------------+

## **4. Data Integrity Controls**

To ensure reliability and prevent false deletions:

-   **Normalization Consistency** -- All identifiers are stringified and
    > lowercased before merging.

-   **Balance Thresholds** -- Pulled dynamically from CRM configuration
    > to avoid hardcoded cutoffs.

-   **Safety Logic** -- Removes only when location count = 1 and
    > customer is inactive/unpaid.

-   **Fallback Handling** -- Missing CRM data is skipped and flagged
    > with \_errorType = \"MISSING_CRM_DATA\".

-   **Idempotency** -- Re-running the workflow produces identical
    > outputs unless source data changes.

## **5. Integration Details**

-   **Google Ads API:** Used to fetch campaign criteria, proximity
    > radius, and location identifiers.

**CRM API:** Provides JSON payload of customer financials and
active/paused state. Example response:\
\
{

\"customerId\": \"1234567890\",

\"balance\": 14.75,

\"status\": \"Paused\",

\"serviceAreas\": \[\"Seattle\", \"Tacoma\"\]

}

-   **Google Sheets:** Final output is logged for internal QA review,
    > using separate tabs for "Live Campaigns" and "Flagged Locations."

This multi-API orchestration demonstrates how the automation can merge
diverse datasets while maintaining referential accuracy across systems.

## **6. Outputs Summary**

Each workflow run produces a structured array for every campaign
reviewed.\
Key output fields include:

  -----------------------------------------------------------------------
  **Field**                           **Description**
  ----------------------------------- -----------------------------------
  campaignId                          Unique campaign identifier

  customerId                          Matched CRM customer

  \_changed                           Boolean flag indicating edit action

  \_reason                            Human-readable reason for change

  \_criteriaTotal                     Number of total proximity entries
                                      analyzed

  \_nonMatchingCount                  Count of invalid or outdated
                                      entries

  \_timestamp                         Recorded at time of execution

  \_source                            Identifies data origin (ads_api,
                                      crm_api, sheet_log)
  -----------------------------------------------------------------------

## **7. Example Output**

\[

{

\"campaignId\": \"1234567890\",

\"customerId\": \"1234567890\",

\"\_changed\": true,

\"\_reason\": \"Single-customer inactive or low balance\",

\"\_criteriaTotal\": 3,

\"\_nonMatchingCount\": 1,

\"\_timestamp\": \"2025-10-20T15:00:00Z\",

\"\_source\": \"ads_api\"

}

\]

## **8. Visual Reference**

Shown below --- sample audit log from the integrated Google Sheet (fake
data):

  ------------------------------------------------------------------------------------------
  **Campaign   **Customer   **City**   **Radius**   **\_changed**   **\_reason**
  ID**         ID**                                                 
  ------------ ------------ ---------- ------------ --------------- ------------------------
  1234567890   1234567890   Seattle    20           TRUE            Single-customer inactive
                                                                    or low balance

  1234567891   1234567891   Tacoma     25           FALSE           Active multi-customer
                                                                    region
  ------------------------------------------------------------------------------------------

## **9. Author & Version**

Version: 1.0.0

Last Updated: 2025-10-20

Author: Davis Kalil
