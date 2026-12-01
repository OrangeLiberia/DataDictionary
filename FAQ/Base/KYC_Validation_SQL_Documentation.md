# KYC Validation

## SQL Report Specification

### 1. Purpose

This query produces an hourly summary of SIM registration KYC validation
activity for a selected date. It measures the average time between
registration entry and KYC validation, counts included registration
records and distinct validators, and calculates the
registrations-per-validator ratio.

### 2. Reporting logic

1.  Read registration records from
    `[SIMRegistration].[dbo].[SIMRegistrations]`.
2.  Join the KYC archive using registration `ID`.
3.  Require the registration MSISDN to match the KYC archive MSISDN.
4.  Include records with `ExecState = 4` and `ReturnID = 1`.
5.  Exclude records where `ValidationTime` is `NULL`.
6.  Filter registrations to the specified `EntryDate`.
7.  Group results by registration date and hour.
8.  Calculate average KYC turnaround time, registration count, distinct
    validator count, and registrations-per-validator ratio.

### 3. SQL query

``` sql
SELECT
    CAST(r.EntryDate AS DATE) AS Date,
    DATEPART(HOUR, r.EntryDate) AS Hour,
    AVG(DATEDIFF(MINUTE, r.EntryDate, k.ValidationTime)) AS [AvgKYCTIME(MINUTES)],
    COUNT(1) AS QtyOfRegistrationsTotal,
    -- COUNT(1) - SUM(CASE WHEN N.[idAccount] IS NULL THEN 0 ELSE 1 END) AS QtyOfRegistrationsTIMM,
    -- SUM(CASE WHEN N.[idAccount] IS NULL THEN 0 ELSE 1 END) AS QtyOfRegistrationsNewApp,
    COUNT(DISTINCT k.UserID) AS QtyOfValidatorsTotal,
    -- COUNT(DISTINCT k.UserID) - COUNT(DISTINCT N.[idAccount]) AS QtyOfValidatorsTIMM,
    -- COUNT(DISTINCT N.[idAccount]) AS QtyOfValidatorsNewApp,
    COUNT(1) / COUNT(DISTINCT k.UserID) AS Ratio
FROM
    [SIMRegistration].[dbo].[SIMRegistrations] r
LEFT JOIN
    [SIMRegistration].[dbo].[RTKYC_Archive] k
    ON r.ID = k.ID
-- LEFT JOIN #NewApp N
--     ON k.UserID = N.[idAccount]
WHERE
    r.ExecState = 4
    AND r.ReturnID = 1
    AND CAST(r.EntryDate AS DATE) = '2026-11-27' -- Specific date filter
    AND k.ValidationTime IS NOT NULL -- Exclude null KYCTIME
    AND r.MSISDN = k.MSISDN -- Checking MSISDN
GROUP BY
    CAST(r.EntryDate AS DATE),
    DATEPART(HOUR, r.EntryDate)
ORDER BY
    1, 2 DESC;
```

### 4. Output fields and metrics

  ------------------------------------------------------------------------------------------------------------
  Output column               Calculation / source                                     Description
  --------------------------- -------------------------------------------------------- -----------------------
  `Date`                      `CAST(r.EntryDate AS DATE)`                              Registration entry date
                                                                                       without the time
                                                                                       component.

  `Hour`                      `DATEPART(HOUR, r.EntryDate)`                            Hour of registration
                                                                                       entry in 24-hour format
                                                                                       (0--23).

  `AvgKYCTIME(MINUTES)`       `AVG(DATEDIFF(MINUTE, r.EntryDate, k.ValidationTime))`   Average elapsed time,
                                                                                       in whole minutes, from
                                                                                       registration entry to
                                                                                       KYC validation.

  `QtyOfRegistrationsTotal`   `COUNT(1)`                                               Number of joined
                                                                                       records in the hourly
                                                                                       group; not necessarily
                                                                                       unique registration IDs
                                                                                       if the join has
                                                                                       duplicates.

  `QtyOfValidatorsTotal`      `COUNT(DISTINCT k.UserID)`                               Number of distinct,
                                                                                       non-NULL validator user
                                                                                       IDs in the hourly
                                                                                       group.

  `Ratio`                     `COUNT(1) / COUNT(DISTINCT k.UserID)`                    Registrations per
                                                                                       distinct validator.
                                                                                       With integer inputs,
                                                                                       SQL Server performs
                                                                                       integer division and
                                                                                       truncates any
                                                                                       fractional part.
  ------------------------------------------------------------------------------------------------------------

### 5. Filters and business rules

  --------------------------------------------------------------------------------
  Filter                                       Meaning
  -------------------------------------------- -----------------------------------
  `r.ExecState = 4`                            Includes registrations with
                                               execution state code `4`.

  `r.ReturnID = 1`                             Includes registrations with return
                                               ID `1`.

  `CAST(r.EntryDate AS DATE) = '2026-11-27'`   Restricts the report to
                                               registrations entered on November
                                               27, 2026.

  `k.ValidationTime IS NOT NULL`               Excludes records without a KYC
                                               validation timestamp.

  `r.MSISDN = k.MSISDN`                        Requires matching mobile numbers in
                                               the registration and KYC archive
                                               records.
  --------------------------------------------------------------------------------

Replace `'2026-11-27'` with the required reporting date when running the
report for another day.

### 6. Data sources

  ----------------------------------------------------------------------------------------------
  Database / object                              Alias                   Purpose
  ---------------------------------------------- ----------------------- -----------------------
  `[SIMRegistration].[dbo].[SIMRegistrations]`   `r`                     Registration IDs, entry
                                                                         timestamps, MSISDNs,
                                                                         execution state, and
                                                                         return ID.

  `[SIMRegistration].[dbo].[RTKYC_Archive]`      `k`                     KYC validation
                                                                         timestamps, validator
                                                                         user IDs, and MSISDNs.
  ----------------------------------------------------------------------------------------------

### 7. Join logic

The registration table is joined to the KYC archive by registration ID:

``` sql
ON r.ID = k.ID
```

The query also requires matching MSISDN values:

``` sql
AND r.MSISDN = k.MSISDN
```

Although the script specifies a `LEFT JOIN`, the conditions
`k.ValidationTime IS NOT NULL` and `r.MSISDN = k.MSISDN` in the `WHERE`
clause exclude unmatched rows. For the selected records, the join
therefore behaves like an `INNER JOIN`.

The commented `#NewApp` join and related TIMM/New App calculations are
inactive and do not affect the current output.

### 8. Calculation and interpretation notes

**Average KYC validation time**

``` sql
AVG(DATEDIFF(MINUTE, r.EntryDate, k.ValidationTime))
```

`DATEDIFF(MINUTE, ...)` counts minute boundaries crossed; it does not
calculate fractional elapsed minutes. The average is therefore based on
whole-minute differences. For more precision, calculate the difference
in seconds and divide by `60.0`.

**Registration-to-validator ratio**

The current expression:

``` sql
COUNT(1) / COUNT(DISTINCT k.UserID)
```

uses integer division when both operands are integer values. For
example, 10 registrations divided by 3 validators returns `3`, not
`3.33`.

To return a decimal ratio and protect against division by zero, use:

``` sql
CAST(COUNT(1) AS DECIMAL(18, 2))
    / NULLIF(COUNT(DISTINCT k.UserID), 0) AS Ratio
```

This is an average registrations-per-distinct-validator measure for the
hour, not an individual workload measure for each validator.

**Registration count**

`COUNT(1)` counts joined rows, not necessarily unique registration IDs.
If an ID has multiple matching rows in the KYC archive, the count and
average may be affected. Validate the join cardinality before
interpreting the result as a unique-registration count.

### 9. Validation and operational considerations

-   Confirm that execution state `4` and return ID `1` represent the
    intended qualifying registration status.
-   Confirm that the KYC archive contains the expected validation event
    for each registration.
-   Check whether one registration ID can have multiple matching archive
    records.
-   Check whether `k.UserID` can be `NULL`; `COUNT(DISTINCT k.UserID)`
    excludes NULL values.
-   Confirm that `ValidationTime` is not earlier than `EntryDate`.
    Negative turnaround times may indicate timestamp or data-quality
    issues.
-   Validate MSISDN formatting and data-type consistency.
-   Compare hourly totals against an independently verified operational
    report.
-   Confirm the time zone and timestamp conventions used by both source
    tables.

### 10. Potential performance improvement

The current date predicate applies `CAST()` to `r.EntryDate`:

``` sql
CAST(r.EntryDate AS DATE) = '2026-11-27'
```

For large tables, applying a function to the filtered column may limit
efficient index use. A half-open date range is generally preferable:

``` sql
r.EntryDate >= '2026-11-27'
AND r.EntryDate < '2026-11-28'
```

This includes all timestamps on November 27 and excludes midnight at the
start of November 28.

------------------------------------------------------------------------

**Document:** KYC Validation --- SQL Report Specification\
**Technology:** Microsoft SQL Server (T-SQL)\
**Report level:** Hourly operational summary\
**Reporting date in supplied script:** November 27, 2026\
**Primary metrics:** Average KYC validation time, registration record
count, distinct validator count, and registrations-per-validator ratio
