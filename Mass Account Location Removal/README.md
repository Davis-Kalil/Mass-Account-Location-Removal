# **Location Editor Automation**

### **Automated campaign location management for performance advertising workflows**

## **Overview**

The **Location Editor Automation** streamlines how advertising campaigns
manage their geographic targeting. It automatically removes or re-adds
campaign locations based on customer account status and balance,
ensuring ads only serve in areas where active, paying customers exist.

This system eliminates wasted ad spend caused by inactive customers
while maintaining full coverage for engaged ones.

## **Context & Problem**

In high-volume advertising environments, hundreds of customer accounts
are created each month.\
When a customer pauses service or falls below the required balance,
their linked campaign locations remain active---leading to unnecessary
budget spend.

Manually auditing and removing these locations was slow, inconsistent,
and often required navigating multiple Google Ads accounts.

## **Solution Overview**

This automation reviews all campaign locations daily and makes smart
edits based on customer and campaign data.

-   If a location has **only one associated customer** who is **paused
    > or underfunded**, that location is automatically **removed** from
    > targeting.

-   If new valid customers are added in that region, the location can be
    > **reinstated** automatically.

-   The workflow syncs campaign data with external balance and
    > account-status sources, maintaining alignment across systems.

This ensures marketing dollars are only spent where there is genuine
business activity.

## **Key Features**

-   **Scalable architecture** --- processes hundreds of campaigns and
    > accounts automatically.

-   **Reduced manual work** --- eliminates repetitive geographic audits
    > by automating validation logic.

-   **Integration-ready** --- designed to interface with Google Ads API,
    > Google Sheets, and CRM-level account data.

-   **Audit transparency** --- flags each update with \_changed and
    > \_reason fields for easy tracking and QA.

-   **Safe by design** --- only removes locations when no other active
    > customers remain.

## **Business Results (Impact)**

-   **70% reduction** in manual cleanup time

-   **\~200+ automated adjustments per month** across active accounts

-   **25% improvement** in geographic budget efficiency

-   **Zero campaign downtime** during updates due to safe removal logic

These improvements helped maintain account accuracy and reduce wasted ad
spend while freeing team members from repetitive checks.

## **Technical Highlights**

-   Built in **n8n (v1.113+)\
    > **

-   Uses normalized campaign and customer identifiers for matching
    > (campaignId, customerId)

-   Employs flattening logic for proximity arrays to detect mismatches
    > quickly

-   Includes structured flags for QA review (\_criteriaTotal,
    > \_nonMatchingCount, \_changed)

-   Compatible with Google Ads data sources and external Sheets-based
    > audit logs

## **Visuals & Supporting Files**

-   **Flow diagram:** /assets/flow-diagram.svg

-   **Workflow JSON:** /n8n/Location_Editor_Automation.json

-   **Sample output table:** documented in /docs/data-flow.md\
    > (shows \_changed and \_reason fields for QA validation)

## **Version & Author**

Version: 1.0.0

Last Updated: 2025-10-20

Compatible with: n8n 1.113+ , Google Ads API

Author: Davis Kalil
