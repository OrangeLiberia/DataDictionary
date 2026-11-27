# SmartFusion for B2B

## SQL Report Specification

### 1. Purpose

This SQL query retrieves qualifying bundle purchase records associated
with subscribers identified as **B2B**. It is designed to support the
SmartFusion for B2B reporting process by identifying purchases of
selected bundle products that have expired for at least two months,
while limiting purchase activity to the most recent six months.

The output can be used for B2B subscriber analysis, follow-up
activities, reporting, and business review.

### 2. Reporting logic

The query applies the following business rules:

1.  **Identify B2B subscribers:** Select distinct mobile numbers
    (`MSISDN`) and subscriber types (`SubsType`) from the campaign
    bundle data where `SubsType` contains `B2B`.
2.  **Retrieve bundle transactions:** Match the transaction records
    against the bundle reference table to obtain the bundle name.
3.  **Restrict to selected bundles:** Include only the Bundle IDs listed
    in the SQL query.
4.  **Apply expiration condition:** Include records with an expiration
    date on or before the date two months before the current date.
5.  **Apply purchase-date condition:** Include records with an event
    date on or after the date six months before the current date.
6.  **Remove duplicate output rows:** Use `DISTINCT` in the final
    selection.
7.  **Sort results:** Display the most recently expired bundles first.

### 3. SQL query

``` sql
WITH B2B_Subscribers AS (
    SELECT DISTINCT MSISDN, SubsType
    FROM [TIMM.MEDI].[TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR]
    WHERE SubsType LIKE '%B2B%'
)
SELECT DISTINCT
    T.MSISDN AS MobileNumber,
    B.SubsType AS SubscriberType,
    T.BundleID AS BundleID,
    A.Name AS BundleName,
    T.Event_Date AS PurchaseDate,
    T.BundleCost AS PurchaseAmount,
    T.Expiration_Date AS ExpirationDate
FROM [TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR] T
INNER JOIN [TIMM_Report].[dbo].[tbc_BundleID] A
    ON T.BundleID = A.BundleID
INNER JOIN B2B_Subscribers B
    ON T.MSISDN = B.MSISDN
WHERE T.BundleID IN (
    4000141, 4000142, 4000149, 4000150, 4000348, 4000349,
    4000207, 4000205, 4000208, 4000209, 4000206, 10065,
    10066, 10067, 10068, 10078, 10079, 10080, 10081,
    10082, 10399, 10404
)
AND T.Expiration_Date <= DATEADD(MONTH, -2, GETDATE())
AND T.Event_Date >= DATEADD(MONTH, -6, GETDATE())
ORDER BY T.Expiration_Date DESC;
```

### 4. Output fields

  -----------------------------------------------------------------------
  Output column           Source field            Description
  ----------------------- ----------------------- -----------------------
  `MobileNumber`          `T.MSISDN`              Subscriber's mobile
                                                  number

  `SubscriberType`        `B.SubsType`            Subscriber type
                                                  identified as
                                                  containing `B2B`

  `BundleID`              `T.BundleID`            Unique identifier of
                                                  the purchased bundle

  `BundleName`            `A.Name`                Bundle name from the
                                                  bundle reference table

  `PurchaseDate`          `T.Event_Date`          Date and time the
                                                  bundle purchase was
                                                  recorded

  `PurchaseAmount`        `T.BundleCost`          Recorded cost of the
                                                  bundle purchase

  `ExpirationDate`        `T.Expiration_Date`     Date and time the
                                                  bundle expired
  -----------------------------------------------------------------------

### 5. Date filters

The date conditions are dynamic because they use SQL Server's
`GETDATE()` function.

  ------------------------------------------------------------------------------------------
  Condition                                              Meaning
  ------------------------------------------------------ -----------------------------------
  `T.Expiration_Date <= DATEADD(MONTH, -2, GETDATE())`   The bundle must have expired at
                                                         least two months before the query
                                                         is run.

  `T.Event_Date >= DATEADD(MONTH, -6, GETDATE())`        The purchase must have occurred
                                                         within the six months preceding the
                                                         query execution date.
  ------------------------------------------------------------------------------------------

**Important:** These conditions are applied together. The report
therefore returns purchases made within the last six months that have an
expiration date at least two months old. The query does not impose an
explicit upper limit on `Event_Date` or a lower limit on
`Expiration_Date` beyond the conditions shown.

### 6. Data sources

  -------------------------------------------------------------------------------------------------
  Database / object                                             Purpose
  ------------------------------------------------------------- -----------------------------------
  `[TIMM.MEDI].[TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR]`   Identifies B2B subscribers through
                                                                the `SubsType` field.

  `[TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR]`               Supplies bundle transaction
                                                                details, including MSISDN, Bundle
                                                                ID, purchase date, cost, and
                                                                expiration date.

  `[TIMM_Report].[dbo].[tbc_BundleID]`                          Supplies the descriptive bundle
                                                                name associated with each Bundle
                                                                ID.
  -------------------------------------------------------------------------------------------------

### 7. Join logic

-   The transaction table is joined to `tbc_BundleID` using `BundleID`
    so that each transaction can display its bundle name.
-   The transaction table is joined to the B2B subscriber CTE using
    `MSISDN` so that only mobile numbers identified by the CTE are
    included.
-   Both joins are `INNER JOIN`s. Records without a matching bundle
    reference or B2B subscriber record are excluded.

### 8. Validation and operational considerations

Before using the output for business decisions, consider the following
checks:

-   Confirm that the listed Bundle IDs are the approved SmartFusion for
    B2B bundle set.
-   Confirm that the subscriber classification rule
    `SubsType LIKE '%B2B%'` matches the current business definition of
    B2B.
-   Check whether an MSISDN can have more than one `SubsType` in the
    source data. Because the CTE joins on `MSISDN` alone, multiple
    matching subscriber types could produce multiple rows for a
    transaction.
-   Confirm that the two transaction objects refer to the intended
    datasets and that the linked-server/database naming is correct in
    the execution environment.
-   Check the source date fields for `NULL` values and confirm the
    relevant server's date and time settings.
-   Validate the result count and a sample of records against an
    independently verified report before distributing the output.

### 9. Important technical note

The CTE selects distinct pairs of `MSISDN` and `SubsType`, but the final
join uses only `MSISDN`. If one mobile number has multiple B2B-related
subscriber-type values in the CTE, a transaction may match more than one
CTE row. The final `DISTINCT` removes only fully identical selected
rows; it will not collapse rows that differ in `SubscriberType`.

If the business requirement is one row per transaction or one subscriber
type per MSISDN, define the preferred subscriber-type selection rule
before changing the query. Do not arbitrarily select a value without
confirming the business rule.

------------------------------------------------------------------------

**Document:** SmartFusion for B2B --- SQL Report Specification\
**Technology:** Microsoft SQL Server (T-SQL)\
**Date logic:** Relative to query execution date (`GETDATE()`)
