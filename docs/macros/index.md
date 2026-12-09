# Macros

## Global usage notes

### source_model syntax

dbt itself supports references to data via
the `ref()` [function](https://docs.getdbt.com/reference/dbt-jinja-functions/ref/) for models, and the `source()`
[function](https://docs.getdbt.com/reference/dbt-jinja-functions/source)
for [dbt sources](https://docs.getdbt.com/docs/building-a-dbt-project/using-sources/).

AutomateDV provides the means for specifying sources for Data Vault structures with a `source_model` argument.

This behaves differently for the [stage](#stage) macro, which supports either style, shown below:

#### ref style

=== "model reference"

    ```yaml
    stg_customer:
    source_model: 'raw_customer'
    ```

=== "versioned model"

    ```yaml
    stg_customer:
    source_model: 'raw_customer.v1'
    ```

#### source style

=== "stage configuration"

    ```yaml
    stg_customer:
      source_model:
        tpch_sample: 'LINEITEM'
    ```

=== "source definition (schema.yml)"

    ```yaml
    version: 2
    
    sources:
      - name: tpch_sample
        database: SNOWFLAKE_SAMPLE_DATA
        schema: TPCH_SF10
        tables:
          - name: LINEITEM
          - name: CUSTOMER
          - name: ORDERS
          - name: PARTSUPP
          - name: SUPPLIER
          - name: PART
          - name: NATION
          - name: REGION
    ```

The mapping provided for the source style is in the form `source_name: table_name` which mimics the syntax for
the `source()` macro.

For all other structures (Hub, Link, Satellite, etc.) the `source_model` argument must be a string to denote a single
staging source, or a list of strings to denote multiple staging sources, which must be names of models (minus
the `.sql`).

## Global variables

AutomateDV provides
user-overridable [global variables](https://docs.getdbt.com/docs/building-a-dbt-project/building-models/using-variables#defining-variables-in-dbt_projectyml)
which allow you to configure different aspects of AutomateDV. These variables will be expanded in future versions of
AutomateDV.

### Hashing configuration 

```yaml
vars:
  hash: MD5
  concat_string: '||'
  null_placeholder_string: '^^'
  hash_content_casing: 'UPPER'
  hashdiff_content_casing: 'UPPER'
  enable_native_hashes: false
```

<div class="annotate" markdown>
#### hash (1)
</div>

1.  **Default Value:** 
    ```yaml
    hash: 'MD5'
    ```

Configure the type of hashing.

This can be one of:

- MD5
- SHA-1 
- SHA

[Read more](../best_practices/hashing.md#choosing-a-hashing-algorithm)


<div class="annotate" markdown>
#### concat_string (1)
</div>

1.  **Default Value:** 
    ```yaml
    concat_string: '||'
    ```

Configure the string value to use for concatenating strings together when hashing.

[Read more](../best_practices/hashing.md#multi-column-hashing)

<div class="annotate" markdown>
#### null_placeholder_string (1)
</div>

1.  **Default Value:** 
    ```yaml
    null_placeholder_string: '^^'
    ```

Configure the string value to use for replacing `NULL` values when hashing.

<div class="annotate" markdown>
#### hash_content_casing (1)
</div>

1.  **Default Value:** 
    ```yaml
    hash_content_casing: 'UPPER'
    ```

This variable configures whether hashed columns are normalised with `UPPER()` when calculating the hash value.
It applies to hash keys, and to hashdiffs unless [`hashdiff_content_casing`](#hashdiff_content_casing-1) is set.

This can be one of:

- UPPER
- DISABLED

=== "UPPER Example"
    === "YAML config input"
        ```yaml
        source_model: raw_source
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
        ```
    === "SQL Output"
        ```sql
        CAST((MD5_BINARY(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR))), ''))) AS BINARY(16)) AS CUSTOMER_HK
        ```
=== "DISABLED Example"
    === "YAML config input"
        ```yaml
        source_model: raw_source
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
        ```
    === "SQL Output"
        ```sql
        CAST((MD5_BINARY(NULLIF(TRIM(CAST(CUSTOMER_ID AS VARCHAR)), ''))) AS BINARY(16)) AS CUSTOMER_HK
        ```

!!! info
    We've added this config to give you more options when hashing. If there is logical difference between uppercase
    and lowercase values in your data, set this to `DISABLED` otherwise, the standard approach is to use `UPPER` 

<div class="annotate" markdown>
#### hashdiff_content_casing (1)
</div>

1.  **Default Value:** the value of `hash_content_casing`
    ```yaml
    hashdiff_content_casing: 'UPPER'
    ```

!!! tip "New in v0.12.0"

This variable configures whether hashdiff columns are normalised with `UPPER()` when calculating the hash value,
separately from hash keys. Use it to make hashdiffs case-sensitive while hash keys stay case-insensitive: a change in
casing alone (e.g. `alice` to `Alice`) then produces a new hashdiff, so a Satellite loads a new record.

This can be one of:

- UPPER
- DISABLED

The setting itself is not case-sensitive: `'DISABLED'` and `'disabled'` both work. `DISABLED` removes only the `UPPER()`
call. Values are still trimmed, and `NULL` or empty values are still replaced with the
[`null_placeholder_string`](#null_placeholder_string-1).

| `hash_content_casing` | `hashdiff_content_casing` | Hash keys | Hashdiffs |
|---|---|---|---|
| `UPPER` (default) | not set | `UPPER()` | `UPPER()` |
| `DISABLED` | not set | No `UPPER()` | No `UPPER()` |
| `UPPER` (default) | `DISABLED` | `UPPER()` | No `UPPER()` |
| `DISABLED` | `UPPER` | No `UPPER()` | `UPPER()` |

=== "DISABLED Example"
    === "YAML config input"
        ```yaml
        # dbt_project.yml
        vars:
          hashdiff_content_casing: 'DISABLED'
        ```

        ```yaml
        source_model: raw_source
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
          HASHDIFF:
            is_hashdiff: true
            columns:
              - CUSTOMER_NAME
              - CUSTOMER_DOB
              - CUSTOMER_PHONE
        ```
    === "SQL Output"
        ```sql
        CAST(MD5_BINARY(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR))), '')) AS BINARY(16)) AS CUSTOMER_HK,

        CAST(MD5_BINARY(CONCAT_WS('||',
            IFNULL(NULLIF(TRIM(CAST(CUSTOMER_DOB AS VARCHAR)), ''), '^^'),
            IFNULL(NULLIF(TRIM(CAST(CUSTOMER_NAME AS VARCHAR)), ''), '^^'),
            IFNULL(NULLIF(TRIM(CAST(CUSTOMER_PHONE AS VARCHAR)), ''), '^^')
        )) AS BINARY(16)) AS HASHDIFF
        ```

!!! warning "Changing casing on an existing Satellite"
    Changing either variable on an existing project changes the hashdiffs calculated for the same data. The next load
    then sees every record as changed and inserts a new version of each one into your Satellites. Decide on casing
    before your first load, or plan a reload of the affected Satellites.

    Upgrading on its own does not change your hashdiffs: when `hashdiff_content_casing` isn't set, hashdiffs follow
    `hash_content_casing`, as they did before this variable was added.

<div class="annotate" markdown>
#### enable_native_hashes (1)
</div>

1.  **Default Value:** 
    ```yaml
    enable_native_hashes: false
    ```

!!! tip "New in v0.11.0"

    _Applies to Databricks and Google BigQuery only_

This option allows users to enable native binary hashes in AutomateDV which uses `BINARY` (or equivalent) data types for platforms which did not 
previously hash as binary in AutomateDV. These platforms are _Databricks_ and _Google BigQuery_, which - prior to AutomateDV v0.11.0 -
created hashes using the `STRING` (or equivalent) data type.

This led to a hit on performance, and was a non-standard approach. They were originally implemented as Strings either because
the Binary data type did not exist, or as an oversight on our part. 

This flag is `false` by default to avoid breaking hash calculation for users already using 
AutomateDV on Databricks and Google BigQuery prior to v0.11.0. If you are starting a new project, 
it is **_highly recommended_** to set this to `true` from the start. 

See [Hashing by Platform](../best_practices/hashing.md#hashing-by-platform) for a full list of data types

### Ghost Record configuration

```yaml
vars:
  enable_ghost_records: false
  system_record_value: 'AUTOMATE_DV_SYSTEM'
```

#### How Ghost Records work

In the Data Vault standards, ghost records are intended to provide equi-join capabilities for PIT tables when queries on a satellite
at a point in time would otherwise return no records. Instead of having to handle NULLs and incur performance penalties for joins which
do not return records, the ghost record is a single record inserted into a Satellite upon its first creation which can be used instead.

In AutomateDV this is implemented as an optional CTE which only gets created in the above circumstances and when the `enable_ghost_records` global variable is set to `true`.

A Ghost Record does not inherently mean anything (it is for performance only), and so the value of each column is set to `NULL` or a sensible _meaningless_ value. 

The below tables describe what a ghost record will look like:

=== "Parameters"

    | Parameter                        | Value                            |
    |----------------------------------|----------------------------------|
    | src_pk (hash)                    | All zeros (see below)            |
    | src_hashdiff (hash)              | All zeros (see below)            |
    | src_payload (Any)                | NULL                             |
    | src_extra_columns (Any)          | NULL                             |
    | src_eff (Date/Timestamp)         | 1900-01-01 / 1900-01-01 00:00:00 |
    | src_ldts (Date/Timestamp)        | 1900-01-01 / 1900-01-01 00:00:00 |
    | src_source (String)              | AUTOMATE_DV_SYSTEM (default)     |

=== "Data"

    | CUSTOMER_HK | HASHDIFF  | CUSTOMER_NAME | CUSTOMER_DOB | CUSTOMER_PHONE | EFFECTIVE_FROM      | LOAD_DATETIME       | RECORD_SOURCE      |
    |-------------|-----------|---------------|--------------|----------------|---------------------|---------------------|--------------------|
    | 000000...   | 000000... | _NULL_        | _NULL_       | _NULL_         | 1900-01-01 00:00:00 | 1900-01-01 00:00:00 | AUTOMATE_DV_SYSTEM |

The ghost record's hash key and hashdiff are all zeros, matching the hash's type and length:

| Hash type                                                             | Ghost value                                                                  |
|-----------------------------------------------------------------------|------------------------------------------------------------------------------|
| Binary: Snowflake, SQL Server, Postgres, and BigQuery/Databricks with `enable_native_hashes` | Zero **bytes**: 16 (MD5), 20 (SHA-1) or 32 (SHA-256). In hex, 32, 40 or 64 zeros. |
| String: BigQuery and Databricks (the default)                          | The **text** `0000...`: 32 (MD5), 40 (SHA-1) or 64 (SHA-256) characters     |

!!! warning "Changed in v0.12.0: Postgres, and Databricks with native hashes"

    Before v0.12.0, the ghost record's hash key and hashdiff on Postgres, and on Databricks with `enable_native_hashes`,
    were the text `0000...` stored as binary (32 bytes of the character `0` for MD5) rather than zero bytes.
    Existing satellites get a second ghost record on their next load. See the [migration guide](../migration_guides.md#migrating-from-0115-to-0120)
    to remove the old one.


!!! tip "Improved Ghost Record handling"

    Since v0.11.0, Ghost record types are inferred from the source instead of parameter-based inference. 
    This prevents incorrect representations for composite key columns (e.g., a non-binary column in src_pk). 
    While thoroughly tested, some edge cases may yield unpredictable results.
    [**_Please_** let us know](https://github.com/Datavault-UK/automate-dv/issues) if you find any anomalies!

#### enable_ghost_records

Enable the use of ghost records in your project. This can either be true or false, `true` will enable the configuration and `false` will disable it.

This will insert a ghost record to a satellite table whether it is a new table or pre-existing. 

Before adding the ghost record, the satellite macro will check there is not already one loaded.

!!! note
    If this is enabled on an existing project, the ghost-records will be inserted into the satellite on the first dbt run after enabling **_only_**

#### system_record_value

This will set the record source system for the ghost record. The default is `AUTOMATE_DV_SYSTEM` and can be changed to any string.

!!! note
    If this is changed on an existing project, the source system of already loaded ghost records will not be changed unless you `--full-refresh`.

#### Source model requirements

A ghost record takes its column types from the Satellite's source model (usually a stage), so that source model must
exist in your warehouse as a table or view when the Satellite is built. Ephemeral source models are not supported.

`dbt run` and `dbt build` build the source model first, so normally there is nothing to do. If AutomateDV can't read
the source model's columns, or the key, hashdiff, load date or record source column is missing from it, it raises an
error starting with `create_ghost_record:` that says what to do, e.g. build or rebuild the source model.

!!! tip "New in v0.12.0"
    These errors are only raised by commands that execute SQL (`run`, `build`, `test`, `show`, `retry`,
    `snapshot`). `dbt compile`, `dbt docs generate` and `dbt parse` log them as warnings instead, so you can compile a
    project before its source models are built.

#### Ghost records in dbt unit tests

In a dbt unit test, the source model is a CTE built from the test's fixtures, so AutomateDV can't read column types
from it. Instead, it looks for the real source model in the same database and schema as the model under test, so build
the source model there first (e.g. `dbt run --select stg_customer`).

If the source model lives somewhere else, or the test runs with `--defer`, override
`automate_dv.ghost_record_source_relation` in the unit test with the relation to read. It accepts
`'identifier'`, `'schema.identifier'` or `'database.schema.identifier'`:

```yaml
unit_tests:
  - name: test_sat_customer_ghost_record
    model: sat_customer
    overrides:
      vars:
        enable_ghost_records: true
      macros:
        automate_dv.ghost_record_source_relation: 'my_database.my_schema.stg_customer'
    given:
      ...
```

#### Composite keys with string hashes

On Google BigQuery and Databricks without [native hashes](#enable_native_hashes-1), hashes are `STRING` values. A ghost
record can't tell a `STRING` hash apart from a `STRING` column in a multi-column `src_pk`, so that column is filled with
zeros (`0000...`) like the hash, rather than `NULL`. With native hashes, and on the other platforms, it is `NULL`.

### NULL Key configurations

```yaml
vars:
  null_key_required: '-1'
  null_key_optional: '-2'
```

#### null_key_required

Configure the string value to use for replacing `NULL` values found in keys where a value is required, e.g. prior to
hashing.
By default, this is '-1'.

#### null_key_optional

Configure the string value to use for replacing `NULL` values found in optional keys. By default, this is '-2'.

[Read more](../best_practices/null_handling.md)

### Other global variables

```yaml
vars:
  escape_char_left: '"'
  escape_char_right: '"'
  max_datetime: '9999-12-31 23:59:59.999999'
```

#### max_datetime

Configure the value for the maximum datetime.

This value will be used for showing that a record's effectivity is 'open' or 'current' in certain circumstances.

The default is variations on `9999-12-31 23:59:59.999999` where there is more or less nanosecond precision (9's after the .) depending on platform.

#### escape_char_left/escape_char_right

Configure the characters to use to delimit SQL column names when [escaping](stage_macro_configurations.md#escaping-column-names-that-are-not-sql-compliant). 
Column names are delimited when using the [escaping](stage_macro_configurations.md#escaping-column-names-that-are-not-sql-compliant) feature of AutomateDV, 
and by default both the delimiting characters are double quotes following the SQL:1999 standard. 
If these are set to an empty string then the default for the platform will be used when the escaping feature is enabled.

Here are some examples for different platforms:

=== "Google BigQuery"

    ```yaml
    ...
    vars:
      escape_char_left: '`'
      escape_char_right: '`'
    ```

=== "MS SQL Server"

    ```yaml
    ...
    vars:
      escape_char_left: '['
      escape_char_right: ']'
    ```

=== "MS SQL Server with QUOTED_IDENTIFIER ON"

    ```yaml
    ...
    vars:
      escape_char_left: '"'
      escape_char_right: '"'
    ```

## Table templates

###### (macros/tables)

These macros are the core of the package and can be called in your models to build the different types of tables needed
for your Data Vault 2.0 Data Warehouse.

### hub

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/hub.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/hub.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/hub.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/hub.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/hub.sql)

Generates SQL to build a Hub table using the provided parameters.

#### Usage

``` jinja

{{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_ldts=src_ldts,
                   src_extra_columns=src_extra_columns,
                   src_source=src_source, source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_nk            | Source natural key column                   | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |

??? video "Video Tutorial"
    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/DDc0hS_XCpo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

!!! tip
    [Read the tutorial](../tutorial/tut_hubs.md) for more details

#### Example Metadata

[See examples](../metadata.md#hubs)

#### Example Output

=== "Snowflake"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/hubs/hub_customer.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/hubs/hub_customer_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/hubs/hub_orders_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/hubs/hub_orders_multi_source_incremental.sql"
        ```

=== "Google BigQuery"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/hubs/hub_customer.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/hubs/hub_customer_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/hubs/hub_orders_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/hubs/hub_orders_multi_source_incremental.sql"
        ```

=== "MS SQL Server"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/hubs/hub_customer.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/hubs/hub_customer_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/hubs/hub_orders_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/hubs/hub_orders_multi_source_incremental.sql"
        ```

=== "Postgres"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/hubs/hub_customer.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/hubs/hub_customer_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/hubs/hub_orders_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/hubs/hub_orders_multi_source_incremental.sql"
        ```

=== "Databricks"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/hubs/hub_customer.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/hubs/hub_customer_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/hubs/hub_orders_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/hubs/hub_orders_multi_source_incremental.sql"
        ```
___

### link

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/link.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/link.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/link.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/link.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/link.sql)

Generates SQL to build a Link table using the provided parameters.

#### Usage

``` jinja
{{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                    src_extra_columns=src_extra_columns,
                    src_source=src_source, source_model=source_model) }}
```                                             

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_fk            | Source foreign key column(s)                | List[String]        | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |

??? video "Video Tutorial"
    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/ztvvaYOcTvc" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

!!! tip
    [Read the tutorial](../tutorial/tut_links.md) for more details

#### Example Metadata

[See examples](../metadata.md#links)

#### Example Output

=== "Snowflake"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/links/link_customer_order.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/links/link_customer_order_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/links/link_customer_order_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/links/link_customer_order_multi_source_incremental.sql"
        ```

=== "Google BigQuery"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/links/link_customer_order.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/links/link_customer_order_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/links/link_customer_order_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/links/link_customer_order_multi_source_incremental.sql"
        ```

=== "MS SQL Server"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/links/link_customer_order.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/links/link_customer_order_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/links/link_customer_order_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/links/link_customer_order_multi_source_incremental.sql"
        ```

=== "Postgres"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/links/link_customer_order.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/links/link_customer_order_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/links/link_customer_order_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/links/link_customer_order_multi_source_incremental.sql"
        ```

=== "Databricks"

    === "Single-Source (Base Load)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/links/link_customer_order.sql"
        ```
    
    === "Single-Source (Incremental Loads)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/links/link_customer_order_incremental.sql"
        ```
    
    === "Multi-Source (Base Load)"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/links/link_customer_order_multi_source.sql"
        ```
    
    === "Multi-Source (Incremental Loads)"
 
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/links/link_customer_order_multi_source_incremental.sql"
        ```
___

### nh_link

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/t_link.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/t_link.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/t_link.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/t_link.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/t_link.sql)

Generates SQL to build a Non-historized Link table using the provided parameters.

!!! note
    As of AutomateDV v0.11.5, this replaces the `t_link()` macro. 
    The `t_link()` macro is deprecated but still available for backwards compatibility.    

#### Usage

``` jinja
{{ automate_dv.nh_link(src_pk=src_pk, src_fk=src_fk, src_payload=src_payload,
                       src_extra_columns=src_extra_columns,
                       src_eff=src_eff, src_ldts=src_ldts, 
                       src_source=src_source, source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_fk            | Source foreign key column(s)                | List[String]        | :fontawesome-solid-circle-check:{ .required }     |
| src_payload       | Source payload column(s)                    | List[String]        | :fontawesome-solid-circle-minus:{ .not-required } |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_eff           | Source effective from column                | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | String              | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | String              | :fontawesome-solid-circle-check:{ .required }     |

!!! tip
    [Read the tutorial](../tutorial/tut_nh_links.md) for more details

#### Example Metadata

[See examples](../metadata.md#transactional-links)

#### Example Output

=== "Snowflake"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/t_links/t_link_transactions.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/t_links/t_link_transactions_incremental.sql"
        ```

=== "Google BigQuery"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/t_links/t_link_transactions.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/t_links/t_link_transactions_incremental.sql"
        ```

=== "MS SQL Server"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/t_links/t_link_transactions.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/t_links/t_link_transactions_incremental.sql"
        ```

=== "Postgres"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/t_links/t_link_transactions.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/t_links/t_link_transactions_incremental.sql"
        ```

=== "Databricks"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/t_links/t_link_transactions.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/t_links/t_link_transactions_incremental.sql"
        ```


___

### sat

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/`sat`.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/sat.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/sat.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/sat.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/sat.sql)

Generates SQL to build a Satellite table using the provided parameters.

#### Usage

``` jinja
{{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff, src_payload=src_payload,
                   src_extra_columns=src_extra_columns,
                   src_eff=src_eff, src_ldts=src_ldts, 
                   src_source=src_source, source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_hashdiff      | Source hashdiff column                      | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_payload       | Source payload column(s)                    | List[String]        | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_eff           | Source effective from column                | String              | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | String              | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | String              | :fontawesome-solid-circle-check:{ .required }     |

??? video "Video Tutorial"
    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/9-5ibeTbT80" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

!!! tip
    [Read the tutorial](../tutorial/tut_satellites.md) for more details

#### Satellite Behaviour Flags

This section covers global variables ([var](https://docs.getdbt.com/docs/build/project-variables)) and [config](https://docs.getdbt.com/reference/model-configs#configuring-models) options that affect the behaviour of satellites.

| Parameter            | Description                                             | Type    | Flag type | Required?                                         |
|----------------------|---------------------------------------------------------|---------|-----------|---------------------------------------------------|
| apply_source_filter  | Adds additional logic to filter the `source_model` data | Boolean | config    | :fontawesome-solid-circle-minus:{ .not-required } |
| enable_ghost_records | Adds a single ghost record to the satellite             | Boolean | var       | :fontawesome-solid-circle-minus:{ .not-required } |


=== "apply_source_filter (config)"

    !!! tip "Added in v0.10.1"

    This config option adds a WHERE clause (in incremental mode) using an additional CTE in the SQL code to filter the `source_model`'s data

    This ensures that records in the source data are filtered so that only records with `src_ldts` after the MAX ldts in the existing Satellite
    are processed during the satellite load.

    **It is intended for this config option to be used if you cannot guarantee atomic/idempotent batches i.e. only data which has not been loaded yet in your stage data.**

    === "config level (compatible with dbt Core)"

        ```sql

        -- sat_customer_details.sql
        {{
          config(
            apply_source_filter = true
          )
        }}

        {% set src_pk = ... %}
        ...

        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff, src_payload=src_payload,
                           src_extra_columns=src_extra_columns,
                           src_eff=src_eff, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}

        ```

    === "meta level (compatible with dbt Core and Fusion)"

        ```sql

        -- sat_customer_details.sql
        {{
          config(
            meta={'apply_source_filter': true}
          )
        }}

        {% set src_pk = ... %}
        ...

        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff, src_payload=src_payload,
                           src_extra_columns=src_extra_columns,
                           src_eff=src_eff, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}

        ```

    !!! note "Configuration: config level vs. meta level"
        The `apply_source_filter` config can be provided in two ways:

        - **config level** (compatible with dbt Core): Set directly under `config()`
        - **meta level** (compatible with dbt Core and Fusion): Place within a `meta` dict under `config()`
    
=== "enable_ghost_records (var)"

    This global variable option enables additional logic to add a ghost record **_upon first creation_** OR **_once when running in incremental mode_** 
    if a ghost record has not already been added.
    
    [Read more](#ghost-record-configuration) about ghost records. 

#### Providing the `src_eff` parameter

Prior to AutomateDV v0.11.1, the `src_eff` parameter was not used in the Satellite SQL logic, but simply selected from source for metadata purposes.

The intent behind this was to allow for reasoning about bi-temporality in downstream structures

As of v0.11.1, the `src_eff` parameter is more than just metadata and will be used for improving the ordering logic **_when provided_**.

This fixes a bug present prior to v0.11.1 which would struggle with multiple changes to the same keys in the same batch which may occur or 
be sent in the wrong order due to source data issues or as a by-product of the business processes. 

The `src_eff` parameter remains optional, so this logic is only introduced should you provide the `src_eff` parameter to the `sat()` macro.

Please see this [GitHub Issue](https://github.com/Datavault-UK/automate-dv/issues/253) for more detail around the decision to introduce this change. 

#### Example Metadata

[See examples](../metadata.md#satellites)

#### Example Output

=== "Snowflake"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/satellites/satellite.sql"
        ```
    
    === "Incremental Loads"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/satellites/satellite_incremental.sql"
        ```

    === "Base Load with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/satellites/satellite_ghost.sql"
        ```

    === "Incremental Loads with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/satellites/satellite_ghost_incremental.sql"
        ```

=== "Google BigQuery"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/satellites/satellite.sql"
        ```
    
    === "Incremental Loads"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/satellites/satellite_incremental.sql"
        ```

    === "Base Load with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/satellites/satellite_ghost.sql"
        ```

    === "Incremental Loads with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/satellites/satellite_ghost_incremental.sql"
        ```

=== "MS SQL Server"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/satellites/satellite.sql"
        ```
    
    === "Incremental Loads"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/satellites/satellite_incremental.sql"
        ```

    === "Base Load with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/satellites/satellite_ghost.sql"
        ```

    === "Incremental Loads with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/satellites/satellite_ghost_incremental.sql"
        ```

=== "Postgres"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/satellites/satellite.sql"
        ```
    
    === "Incremental Loads"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/satellites/satellite_incremental.sql"
        ```

    === "Base Load with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/satellites/satellite_ghost.sql"
        ```

    === "Incremental Loads with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/satellites/satellite_ghost_incremental.sql"
        ```

=== "Databricks"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/satellites/satellite.sql"
        ```
    
    === "Incremental Loads"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/satellites/satellite_incremental.sql"
        ```

    === "Base Load with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/satellites/satellite_ghost.sql"
        ```

    === "Incremental Loads with Ghost Record"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/satellites/satellite_ghost_incremental.sql"
        ```

#### Hashdiff Aliasing

If you have multiple Satellites using a single stage as its data source, then you will need to
use [hashdiff aliasing](../best_practices/hashing.md#hashdiff-aliasing)

#### Excluding columns from the payload

An `exclude_columns` flag can be provided for payload columns which will invert the selection of columns provided in the list of columns.

This is extremely useful when a payload is composed of many columns, and you do not wish to individually provide all the columns.

```yaml
{%- set yaml_metadata -%}
source_model: v_stg_orders
src_pk: CUSTOMER_HK
src_hashdiff: CUSTOMER_HASHDIFF
src_payload:
  exclude_columns: true
  columns:
    - NAME
    - PHONE
src_eff: EFFECTIVE_FROM
src_ldts: LOAD_DATETIME
src_source: RECORD_SOURCE
{%- endset -%}

{% set metadata_dict = fromyaml(yaml_metadata) %}

{{ automate_dv.sat(src_pk=metadata_dict["src_pk"],
                   src_hashdiff=metadata_dict["src_hashdiff"],
                   src_payload=metadata_dict["src_payload"],
                   src_eff=metadata_dict["src_eff"],
                   src_ldts=metadata_dict["src_ldts"],
                   src_source=metadata_dict["src_source"],
                   source_model=metadata_dict["source_model"]) }}

```

Using the configuration in the above snippet, if we had the following columns: `NAME, PHONE, ADDRESS_LINE_1, EMAIL_ADDRESS, DOB,...`

The satellite payload would be created with the following columns: `ADDRESS_LINE_1, EMAIL_ADDRESS, DOB,...`


___

### eff_sat

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/eff_sat.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/eff_sat.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/eff_sat.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/eff_sat.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/eff_sat.sql)

Generates SQL to build an Effectivity Satellite table using the provided parameters.

#### Usage

``` jinja
{{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                       src_start_date=src_start_date, src_end_date=src_end_date,
                       src_extra_columns=src_extra_columns,
                       src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                       source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_dfk           | Source driving foreign key column           | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_sfk           | Source secondary foreign key column         | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| src_start_date    | Source start date column                    | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_end_date      | Source end date column                      | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_eff           | Source effective from column                | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | String              | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | String              | :fontawesome-solid-circle-check:{ .required }     |

!!! tip
    [Read the tutorial](../tutorial/tut_eff_satellites.md) for more details

#### Example Metadata

[See examples](../metadata.md#effectivity-satellites)

#### Example Output

=== "Snowflake"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/eff_sats/eff_sat_customer_order.sql"
        ```
    
    === "With auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/eff_sats/eff_sat_customer_order_incremental.sql"
        ```

    === "Without auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/eff_sats/eff_sat_customer_order_incremental_nae.sql"
        ```

=== "Google BigQuery"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/eff_sats/eff_sat_customer_order.sql"
        ```
    
    === "With auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/eff_sats/eff_sat_customer_order_incremental.sql"
        ```

    === "Without auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/eff_sats/eff_sat_customer_order_incremental_nae.sql"
        ```


=== "MS SQL Server"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/eff_sats/eff_sat_customer_order.sql"
        ```
    
    === "With auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/eff_sats/eff_sat_customer_order_incremental.sql"
        ```

    === "Without auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/eff_sats/eff_sat_customer_order_incremental_nae.sql"
        ```


=== "Postgres"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/eff_sats/eff_sat_customer_order.sql"
        ```
    
    === "With auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/eff_sats/eff_sat_customer_order_incremental.sql"
        ```

    === "Without auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/eff_sats/eff_sat_customer_order_incremental_nae.sql"
        ```


=== "Databricks"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/eff_sats/eff_sat_customer_order.sql"
        ```
    
    === "With auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/eff_sats/eff_sat_customer_order_incremental.sql"
        ```

    === "Without auto end-dating (Incremental)"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/eff_sats/eff_sat_customer_order_incremental_nae.sql"
        ```

#### Auto end-dating

Auto end-dating is enabled by providing a config option as below:

=== "config level (compatible with dbt Core)"

    ``` jinja
    {{ config(is_auto_end_dating=true) }}

    {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                           src_start_date=src_start_date, src_end_date=src_end_date,
                           src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model) }}
    ```

=== "meta level (compatible with dbt Core and Fusion)"

    ``` jinja
    {{ config(meta={'is_auto_end_dating': true}) }}

    {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                           src_start_date=src_start_date, src_end_date=src_end_date,
                           src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model) }}
    ```

!!! note "Configuration: config level vs. meta level"
    The `is_auto_end_dating` config can be provided in two ways:

    - **config level** (compatible with dbt Core): Set directly under `config()`
    - **meta level** (compatible with dbt Core and Fusion): Place within a `meta` dict under `config()`

This will enable 3 extra CTEs in the Effectivity Satellite SQL generated by the macro. Examples of this SQL are in the
Example Output section above. The result of this will be additional effectivity records with end dates included, which
will aid business logic and creation of presentation layer structures downstream.

In most cases where Effectivity Satellites are recording 1-1 or 1-M relationships, this feature can be safely enabled.
In situations where a M-M relationship is being modelled/recorded, it becomes impossible to infer end dates. This
feature is disabled by default because it could be considered an application of a business rule:
The definition of the 'end' of a relationship is considered business logic which should happen in the Business Vault.

[Read the Effectivity Satellite tutorial](../tutorial/tut_eff_satellites.md) for more information.

!!! warning
    We have implemented the auto end-dating feature to cover most use cases and scenarios, but caution should be
    exercised if you are unsure.

___

### ma_sat

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/ma_sat.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/ma_sat.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/ma_sat.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/ma_sat.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/ma_sat.sql)

Generates SQL to build a Multi-Active Satellite (MAS) table.

#### Usage

``` jinja
{{ automate_dv.ma_sat(src_pk=src_pk, src_cdk=src_cdk, src_hashdiff=src_hashdiff, 
                      src_payload=src_payload, src_eff=src_eff,
                      src_extra_columns=src_extra_columns, src_ldts=src_ldts, 
                      src_source=src_source, source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_cdk           | Source child dependent key(s) column(s)     | List[String]        | :fontawesome-solid-circle-check:{ .required }     |
| src_hashdiff      | Source hashdiff column                      | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_payload       | Source payload column(s)                    | List[String]        | :fontawesome-solid-circle-check:{ .required }     |
| src_eff           | Source effective from column                | String              | :fontawesome-solid-circle-minus:{ .not-required } |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID | String              | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                          | String              | :fontawesome-solid-circle-check:{ .required }     |

!!! tip
    [Read the tutorial](../tutorial/tut_multi_active_satellites.md) for more details

#### Example Metadata

[See examples](../metadata.md#multi-active-satellites-mas)

#### Example Output

=== "Snowflake"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/ma_sats/ma_sat_customer_address.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/ma_sats/ma_sat_customer_address_incremental.sql"
        ```

=== "Google BigQuery"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/ma_sats/ma_sat_customer_address.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/ma_sats/ma_sat_customer_address_incremental.sql"
        ```

=== "MS SQL Server"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/ma_sats/ma_sat_customer_address.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/ma_sats/ma_sat_customer_address_incremental.sql"
        ```

=== "Postgres"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/ma_sats/ma_sat_customer_address.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/raw_vault/ma_sats/ma_sat_customer_address_incremental.sql"
        ```

=== "Databricks"

    === "Base Load"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/ma_sats/ma_sat_customer_address.sql"
        ```
    
    === "Incremental Loads"
    
        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/raw_vault/ma_sats/ma_sat_customer_address_incremental.sql"
        ```

### xts

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/xts.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/xts.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/xts.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/xts.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/xts.sql)

Generates SQL to build an Extended Tracking Satellite table using the provided parameters.

#### Usage

``` jinja
{{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, 
                   src_extra_columns=src_extra_columns, src_ldts=src_ldts,
                   src_source=src_source, source_model=source_model) }}`
```

#### Parameters

| Parameter         | Description                                                    | Type                | Required?                                         |
|-------------------|----------------------------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                                      | String/List         | :fontawesome-solid-circle-check:{ .required }     |
| src_satellite     | Dictionary of source satellite name column and hashdiff column | Dictionary          | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source                       | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date/timestamp column                              | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_source        | Name of the column containing the source ID                    | String/List         | :fontawesome-solid-circle-check:{ .required }     |
| source_model      | Staging model name                                             | String/List         | :fontawesome-solid-circle-check:{ .required }     |

!!! tip
    [Read the tutorial](../tutorial/tut_xts.md) for more details

!!! note "Understanding the src_satellite parameter"
    [Read More](../metadata.md#understanding-the-src_satellite-parameter)

#### Example Metadata

[See examples](../metadata.md#extended-tracking-satellites-xts)

#### Example Output

=== "Snowflake"

    === "Single-Source"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/xts/xts_customer_phone.sql"
        ```

    === "Single-Source with Multiple Satellite Feeds"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/xts/xts_customer_phone_multi_sat.sql"
        ```

    === "Multi-Source"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/xts/xts_customer_phone_multi_source.sql"
        ```

=== "Google Bigquery"

    === "Single-Source"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/xts/xts_customer_phone.sql"
        ```

    === "Single-Source with Multiple Satellite Feeds"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/xts/xts_customer_phone_multi_sat.sql"
        ```

    === "Multi-Source"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/raw_vault/xts/xts_customer_phone_multi_source.sql"
        ```

=== "MS SQL Server"

    === "Single-Source"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/xts/xts_customer_phone.sql"
        ```

    === "Single-Source with Multiple Satellite Feeds"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/xts/xts_customer_phone_multi_sat.sql"
        ```

    === "Multi-Source"
        
        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/raw_vault/xts/xts_customer_phone_multi_source.sql"
        ```

### pit

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/pit.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/pit.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/pit.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/pit.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/pit.sql)

!!! warning 
    **Deprecated since v0.11.0**

    Since AutomateDV v0.11.0, the **pit()** macro is now deprecated. This is because it is not currently fit-for-purpose and needs significant usability
    and peformance improvements, as well as a design overhaul. An improved implementation will be released in a future version of AutomateDV.

Generates SQL to build a Point-In-Time (PIT) table.

``` jinja
{{ automate_dv.pit(src_pk=src_pk, 
                   as_of_dates_table=as_of_dates_table,
                   satellites=satellites,
                   stage_tables_ldts=stage_tables_ldts,
                   src_ldts=src_ldts,
                   source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                  | Type    | Required?                                     |
|-------------------|----------------------------------------------|---------|-----------------------------------------------|
| src_pk            | Source primary key column                    | String  | :fontawesome-solid-circle-check:{ .required } |
| as_of_dates_table | Name for the As of Date table                | String  | :fontawesome-solid-circle-check:{ .required } |
| satellites        | Dictionary of satellite reference mappings   | Mapping | :fontawesome-solid-circle-check:{ .required } |
| stage_tables_ldts | Dictionary of stage table reference mappings | Mapping | :fontawesome-solid-circle-check:{ .required } |
| src_ldts          | Source load date timestamp column            | String  | :fontawesome-solid-circle-check:{ .required } |
| source_model      | Hub model name                               | String  | :fontawesome-solid-circle-check:{ .required } |

!!! tip
    [Read the tutorial](../tutorial/tut_point_in_time.md) for more details

#### Example Metadata

[See examples](../metadata.md#point-in-time-pit-tables)

#### Example Output

=== "Snowflake"

    === "Base Load"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/query_helpers/pits/base_load.sql"
        ```

    === "Incremental Load"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/query_helpers/pits/incremental_load.sql"
        ```

#### As Of Date Tables

An As of Date table contains a single column of dates (a date spine) used to construct the history in the PIT. A typical
structure will contain a date range where the date interval will be short, such as every day or every hour, followed by
a period of time after which the date intervals are slightly larger.

An example history could be end of day values for 3 months followed by another 3 months of end of week values. The As of
Date table would then contain a datetime for each entry to match this.

As the days pass, the As of Dates should change to reflect this with dates being removed off the end and new dates
added.

If we use the 3-month example from before, and a week had passed since when we had created the As of Date table, then it
would still contain 3 months worth of end of day values followed by 3 months of end of week values but shifted a week
forward to reflect the current date.

Think of As of Date tables as essentially a rolling window of time.

!!! note 
    At the current release of AutomateDV there is no functionality that auto generates this table for you, so you
    will have to supply this yourself. For further information, please check the tutorial [page](../tutorial/tut_as_of_date.md).

    Another caveat is that even though the As of Date table can take any name, you need to make sure it's defined 
    accordingly in the `as_of_dates_table` metadata parameter (see the [metadata section](../metadata.md#point-in-time-pit-tables) 
    for PITs). The column name in the As of Date table is currently defaulted to 'AS_OF_DATE' and it cannot be changed.

___

### bridge

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/snowflake/bridge.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/bigquery/bridge.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/sqlserver/bridge.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/databricks/bridge.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/automate-dv/blob/v0.11.0/macros/tables/postgres/bridge.sql)

!!! warning 
    **Deprecated since v0.11.0**

    Since AutomateDV v0.11.0, the **bridge()** macro is now deprecated. This is because it is not currently fit-for-purpose and needs significant usability
    and peformance improvements, as well as a design overhaul. An improved implementation will be released in a future version of AutomateDV.

Generates SQL to build a simple Bridge table, starting from a Hub and 'walking' through one or more associated Links (
and their Effectivity Satellites), using the provided parameters.

For the current version, Effectivity Satellite auto end dating must be enabled.

#### Usage

``` jinja
{{ automate_dv.bridge(source_model=source_model, src_pk=src_pk,
                      src_ldts=src_ldts,
                      bridge_walk=bridge_walk,
                      as_of_dates_table=as_of_dates_table,
                      stage_tables_ldts=stage_tables_ldts) }}
```

#### Parameters

| Parameter         | Description                                                                 | Type    | Required?                                     |
|-------------------|-----------------------------------------------------------------------------|---------|-----------------------------------------------|
| source_model      | Starting Hub model name                                                     | String  | :fontawesome-solid-circle-check:{ .required } |
| src_pk            | Starting Hub primary key column                                             | String  | :fontawesome-solid-circle-check:{ .required } |
| src_ldts          | Starting Hub load date timestamp                                            | String  | :fontawesome-solid-circle-check:{ .required } |
| bridge_walk       | Dictionary of bridge reference mappings                                     | Mapping | :fontawesome-solid-circle-check:{ .required } |
| as_of_dates_table | Name for the As of Date table                                               | String  | :fontawesome-solid-circle-check:{ .required } |
| stage_tables_ldts | Dictionary of stage table reference mappings and their load date timestamps | Mapping | :fontawesome-solid-circle-check:{ .required } |

!!! tip
    [Read the tutorial](../tutorial/tut_bridges.md) for more details

#### Example Metadata

[See examples](../metadata.md#bridge-tables)

#### Example Output

=== "Snowflake"

    === "Base Load"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/query_helpers/bridges/base_load.sql"
        ```

    === "Incremental Load"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/query_helpers/bridges/incremental_load.sql"
        ```

=== "Google Bigquery"
    Example Coming soon!

=== "MS SQL Server"
    Example Coming soon!

=== "Postgres"
    Example Coming soon!

=== "Databricks"
    Example Coming soon!

#### As Of Date Table Structures

An As of Date table contains a single column of dates used to construct the history in the Bridge table.

!!! note

    At the current release of AutomateDV there is no functionality that auto generates this table for you, so you will 
    have to supply this yourself. For further information, please check the tutorial [page](../tutorial/tut_as_of_date.md).
    
    Another caveat is that even though the As of Date table can take any name, you need to make sure it's defined 
    accordingly in the `as_of_dates_table` metadata parameter (see the [metadata section](../metadata.md#bridge-tables) 
    for Bridges). The column name in the As of Date table is currently defaulted to 'AS_OF_DATE' and it cannot be changed.

___

### ref_table

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/dbtvault/blob/v0.10.0/macros/tables/snowflake/ref_table.sql)
[![BigQuery](../assets/images/platform_icons/bigquery.png)](https://github.com/Datavault-UK/dbtvault/blob/v0.10.0/macros/tables/bigquery/ref_table.sql)
[![SQLServer](../assets/images/platform_icons/sqlserver.png)](https://github.com/Datavault-UK/dbtvault/blob/v0.10.0/macros/tables/sqlserver/ref_table.sql)
[![Databricks](../assets/images/platform_icons/databricks.png)](https://github.com/Datavault-UK/dbtvault/blob/v0.10.0/macros/tables/databricks/ref_table.sql)
[![Postgres](../assets/images/platform_icons/postgres.png)](https://github.com/Datavault-UK/dbtvault/blob/v0.10.0/macros/tables/postgres/ref_table.sql)

Generates SQL to build a Reference table using the provided parameters.

#### Usage

``` jinja

{{ automate_dv.ref_table(src_pk=src_pk, src_ldts=src_ldts,
                         src_extra_columns=src_extra_columns,
                         src_ldts=src_ldts, src_source=src_source,
                         source_model=source_model) }}
```

#### Parameters

| Parameter         | Description                                 | Type                | Required?                                         |
|-------------------|---------------------------------------------|---------------------|---------------------------------------------------|
| src_pk            | Source primary key column                   | String              | :fontawesome-solid-circle-check:{ .required }     |
| src_extra_columns | Select arbitrary columns from the source    | List[String]/String | :fontawesome-solid-circle-minus:{ .not-required } |
| src_ldts          | Source load date timestamp column           | String              | :fontawesome-solid-circle-minus:{ .not-required } |
| src_source        | Name of the column containing the source ID | String              | :fontawesome-solid-circle-minus:{ .not-required } |
| source_model      | Staging model name                          | String              | :fontawesome-solid-circle-check:{ .required }     |

!!! tip
    [Read the tutorial](../tutorial/tut_ref_tables.md) for more details

#### Example Metadata

[See examples](../metadata.md#reference-tables)

#### Example Output

=== "Base Load"

    ```sql
    --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/ref_tables/ref_tables_base.sql"
    ```

=== "Incremental Load"

    ```sql
    --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/ref_tables/ref_tables_incremental.sql"
    ```

___

### lat_sat

###### view source:

[![Snowflake](../assets/images/platform_icons/snowflake.png)](https://github.com/Datavault-UK/automate-dv/blob/master/macros/tables/snowflake/lat_sat.sql)

Generates SQL to build a Latest Satellite using the provided parameters.

A Latest Satellite returns exactly one record per primary key from an existing [Satellite](#sat): the record
with the most recent value in the column provided as `src_latest`. This is useful for downstream structures and queries
which only need the current state of each key, without having to implement this logic themselves.

!!! warning "Snowflake only"
    The `lat_sat` macro is currently only supported on Snowflake. Support for other platforms will be released in a 
    future version of AutomateDV.

!!! note
    Unlike the other table macros, a Latest Satellite is built on top of a Satellite rather than a stage. 
    The `source_model` should be the name of the Satellite model, **not** the staging model. 
    We recommend materialising Latest Satellites as a `view`, so that they always reflect the current contents of the 
    Satellite.

#### Usage

``` jinja
{{ automate_dv.lat_sat(src_pk=src_pk, src_latest=src_latest,
                       source_model=source_model) }}
```

#### Parameters

| Parameter    | Description                                       | Type                | Required?                                     |
|--------------|---------------------------------------------------|---------------------|-----------------------------------------------|
| src_pk       | Source primary key column                         | List[String]/String | :fontawesome-solid-circle-check:{ .required } |
| src_latest   | Source column used to determine the latest record | String              | :fontawesome-solid-circle-check:{ .required } |
| source_model | Satellite model name                              | String              | :fontawesome-solid-circle-check:{ .required } |

!!! tip "Choosing a `src_latest` column"
    Any date or timestamp column in the Satellite can be provided as `src_latest`, depending on how you wish to 
    define the latest record. For example, use the effective from column to get the latest record in business 
    time, or the load date timestamp to get the most recently loaded record.

#### Latest Satellite Behaviour

The SQL generated by the macro selects all columns from the source Satellite and keeps the first record per `src_pk` 
when ordered by the column provided as `src_latest`, in descending order.

=== "Latest Record Selection"

    The latest record is determined by the column provided as `src_latest` **_only_**.

    This means that if a later load contains a record with an older `src_latest` value than one already loaded, the 
    record with the most recent `src_latest` value will still be returned, regardless of when it was loaded.

=== "NULL Values"

    `NULL` values in the column provided as `src_latest` are always sorted last. This ensures the behaviour is consistent 
    and does not depend on platform defaults or Snowflake's `DEFAULT_NULL_ORDERING` parameter.

    - If a key has a record with a `NULL` `src_latest` value amongst non-`NULL` records, the latest non-`NULL` record 
      will be returned.
    - If a key **_only_** has records with a `NULL` `src_latest` value, a record will still be returned for that key.

=== "Ghost Records"

    If [ghost records](#ghost-record-configuration) are enabled for the source Satellite, the ghost record 
    will be carried through into the Latest Satellite. As the ghost record has its own `src_pk` value (0000...), 
    it will never replace the latest record of a real key.

!!! warning "Ties on `src_latest`"
    Multiple records for the same key with the **_same_** `src_latest` value are not currently handled, and an 
    arbitrary one of the tied records will be returned. This should not occur when the primary key and the column 
    provided as `src_latest` are correct in the source Satellite. 
    [**_Please_** let us know](https://github.com/Datavault-UK/automate-dv/issues) if this affects your use case!

!!! warning "Multi-Active Satellites are not supported"
    A Latest Satellite returns one record per `src_pk`. A [Multi-Active Satellite](#ma_sat) holds several current
    records per key (one per `src_cdk` value), so a Latest Satellite built on one would return an arbitrary one of
    those records and drop the rest. Use a Latest Satellite with a standard [Satellite](#sat) only.

!!! note "Records deleted in the source system"
    Satellites are insert-only, so a key deleted in the source system keeps its last record in the Satellite. A
    Latest Satellite will still return that record as the latest. Detecting deleted keys needs status tracking,
    which is on our [roadmap](../roadmap.md).

#### Example Metadata

[See examples](../metadata.md#latest-satellites)

#### Example Output

=== "Snowflake"

    === "Standard"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/lat_sats/lat_sat.sql"
        ```

    === "Composite Primary Key"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/raw_vault/lat_sats/lat_sat_comp_pk.sql"
        ```

___

## Staging Macros

###### (macros/staging)

These macros are intended for use in the staging layer.

In AutomateDV, we call this staging layer "primed staging" as we are preparing or 'priming' the data ready for use in the
raw vault. It is important to understand that according to Data Vault 2.0 standards, the primed stages is
essentially where all of our **_hard_** business rules are defined. We are not excessively transforming the data beyond
what is reasonable prior to the raw stage, but simply creating some columns to drive audit and performance downstream.

___

### stage

([view source](https://github.com/Datavault-UK/automate-dv/blob/release/0.9.6/macros/staging/stage.sql))

Generates SQL to build a staging area using the provided parameters.

#### Usage

``` jinja 
{{ automate_dv.stage(include_source_columns=true,
                     source_model=source_model,
                     derived_columns=derived_columns,
                     null_columns=null_columns,
                     hashed_columns=hashed_columns,
                     ranked_columns=ranked_columns) }}
```

#### Parameters

| Parameter              | Description                                                                 | Type    | Default | Required?                                         |
|------------------------|-----------------------------------------------------------------------------|---------|---------|---------------------------------------------------|
| include_source_columns | If true, select all columns in the `source_model`                           | Boolean | true    | :fontawesome-solid-circle-minus:{ .not-required } |
| source_model           | Staging model name                                                          | Mapping | N/A     | :fontawesome-solid-circle-check:{ .required }     |
| derived_columns        | Mappings of column names and their value                                    | Mapping | none    | :fontawesome-solid-circle-minus:{ .not-required } |
| null_columns           | Mappings of columns for which null business keys should be replaced         | Mapping | none    | :fontawesome-solid-circle-minus:{ .not-required } |
| hashed_columns         | Mappings of hashes to their component columns                               | Mapping | none    | :fontawesome-solid-circle-minus:{ .not-required } |
| ranked_columns         | Mappings of ranked columns names to their order by and partition by columns | Mapping | none    | :fontawesome-solid-circle-minus:{ .not-required } |

??? video "Video Tutorial"
    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/7yyrARKipeA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

!!! tip
    [Read the tutorial](../tutorial/tut_staging.md) for more details

#### Example Metadata

[See examples](../metadata.md#staging)

#### Example Output

=== "Snowflake"

    === "All configurations"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/staging/primed_stages/stg_customer_all.sql"
        ```

    === "Only source columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/staging/primed_stages/stg_customer_only_source.sql"
        ```

    === "Only null columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/staging/primed_stages/stg_customer_only_null.sql"
        ```

    === "Only hashed columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/staging/primed_stages/stg_customer_only_hashed.sql"
        ```

    === "Only ranked columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/snowflake/staging/primed_stages/stg_customer_only_ranked.sql"
        ```

=== "Google BigQuery"

    === "All configurations"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/staging/primed_stages/stg_customer_all.sql"
        ```

    === "Only source columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/staging/primed_stages/stg_customer_only_source.sql"
        ```

    === "Only null columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/staging/primed_stages/stg_customer_only_null.sql"
        ```

    === "Only hashed columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/staging/primed_stages/stg_customer_only_hashed.sql"
        ```

    === "Only ranked columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/bigquery/staging/primed_stages/stg_customer_only_ranked.sql"

=== "MS SQL Server"

    === "All configurations"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/staging/primed_stages/stg_customer_all.sql"
        ```

    === "Only source columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/staging/primed_stages/stg_customer_only_source.sql"
        ```

    === "Only null columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/staging/primed_stages/stg_customer_only_null.sql"
        ```

    === "Only hashed columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/staging/primed_stages/stg_customer_only_hashed.sql"
        ```

    === "Only ranked columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/sqlserver/staging/primed_stages/stg_customer_only_ranked.sql"
        ```

=== "Postgres"

    === "All configurations"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/staging/primed_stages/stg_customer_all.sql"
        ```

    === "Only source columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/staging/primed_stages/stg_customer_only_source.sql"
        ```

    === "Only null columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/staging/primed_stages/stg_customer_only_null.sql"
        ```

    === "Only hashed columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/staging/primed_stages/stg_customer_only_hashed.sql"
        ```

    === "Only ranked columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/postgres/staging/primed_stages/stg_customer_only_ranked.sql"
        ```

=== "Databricks"

    === "All configurations"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/staging/primed_stages/stg_customer_all.sql"
        ```

    === "Only source columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/staging/primed_stages/stg_customer_only_source.sql"
        ```

    === "Only null columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/staging/primed_stages/stg_customer_only_null.sql"
        ```

    === "Only hashed columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/staging/primed_stages/stg_customer_only_hashed.sql"
        ```

    === "Only ranked columns"

        ```sql
        --8<-- "docs/assets/snippets/compiled/databricks/staging/primed_stages/stg_customer_only_ranked.sql"
        ```

### Stage Macro Configurations

[Stage Macro In-Depth](stage_macro_configurations.md){: .md-button .md-button--primary .btn }

## Supporting Macros

###### (macros/supporting)

Supporting macros are helper functions for use in models. It should not be necessary to call these macros directly,
however they are used extensively in the [table templates](#table-templates) and may be used for your own purposes if
you wish.

___

### hash (macro)

([view source](https://github.com/Datavault-UK/automate-dv/blob/release/0.9.6/macros/supporting/hash.sql))

!!! warning
    This macro ***should not be*** used for cryptographic purposes.
    The intended use is for creating checksum-like values only, so that we may compare records consistently.    
    [Read More](https://www.md5online.org/blog/why-md5-is-not-safe/)

!!! seealso "See Also"
    - [hash_columns](stage_macro_configurations.md#hashed-columns)
    - Read [Hashing best practices and why we hash](../best_practices/hashing.md)
    for more detailed information on the purposes of this macro and what it does.
    - You may choose between `MD5` and `SHA-256` hashing.
    [Learn how](../best_practices/hashing.md#choosing-a-hashing-algorithm)
    
A macro for generating hashing SQL for columns.

#### Usage

=== "Input"

    ```yaml
    {{ automate_dv.hash('CUSTOMERKEY', 'CUSTOMER_HK') }},
    {{ automate_dv.hash(['CUSTOMERKEY', 'PHONE', 'DOB', 'NAME'], 'HASHDIFF', true) }}
    ```

=== "Output (Snowflake)"

    === "MD5"

        ```sql
        CAST(MD5_BINARY(CONCAT_WS('||',
        IFNULL(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR))), ''), '^^'),
        IFNULL(NULLIF(UPPER(TRIM(CAST(DOB AS VARCHAR))), ''), '^^'),
        IFNULL(NULLIF(UPPER(TRIM(CAST(PHONE AS VARCHAR))), ''), '^^')
        )) AS BINARY(16)) AS HASHDIFF
        ```

    === "SHA (256)"

        ```sql
        CAST(SHA2_BINARY(CONCAT_WS('||',
        IFNULL(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR))), ''), '^^'),
        IFNULL(NULLIF(UPPER(TRIM(CAST(DOB AS VARCHAR))), ''), '^^'), 
        IFNULL(NULLIF(UPPER(TRIM(CAST(PHONE AS VARCHAR))), ''), '^^')
        )) AS BINARY(32)) AS HASHDIFF
        ```

=== "Output (MS SQL Server)"

    === "MD5"

        ```sql
        CAST(HASHBYTES('MD5', (CONCAT_WS('||',
        ISNULL(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR(max)))), ''), '^^'),
        ISNULL(NULLIF(UPPER(TRIM(CAST(DOB AS VARCHAR(max)))), ''), '^^'),
        ISNULL(NULLIF(UPPER(TRIM(CAST(PHONE AS VARCHAR(max)))), ''), '^^')
        )) AS BINARY(16)) AS HASHDIFF
        ```

    === "SHA (256)"

        ```sql
        CAST(HASHBYTES('SHA2_256', (CONCAT_WS('||',
        ISNULL(NULLIF(UPPER(TRIM(CAST(CUSTOMER_ID AS VARCHAR(max)))), ''), '^^'),
        ISNULL(NULLIF(UPPER(TRIM(CAST(DOB AS VARCHAR(max)))), ''), '^^'), 
        ISNULL(NULLIF(UPPER(TRIM(CAST(PHONE AS VARCHAR(max)))), ''), '^^')
        )) AS BINARY(32)) AS HASHDIFF
        ```

!!! tip 
    The [hash_columns](stage_macro_configurations.md#hashed-columns) macro can be used to simplify the hashing process and generate multiple hashes
    with one macro.

#### Parameters

| Parameter   | Description                                     | Type                | Required?                                         |
|-------------|-------------------------------------------------|---------------------|---------------------------------------------------|
| columns     | Columns to hash on                              | List[String]/String | :fontawesome-solid-circle-check:{ .required }     |
| alias       | The name to give the hashed column              | String              | :fontawesome-solid-circle-check:{ .required }     |
| is_hashdiff | Will alpha sort columns if true, default false. | Boolean             | :fontawesome-solid-circle-minus:{ .not-required } |      

___

### prefix

([view source](https://github.com/Datavault-UK/automate-dv/blob/release/0.9.6/macros/supporting/prefix.sql))

A macro for quickly prefixing a list of columns with a string.

#### Parameters

| Parameter  | Description                | Type         | Required?                                     |
|------------|----------------------------|--------------|-----------------------------------------------|
| columns    | A list of column names     | List[String] | :fontawesome-solid-circle-check:{ .required } |
| prefix_str | The prefix for the columns | String       | :fontawesome-solid-circle-check:{ .required } |

#### Usage

=== "Input"

    ```sql 
    {{ automate_dv.prefix(['CUSTOMERKEY', 'DOB', 'NAME', 'PHONE'], 'a') }} {{ automate_dv.prefix(['CUSTOMERKEY'], 'a') }}
    ```

=== "Output"

    ```sql 
    a.CUSTOMERKEY, a.DOB, a.NAME, a.PHONE a.CUSTOMERKEY
    ```

!!! note 
    Single columns must be provided as a 1-item list.

___

## Internal

###### (macros/internal)

Internal macros are used by other macros provided by AutomateDV. They process provided metadata and should not need to be
called directly.

--8<-- "includes/abbreviations.md"