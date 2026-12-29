# Indentation Cookbook

This cookbook shows how to combine SQLFluff's indentation settings into practical
styles for common SQL layouts. It complements the
[layout and whitespace configuration guide](/configuration/layout), which
describes the individual options and their behaviour in detail.

The examples below focus on the indentation of clauses and nested query
structures. They assume the relevant layout rules are enabled and that the
SQL is parsed using the appropriate dialect.

## Start with a consistent baseline

A readable baseline keeps each major clause at the left edge of the statement,
places select targets on separate lines, and indents nested expressions.

For example:

```sql
SELECT
    customer_id,
    customer_name,
    SUM(order_total) AS lifetime_value
FROM orders
WHERE order_status = 'complete'
GROUP BY
    customer_id,
    customer_name;
```

Choose a single indentation width for the project and apply it consistently.
SQLFluff's indentation settings control structural indentation; they do not
replace the need to agree on comma placement, line breaks, or maximum line
length.

## Recipe: indent JOIN clauses

To place each JOIN beneath the FROM clause and its ON condition beneath the
JOIN, use:

```ini
[sqlfluff:indentation]
indented_joins = True
```

Example layout:

```sql
SELECT
    o.order_id,
    c.customer_name
FROM orders AS o
    LEFT JOIN customers AS c
        ON o.customer_id = c.customer_id
```

This is useful when a query contains several joins and you want the join tree
to be visually distinct from the base FROM relation.

## Recipe: keep ON conditions compact

If you prefer the ON keyword and its first condition on the same line, while
continuation conditions remain indented, combine:

```ini
[sqlfluff:indentation]
indented_using_on = False
implicit_indents = allow
```

Example:

```sql
SELECT
    o.order_id
FROM orders AS o
JOIN customers AS c
ON o.customer_id = c.customer_id
    AND c.is_active = 1;
```

Use this when the team prefers a compact join condition. If you prefer ON to
sit on its own indented line, keep the default `indented_using_on` behaviour
instead.

## Recipe: indent CTEs under WITH

For queries with multiple common table expressions, set:

```ini
[sqlfluff:indentation]
indented_ctes = True
```

Example:

```sql
WITH
    completed_orders AS (
        SELECT
            customer_id,
            SUM(order_total) AS total_spend
        FROM orders
        WHERE order_status = 'complete'
        GROUP BY customer_id
    ),

    high_value_customers AS (
        SELECT
            customer_id,
            total_spend
        FROM completed_orders
        WHERE total_spend > 1000
    )

SELECT
    customer_id,
    total_spend
FROM high_value_customers;
```

This makes the boundary between the CTE definitions and the final query easy
to scan.

## Combine the recipes

The following configuration combines indented JOINs and CTEs with compact ON
conditions:

```ini
[sqlfluff:indentation]
indented_joins = True
indented_ctes = True
indented_using_on = False
implicit_indents = allow
```

Treat this as a starting point, not a universal style. In particular,
`implicit_indents` changes how indentation is interpreted in supported
contexts. Review the detailed option descriptions in
[Layout & Whitespace Configuration](/configuration/layout) before adopting it
across a codebase.

## Validate a style change

Before applying a new configuration to a project:

1. Run linting against representative SQL files.
2. Review the proposed changes on queries with nested SELECTs, multiple JOINs,
   CTEs, CASE expressions, and templated SQL.
3. Run the fix command on a small sample and inspect the diff.
4. Agree on the resulting style with the team before applying it repository-wide.

For example:

```bash
sqlfluff lint path/to/query.sql
sqlfluff fix path/to/query.sql
```

The exact output depends on the configured dialect, rules, and SQLFluff version.
For the full list of indentation options and their defaults, see
[Layout & Whitespace Configuration](/configuration/layout).
