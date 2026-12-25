# Changelog

## 0.2.1

`tenant_drill` leaves out rows without a tenant. It took them for a tenant of their own, so on a table with many of them it said that a fence
that holds does not. The policies are as in 0.2.0, and `apply` need not be run again.

## 0.2.0

The tenant policy reads its setting once, in a sub-select, and compares it in the column's own type,
declared as `Declaration.tenant_type`: `integer` or `bigint` compare natively, and `text`, the
default, casts the column to text as 0.1.0 did, so any column type keeps working. An integer setting
is cast only when it is plain digits that fit; anything else matches no row. On a four-table join of
76,061 rows the 0.1.0 policy took 53.5 s for one tenant and 41.0 s spanning; this one takes 144 ms
and 139 ms. Who sees what is unchanged. Re-run `apply` to replace the policies.

`Declaration.tenant_column_of` names, per table, a column that holds its tenant in place of
`tenant_column`: a tenants table whose tenant is its own id.

## 0.1.0

The first published version: the tenant fence and the application fence, `apply`, `remove`, the status
read and both drills, a demo and its drill. It is the version the service it was extracted from runs.
