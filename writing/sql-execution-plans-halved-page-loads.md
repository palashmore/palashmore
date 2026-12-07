# How I cut DMS page loads in half with SQL Server execution plans

*Palash More · December 2026 · Dealer Management Systems at Excellon Software*

<!-- TODO before publishing: replace every [FILL] with the real figure from your Azure DevOps ticket or perf notes. Do not publish with placeholders. -->

A Dealer Management System (DMS) is a collection of screens that dealership staff keep open all day:
job cards, sale invoices, stock, receipts. When one of those screens takes [FILL] seconds to load,
a service advisor at a Tier-1 OEM dealership waits that long for every vehicle. Multiply by
[FILL] dealerships and the slow screen is the most expensive thing in the product.

This is the method I used to bring the worst screens down by about 50%. None of it is exotic.
The point of writing it down is that the order matters more than the tricks.

## 1. Measure the screen, not the server

The first mistake is to open the slowest stored procedure in SSMS and start rewriting it. Instead:

1. **Capture one real page load** with the browser network tab and the application log side by side.
   Split the time into: browser render, API handler, and SQL. In our case SQL was [FILL]% of the wall time.
2. **Find which procedures that page actually calls.** A DMS screen in our framework runs a read procedure
   for the header, one per grid, and several for dropdowns. The slow one is rarely the biggest one.
3. **Record the baseline** with `SET STATISTICS IO, TIME ON` for each call, on a production-sized copy of the tenant database.
   Logical reads are the number to write down. Elapsed time varies with cache state; reads do not.

Baseline for the worst screen:

| Call | Logical reads | Elapsed (ms) |
|:---|---:|---:|
| Header procedure | [FILL] | [FILL] |
| Lines grid | [FILL] | [FILL] |
| Dropdown sources (total) | [FILL] | [FILL] |

## 2. Read the actual plan, not the estimated one

`Include Actual Execution Plan` and then look for exactly four things, in this order:

- **Estimated vs. actual row counts that differ by 10x or more.** This is the root cause most of the time.
  It usually means a stale statistic, a table variable, or a multi-statement table-valued function the optimizer cannot see into.
- **Key lookups with a high executions count.** A non-covering index being used thousands of times per query.
- **Scans on large tables behind a seek-able predicate.** Often caused by a function wrapped around a column
  (`CONVERT(date, CreatedOn) = @d`), or an implicit conversion between `nvarchar` and `varchar`.
- **Sort and hash spills** (warning icon on the operator). Memory grant too small because of the bad estimate in point one.

What I found on the DMS screen: [FILL: e.g. "a table variable holding dealer-branch ids with an estimate of 1 row and an actual of 4,000, which pushed every downstream join to a nested loop"].

## 3. Fix in order of blast radius

Each fix below is listed with the smallest change first, because in a shared multi-tenant schema a new index
is a change to every tenant, while a rewritten procedure is a change to one screen.

1. **Rewrite the predicate to be SARGable.** Move the function to the parameter side: `CreatedOn >= @d AND CreatedOn < DATEADD(day, 1, @d)`.
2. **Replace table variables with temp tables** where the row count is more than a few hundred, so the optimizer gets statistics.
3. **Add `OPTION (RECOMPILE)`** on procedures whose parameters vary wildly between tenants (one dealership, one region, all of India). Cheaper than a bad cached plan.
4. **Make the hot index covering.** Add the two or three selected columns as `INCLUDE` columns instead of creating a second index.
5. **Cache what does not change inside a request.** Dropdown sources were being fetched per grid row; one fetch per page, held in the request scope, removed [FILL] calls.

## 4. Verify the same way you measured

Re-run the same `STATISTICS IO` capture on the same database copy. Same table, after:

| Call | Logical reads | Elapsed (ms) | Change |
|:---|---:|---:|---:|
| Header procedure | [FILL] | [FILL] | [FILL]% |
| Lines grid | [FILL] | [FILL] | [FILL]% |
| Dropdown sources (total) | [FILL] | [FILL] | [FILL]% |

Then the number that matters: the browser-measured page load went from [FILL] s to [FILL] s, about 50%.

## 5. What I would tell past me

- Logical reads are the unit of work. Milliseconds are the unit of luck.
- A 10x estimate error explains most slow plans. Look for it before anything else.
- The cheapest fix is almost always in the T-SQL, not in a new index.
- Keep the before table. Without it, "50% faster" is a claim. With it, it is a result.

---

*Questions or a slow plan of your own? [palash123more@gmail.com](mailto:palash123more@gmail.com) · [LinkedIn](https://linkedin.com/in/palash-more)*
