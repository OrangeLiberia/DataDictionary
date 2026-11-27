# DIY Data Activation

## SQL Report Specification

### 1. Purpose

This query retrieves transaction-level records for **DYI-DATA bundle
activations**. It identifies the configured bundle using the `DYI-DATA`
bundle code, then returns matching activation transactions recorded in
the campaign bundle data.

The report is intended to support activation monitoring, transaction
validation, operational reporting, and analysis of DIY data bundle
usage.

### 2. Reporting logic

The query applies the following rules:

1.  **Identify the configured bundle:** Read bundle configuration
    details from `[TIMM_API].[Bundle].[Configuration]`.
2.  **Match transaction records:** Join the configuration table to the
    campaign bundle transaction table by comparing the transaction
    `BundleID` with the configuration `BundleMappedValue`.
3.  **Filter to DIY data:** Include only records where
    `cfg.BundleID = 'DYI-DATA'`.
4.  **Filter to activation actions:** Include only records where
    `Action = '8'`.
5.  **Filter to activated transactions:** Include only records where
    `TypeActivation = 'activated'`.
6.  **Return transaction-level details:** Select bundle identifiers,
    subscriber number, activation details, dates, payment channel,
    subscriber type, and bundle cost.
7.  **Sort by event date:** Display the most recent event records first.

### 3. SQL query

``` sql
-- 1. Transaction-level detail for all DYI-DATA activations
SELECT
    cfg.BundleID AS BundleCode,
    cfg.ShortName AS BundleName,
    dr.BundleID AS IN_BundleID,
    dr.MSISDN,
    dr.Action,
    dr.TypeActivation,
    dr.Event_Date,
    dr.Activation_Date,
    dr.Expiration_Date,
    dr.PaymentChannel,
    dr.SubsType,
    dr.BundleCost
FROM [TIMM.MEDI].[TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR] dr
INNER JOIN [TIMM_API].[Bundle].[Configuration] cfg
    ON CAST(dr.BundleID AS VARCHAR(50)) = cfg.BundleMappedValue
WHERE cfg.BundleID = 'DYI-DATA'
    AND Action = '8'
    AND dr.TypeActivation = 'activated'
    -- Optional: Uncomment and adjust date filter as needed
    -- AND dr.Event_Date >= '2026-01-01'
    -- AND dr.Event_Date < '2026-12-01'
ORDER BY dr.Event_Date DESC;
```

### 4. Output fields

  -----------------------------------------------------------------------
  Output column           Source field            Description
  ----------------------- ----------------------- -----------------------
  `BundleCode`            `cfg.BundleID`          Configured bundle code;
                                                  filtered to `DYI-DATA`.

  `BundleName`            `cfg.ShortName`         Short descriptive name
                                                  from the bundle
                                                  configuration table.

  `IN_BundleID`           `dr.BundleID`           Bundle identifier
                                                  recorded in the
                                                  transaction data.

  `MSISDN`                `dr.MSISDN`             Subscriber's mobile
                                                  number.

  `Action`                `dr.Action`             Transaction action
                                                  code; filtered to `8`.

  `TypeActivation`        `dr.TypeActivation`     Activation status/type;
                                                  filtered to
                                                  `activated`.

  `Event_Date`            `dr.Event_Date`         Date and time the
                                                  transaction event was
                                                  recorded.

  `Activation_Date`       `dr.Activation_Date`    Date and time the
                                                  bundle activation took
                                                  effect, as recorded in
                                                  the source.

  `Expiration_Date`       `dr.Expiration_Date`    Bundle expiration date
                                                  and time.

  `PaymentChannel`        `dr.PaymentChannel`     Payment channel
                                                  associated with the
                                                  transaction.

  `SubsType`              `dr.SubsType`           Subscriber type
                                                  recorded for the
                                                  transaction.

  `BundleCost`            `dr.BundleCost`         Recorded cost of the
                                                  bundle activation.
  -----------------------------------------------------------------------

### 5. Filters and date handling

  -----------------------------------------------------------------------
  Filter                              Meaning
  ----------------------------------- -----------------------------------
  `cfg.BundleID = 'DYI-DATA'`         Limits the report to the configured
                                      DIY data bundle.

  `Action = '8'`                      Includes only records with action
                                      code `8`.

  `dr.TypeActivation = 'activated'`   Includes only records marked as
                                      activated.
  -----------------------------------------------------------------------

The date filter is optional and is commented out in the supplied query.
To report a specific period, uncomment and adjust the two `Event_Date`
conditions.

For example, to retrieve events from January 1 through November 30,
2026:

``` sql
AND dr.Event_Date >= '2026-01-01'
AND dr.Event_Date < '2026-12-01'
```

Using an exclusive upper boundary (`< '2026-12-01'`) includes all times
on November 30 when `Event_Date` is a datetime field.

**Important:** No date restriction is active in the supplied script.
Without a date filter, the query returns all matching records available
in the source table, subject to the other filters.

### 6. Data sources

  -------------------------------------------------------------------------------------------------------------
  Database / object                                             Alias                   Purpose
  ------------------------------------------------------------- ----------------------- -----------------------
  `[TIMM.MEDI].[TIMM_Report].[dbo].[tbc_V9CampaignsBundleDR]`   `dr`                    Provides the
                                                                                        transaction-level
                                                                                        activation records and
                                                                                        subscriber, date,
                                                                                        payment, and cost
                                                                                        details.

  `[TIMM_API].[Bundle].[Configuration]`                         `cfg`                   Provides the configured
                                                                                        bundle code and short
                                                                                        name used to identify
                                                                                        DYI-DATA.
  -------------------------------------------------------------------------------------------------------------

### 7. Join logic

The query uses an `INNER JOIN` between the campaign bundle transaction
table and the bundle configuration table.

``` sql
ON CAST(dr.BundleID AS VARCHAR(50)) = cfg.BundleMappedValue
```

This converts the transaction `BundleID` to `VARCHAR(50)` and compares
it with `BundleMappedValue` in the configuration table.

Because this is an `INNER JOIN`, transaction records without a matching
configuration value are excluded.

### 8. Validation and operational considerations

Before distributing or using the report for business decisions, consider
these checks:

-   Confirm that `DYI-DATA` is the correct and active bundle code in the
    configuration table.
-   Verify that action code `8` represents the intended activation
    action for this report.
-   Confirm that the exact stored value for `TypeActivation` is
    `activated` (including any relevant casing or whitespace
    considerations).
-   Check that `BundleMappedValue` is unique for the relevant bundle
    configuration. Multiple matching configuration rows could duplicate
    transaction records.
-   Confirm that the data types and formats of `dr.BundleID` and
    `cfg.BundleMappedValue` are compatible with the join condition.
-   Review whether `Event_Date`, `Activation_Date`, and
    `Expiration_Date` have `NULL` values and determine how those records
    should be handled.
-   Compare a sample of returned records with a trusted source or
    operational report.

### 9. Performance considerations

The join applies `CAST()` to `dr.BundleID`. Applying a function to a
join column can affect index usage and query performance, depending on
the source data types, indexes, and SQL Server execution plan.

If this query is used frequently or processes a large transaction table,
review the execution plan and confirm the underlying column data types.
If possible, align the data types of the two join columns so that a
direct equality join can be used without converting the transaction
column.

Also qualify the action field with its table alias for clarity:

``` sql
AND dr.Action = '8'
```

This preserves the intended filter while making the source column
explicit.

------------------------------------------------------------------------

**Document:** DIY Data Activation --- SQL Report Specification\
**Technology:** Microsoft SQL Server (T-SQL)\
**Report level:** Transaction-level activation detail\
**Bundle code:** `DYI-DATA`
