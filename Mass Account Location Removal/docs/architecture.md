# **Architecture Overview --- Location Editor Automation**

### **Purpose**

This document outlines the internal structure and logic flow of the
**Location Editor Automation** workflow.\
It provides a node-by-node summary, explains data contracts, and
highlights key logic principles that allow the system to scale safely
across hundreds of campaigns and accounts.

## **1. High-Level Architecture**

**Goal:\
** Ensure that only valid, funded, and active customer locations remain
targeted within advertising campaigns.

**Core Functions:**

1.  Retrieve and normalize campaign location data (locations +
    > proximities).

2.  Cross-check each location with live customer balance and
    > account-status data.

3.  Remove or flag invalid locations when all customers at that location
    > are inactive or underfunded.

4.  Output a structured report for auditing and optional postback
    > actions.

2\. Node Groups & Responsibilities

  -----------------------------------------------------------------------
  **Node Group**          **Purpose**             **Key Notes**
  ----------------------- ----------------------- -----------------------
  Input Nodes             Collect data from       Pulls campaignId,
                          Google Ads campaigns    customerId, city,
                          and internal customer   radius, and account
                          sheets or APIs.         status.

  Flatten Criteria        Normalizes nested       Converts multi-level
                          location and proximity  criteria into uniform,
                          structures for          row-based data.
                          comparison.             

  Account Filter Add /    Identifies target rows  Balances logic: removes
  Remove                  representing valid vs.  only single-customer
                          invalid customers.      locations if
                                                  paused/unpaid.

  Compare Logic (Main     Cross-matches input     Key comparison:
  Processor)              datasets and identifies (campaignId +
                          mismatches.             customerId) +
                                                  normalized city
                                                  strings.

  Decision Nodes          Applies logic           Triggers either
                          conditions: pause,      "Remove" or "Retain"
                          insufficient funds, or  branches.
                          single-customer status. 

  Output Formatter        Builds a clean JSON     Outputs include
                          array for logging and   \_changed, \_reason,
                          downstream integration. \_criteriaTotal,
                                                  \_nonMatchingCount.

  Postback / Write Node   Writes results to       Enables audit
  (optional)              Google Sheets or CRM    visibility and optional
                          for review.             reactivation workflows.
  -----------------------------------------------------------------------

3\. Data Contracts

### **Input:**

{

\"campaignId\": \"123456789\",

\"customerId\": \"9876543321\",

\"city\": \"Seattle\",

\"radius\": 20,

\"balance\": 12.50,

\"status\": \"Paused\"

}

### **Intermediate (Flattened Criteria):**

{

\"campaignId\": \"123456789\",

\"customerId\": \"987654321\",

\"hasCriteria\": true,

\"criterionIndex\": 0,

\"type\": \"PROXIMITY\",

\"radius\": 20,

\"address\": \"Seattle, WA\",

\"radiusUnits\": \"MILES\"

}

### **Output:**

{

\"campaignId\": \"123456789\",

\"customerId\": \"987654321\",

\"\_changed\": true,

\"\_reason\": \"Single-customer location removed --- inactive or low
balance\",

\"\_criteriaTotal\": 3,

\"\_nonMatchingCount\": 1

}

## **4. Key Logic Principles**

### **Normalization**

-   Every campaign and customer identifier is converted to a string and
    > trimmed.

-   City names are lowercased for consistent comparison.

-   Duplicate criteria entries are collapsed to a single normalized
    > object.

### **Matching Logic**

1.  Group by (campaignId, customerId)

2.  Compare location criteria vs. account list

3.  If mismatch found → mark \_changed = true

4.  If \_nonMatchingCount \> 0 and customer inactive → flag for removal

### **Removal Conditions**

A location is marked for removal **only if:**

-   It is linked to **exactly one customer**, and

-   That customer's account is **Paused** or **Underfunded**.

### **Safety Checks**

-   Skips any campaign missing valid customer IDs.

-   Ignores errors in radius units or missing addresses.

-   Always validates before pushing to output --- preventing false
    > deletions.

## **5. Scalability & Design Choices**

-   **Batch Processing:** Supports hundreds of campaigns per cycle.

-   **Idempotent Outputs:** Running the same flow twice produces
    > identical results --- prevents double removals.

-   **Extendable Structure:** Future additions (e.g., Slack alerts or
    > direct API updates) can connect easily at the output stage.

-   **Error Isolation:** Faulty or incomplete records are excluded, not
    > fatal --- improving resilience in multi-account processing.

## **6. Future Enhancements**

-   Direct Google Ads API location update node

-   Slack alert for high-volume removals

-   Retry queue for temporary connection issues

-   Geo-data validation (to handle renamed or merged cities)

**7. Visual Reference**

![](media/image1.png){width="6.5in" height="2.4166666666666665in"}

## **Author & Version**

> Version: 1.0.0
>
> Last Updated: 2025-10-20
>
> Author: Davis Kalil
