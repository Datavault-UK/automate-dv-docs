![alt text](../assets/images/staging.png "Staging from a raw table to the raw vault")

### Watch the video
    
Prefer a video? This video has a great overview of the content on this page.
    
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/7yyrARKipeA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Assumptions

1. The AutomateDV package assumes you've already loaded a table with raw data 
from a source system or feed; this is referred to as the 'raw staging layer' or 'landing zone'.

2. In this tutorial, our raw data is a table of customer orders called `raw_orders`. 
Each row holds an `ORDER_ID`, the `CUSTOMER_ID` of the customer who placed the order, some details about that customer 
(`CUSTOMER_NAME`, `CUSTOMER_DOB`, `CUSTOMER_PHONE`), the `ORDER_DATE`, and a `CRM_DATA_INGESTION_TIME` column 
recording when the row arrived in the landing zone.

### Getting started

The raw staging table needs to be prepared with additional columns so that we may load our raw vault.
Specifically, we need to add hash keys, hashdiffs, and any implied fixed-value columns (see the above diagram).

We also need to ensure column names align with target Hub or Link table column names.

### Creating staging models

To create a stage model, we simply copy and paste the below template into a model named after the staging table/view we
are creating. AutomateDV will generate a stage using parameters provided in the next steps.

We'll call this one `stg_orders`, as it stages our `raw_orders` table. 

=== "stg_orders.sql"

    ```sql
    {{ automate_dv.stage(include_source_columns=true,
                         source_model=source_model,
                         derived_columns=derived_columns,
                         null_columns=null_columns,
                         hashed_columns=hashed_columns,
                         ranked_columns=ranked_columns) }}
    ```

#### Materialisation

The recommended materialisation for a **stage** is `view`, as the stage layer contains minimal transformations on the 
raw staging layer which need to remain in sync. You may materialise some or all stages as tables if necessary, though this
can increase costs significantly for large amounts of data. 

### Adding the metadata

Let's look at the metadata we need to provide to the [stage](../macros/index.md#stage) macro.

##### Source model

The "source model" for a stage does not necessarily need to be a model. This means you do not need to manage
the raw stage via dbt models if you don't need to, and can simply reference tables in your database via a 
[dbt source](https://docs.getdbt.com/docs/build/sources).

The model provided in the 'Final model' section below, shows the use of the 'source style' 
[source_model syntax](../macros/index.md#source_model-syntax).

To use this style, `raw_orders` must be declared as a dbt source. 
Add a `.yml` file (such as `sources.yml`) to your `models` folder:

=== "sources.yml"

    ```yaml
    version: 2

    sources:
      - name: raw_staging
        schema: raw  # the schema containing your raw tables
        tables:
          - name: raw_orders
    ```

!!! tip
    If your raw data is already loaded by a dbt model, you can provide the model name instead, 
    e.g. `source_model: "raw_orders"`.

##### Derived columns

| Column Name    | Value                        |
|----------------|------------------------------|
| RECORD_SOURCE  | !1                           |
| LOAD_DATETIME  | CRM_DATA_INGESTION_TIME      |
| EFFECTIVE_FROM | ORDER_DATE                   |
| START_DATE     | ORDER_DATE                   |
| END_DATE       | CAST('9999-12-31' AS DATE)   |

!!! Note "What is the '!'?"
    This is some syntactic sugar provided by AutomateDV to create constant values. [Read More](../macros/stage_macro_configurations.md#defining-constants)

    Here, `1` is the code we have given to the `raw_orders` source. You could also use a name, e.g. `!RAW_ORDERS`.

!!! tip "Why CAST?"
    `CAST('9999-12-31' AS DATE)` is standard SQL and works on all platforms AutomateDV supports. 
    Platform-specific functions like `TO_DATE()` are fine too, as long as your platform supports them.

##### Hashed columns

| Column Name       | Value                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------|
| CUSTOMER_HK       | CUSTOMER_ID                                                                             |
| ORDER_HK          | ORDER_ID                                                                                |
| CUSTOMER_ORDER_HK | CUSTOMER_ID, ORDER_ID                                                                   |
| CUSTOMER_HASHDIFF | is_hashdiff: true<br/>columns: CUSTOMER_NAME, CUSTOMER_ID, CUSTOMER_PHONE, CUSTOMER_DOB |

These are all the hash keys we need for the rest of the tutorials: `CUSTOMER_HK` and `ORDER_HK` for our Hubs, 
`CUSTOMER_ORDER_HK` for the Link between them, and `CUSTOMER_HASHDIFF` to detect changes in our customer Satellite.

##### Final Model

When we provide the metadata above, our model should look like the following:

```jinja
{{ config(materialized='view') }}

{%- set yaml_metadata -%}
source_model: 
  raw_staging: "raw_orders"
derived_columns:
  RECORD_SOURCE: "!1"
  LOAD_DATETIME: "CRM_DATA_INGESTION_TIME"
  EFFECTIVE_FROM: "ORDER_DATE"
  START_DATE: "ORDER_DATE"
  END_DATE: "CAST('9999-12-31' AS DATE)"
hashed_columns:
  CUSTOMER_HK: "CUSTOMER_ID"
  ORDER_HK: "ORDER_ID"
  CUSTOMER_ORDER_HK:
    - "CUSTOMER_ID"
    - "ORDER_ID"
  CUSTOMER_HASHDIFF:
    is_hashdiff: true
    columns:
      - "CUSTOMER_NAME"
      - "CUSTOMER_ID"
      - "CUSTOMER_PHONE"
      - "CUSTOMER_DOB"
{%- endset -%}

{% set metadata_dict = fromyaml(yaml_metadata) %}

{{ automate_dv.stage(include_source_columns=true,
                     source_model=metadata_dict['source_model'],
                     derived_columns=metadata_dict['derived_columns'],
                     null_columns=none,
                     hashed_columns=metadata_dict['hashed_columns'],
                     ranked_columns=none) }}
```

!!! Note
    See our [metadata reference](../metadata.md#staging) for more detail on how to provide metadata to stages.


#### Summary 

In summary this model will:

- Be materialized as a view
- Select all columns from the external data source `raw_orders`
- Generate hashed columns to create hash keys and a hashdiff
- Generate a `RECORD_SOURCE` column with the constant value `1`
- Generate a `LOAD_DATETIME` column from the `CRM_DATA_INGESTION_TIME` column present in the raw data.
- Generate an `EFFECTIVE_FROM` column derived from the `ORDER_DATE` column present in the raw data.
- Generate `START_DATE` and `END_DATE` columns for use in the [effectivity satellites](tut_eff_satellites.md) later on.

!!! Note "Using the staging macro"
    Take a look at the [stage section of the macro documentation](../macros/index.md#stage) for a more in-depth look at what you can do with the stage macro

### Running dbt

With our model complete and our YAML written, we can run dbt:

`dbt run -s stg_orders`

The resulting stage view will look like this:

| CUSTOMER_HK | ORDER_HK  | CUSTOMER_ORDER_HK | CUSTOMER_HASHDIFF | (source table columns) | LOAD_DATETIME           | RECORD_SOURCE | EFFECTIVE_FROM | START_DATE | END_DATE   |
|-------------|-----------|-------------------|-------------------|------------------------|-------------------------|---------------|----------------|------------|------------|
| B8C37E...   | A43F2E... | 72A160...         | 3C5984...         | .                      | 1993-01-01 00:00:00.000 | 1             | 1993-01-01     | 1993-01-01 | 9999-12-31 |
| .           | .         | .                 | .                 | .                      | .                       | 1             | .              | .          | .          |
| .           | .         | .                 | .                 | .                      | .                       | 1             | .              | .          | .          |
| FED333...   | 5C1D9B... | 1CE6A9...         | D8CB1F...         | .                      | 1993-01-01 00:00:00.000 | 1             | 1993-01-01     | 1993-01-01 | 9999-12-31 |

### Next steps

Now that we have implemented a new staging layer with all the required fields and hashes, we can start loading our vault.

--8<-- "includes/abbreviations.md"
