---
name: dbt-simple-metrics
description: How to use dbt_simple_metrics macros to aggregate metrics defined inline on dbt models — covers metrics(), join_metrics(), metric types, Format 3 inline MetricFlow, and field placement rules
---

# dbt_simple_metrics

A dbt package that turns metric definitions from your model YAML into aggregated SQL. Define metrics inline on each model using native MetricFlow format, then call them from any dbt model with a macro. Metric types are compatible with Cube measure types.

Requires v1.0.9+. Works with dbt 1.9+ and dbt-fusion 2.x.

## Installation

```yaml
# packages.yml
packages:
  - git: "https://github.com/ponderedw/dbt_simple_metrics.git"
    revision: v1.0.9
```

```bash
dbt deps
```

---

## `metrics()` — single-model aggregation

Generates a `SELECT … GROUP BY` from one model's metric definitions.

```sql
{{ dbt_simple_metrics.metrics(
    model_name='orders',
    dimensions=['region', 'sales_channel'],
    metrics=['total_revenue', 'order_count', 'avg_order_value']
) }}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `model_name` | string | dbt model name |
| `dimensions` | list[string] | columns to `SELECT` and `GROUP BY` |
| `metrics` | list[string] | metric names defined on the model |

Compile-time validation confirms every dimension exists under `columns:` and every metric exists on the model. Missing names raise a clear error listing what's available.

---

## `join_metrics()` — cross-model aggregation

Generates one CTE per model (pre-aggregated within that model's scope), then joins them on shared entity keys.

```sql
{{ dbt_simple_metrics.join_metrics([
    {
        'name': 'orders',
        'metrics': ['total_revenue', 'order_count'],
        'dimensions': ['region']
    },
    {
        'name': 'customers',
        'dimensions': ['customer_tier', 'signup_cohort']
    }
]) }}
```

An optional `filters` list adds WHERE clauses on the outer query:

```sql
{{ dbt_simple_metrics.join_metrics([...], filters=["b.status = 'active'"]) }}
```

**Join inference:** a join is generated between two models when their semantic model definitions share an entity name. The cardinality comes from the entity `type` on each side:

| Left type | Right type | Relationship |
|-----------|-----------|--------------|
| `foreign` | `primary` / `unique` | `many_to_one` |
| `primary` / `unique` | `foreign` | `one_to_many` |
| `primary` / `unique` | `primary` / `unique` | `one_to_one` |
| `foreign` | `foreign` | compile error — many-to-many unsupported |

If no shared entity exists, the macro raises an error naming the entities available on each side.

---

## Defining metrics in YAML

Metrics are defined inline on the model using native MetricFlow format. Columns carry their `entity:` or `dimension:` roles.

```yaml
models:
  - name: orders
    description: "One row per order."

    semantic_model:
      enabled: true

    agg_time_dimension: created_at

    columns:
      - name: order_id
        entity:
          type: primary
        config:
          meta:
            primary-key: true

      - name: customer_id
        entity:
          type: foreign

      - name: created_at
        granularity: day
        dimension:
          type: time

      - name: region
        description: "Sales region."
        dimension:
          type: categorical
        config:
          meta:
            label: "Region"

      - name: order_amount
        description: "Order total in USD."

    metrics:
      - name: total_revenue
        label: "Total Revenue"
        description: "Sum of all order amounts."
        type: simple
        agg: sum
        expr: order_amount

      - name: order_count
        label: "Order Count"
        description: "Number of orders."
        type: simple
        agg: count
        expr: order_id

      - name: return_rate
        label: "Return Rate"
        description: "Returned orders as a share of total orders."
        type: ratio
        numerator: returned_orders
        denominator: order_count
        config:
          meta:
            format: "percent"
```

---

## Metric types

### Aggregation types

| Type | SQL generated |
|------|--------------|
| `sum` | `SUM(expr)` |
| `avg` / `average` | `AVG(expr)` |
| `min` | `MIN(expr)` |
| `max` | `MAX(expr)` |
| `count` | `COUNT(*)` |
| `count_distinct` | `COUNT(DISTINCT expr)` |
| `count_distinct_approx` | `APPROX_COUNT_DISTINCT(expr)` |

### Passthrough types (no wrapping aggregate)

| Type | Use for |
|------|---------|
| `number` | arithmetic over other metrics |
| `number_agg` | custom aggregate functions |
| `string` / `boolean` / `time` | aggregated non-numeric expressions |

---

## Field placement rules

| Field | Placement | Reason |
|-------|-----------|--------|
| `label` on a metric | directly on the metric | native dbt field, compiled into the manifest |
| `label` on a column | `config.meta.label` | placing it directly on a column raises a dbt deprecation warning |
| `description` | directly on metric or column | native dbt field |
| `format` | `config.meta.format` | custom field, not native dbt — `"percent"` or `"currency"` |
| `filter` on a metric | directly on the metric | native MetricFlow field — `{{ Dimension('entity__col') }} = 'val'` |

```yaml
metrics:
  - name: active_orders
    label: "Active Orders"
    description: "Orders in an active state."
    type: simple
    agg: count
    expr: 1
    filter: "{{ Dimension('order__status') }} = 'active'"   # top-level, native MetricFlow

columns:
  - name: region
    description: "Sales region."
    dimension:
      type: categorical
    config:
      meta:
        label: "Region"
```

**Entity definition for `join_metrics`:**

```yaml
columns:
  - name: order_id
    entity:
      type: primary
      name: order           # logical entity name used for join detection

  - name: customer_id
    entity:
      type: foreign
      name: customer        # matches the primary entity named 'customer' on another model
```

**Native metric types:**

```yaml
# simple
- name: total_orders
  type: simple
  agg: count
  expr: 1

# ratio
- name: return_rate
  type: ratio
  numerator: returned_orders
  denominator: total_orders

# derived
- name: revenue_per_order
  type: derived
  expr: total_revenue / total_orders
  input_metrics:
    - name: total_revenue
    - name: total_orders

# cumulative (running total)
- name: cumulative_revenue
  type: cumulative
  input_metric: total_revenue
```

---

## Rules

- Every metric must have a `label:` and a `description:`. They appear in BI tools and power semantic search.
- Do not mix top-level `semantic_models:` blocks with inline metrics in the same project under dbt-fusion — migrate all to inline first.
