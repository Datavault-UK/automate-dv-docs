Links are another fundamental component in a Data Vault, forming the core of the raw vault along with Hubs and Satellites. 

Links model an association or link, between two business keys.
A good example would be a list of all Orders and the Customers associated with those orders, for the whole business.

!!! note
    Due to the similarities in the load logic between Links and Hubs, most of this page will be familiar if you have already followed the
    [hubs](tut_hubs.md) page.
    
### Structure

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key. 
For Links, we take the natural keys (prior to hashing) represented by the foreign key columns below 
and create a hash on a concatenation of them. 

#### Foreign Keys (src_fk)
Foreign keys referencing the primary key for each Hub referenced in the Link (2 or more depending on the number of Hubs 
referenced) 

#### Load Date/Timestamp (src_ldts)
A load date or load date timestamp. This identifies when the record was first loaded into the database.

#### Record Source (src_source)
The source for the record. This can be a code which is assigned to a source name in an external lookup table, 
or a string directly naming the source system.

(i.e. `1` from the [staging section](tut_staging.md#derived-columns), 
which is the code for the `raw_orders` source)

#### Extra Columns (src_extra_columns) - optional
Any additional columns from the stage which you would like to carry into the Link. This parameter is optional and 
isn't needed for this tutorial. [Read more](../macros/index.md#link)

### Creating Link models

Create a new dbt model as before. We'll call this one `link_customer_order`. 

=== "link_customer_order.sql"

    ```jinja
    {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                        src_source=src_source, source_model=source_model) }}
    ```

To create a Link model, we simply copy and paste the above template into a model named after the Link we
are creating. AutomateDV will generate a Link using metadata provided in the next steps.

#### Materialisation

The recommended materialisation for **Links** is `incremental`, as we load and add new records to the existing data set.

### Adding the metadata

Let's look at the metadata we need to provide to the [link macro](../macros/index.md#link).

We provide the column names which we would like to select from the staging area (`source_model`).

Using our [knowledge](#structure) of what columns we need in our `link_customer_order` table, we can identify columns in our
staging layer which map to them:

| Parameter    | Value                 |
|--------------|-----------------------|
| source_model | stg_orders          |
| src_pk       | CUSTOMER_ORDER_HK     |
| src_fk       | CUSTOMER_HK, ORDER_HK |
| src_ldts     | LOAD_DATETIME         |
| src_source   | RECORD_SOURCE         |

When we provide the metadata above, our model should look like the following:

=== "link_customer_order.sql"

    ```jinja
    {{ config(materialized='incremental')         }}
    
    {%- set source_model = "stg_orders"        -%}
    {%- set src_pk = "CUSTOMER_ORDER_HK"         -%}
    {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
    {%- set src_ldts = "LOAD_DATETIME"           -%}
    {%- set src_source = "RECORD_SOURCE"         -%}
    
    {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                        src_source=src_source, source_model=source_model) }}
    ```

!!! Note
    See our [metadata reference](../metadata.md#links) for more detail on how to provide metadata to Links.

### Running dbt

With our metadata provided and our model complete, we can run dbt to create our `link_customer_order` Link, as follows:

`dbt run -s +link_customer_order`

The resulting Link table will look like this:

| CUSTOMER_ORDER_HK | CUSTOMER_HK | ORDER_HK  | LOAD_DATETIME           | RECORD_SOURCE |
|-------------------|-------------|-----------|-------------------------|---------------|
| 72A160...         | B8C37E...   | A43F2E... | 1993-01-01 00:00:00.000 | 1             |
| .                 | .           | .         | .                       | 1             |
| .                 | .           | .         | .                       | 1             |
| 1CE6A9...         | FED333...   | 5C1D9B... | 1993-01-01 00:00:00.000 | 1             |

### Loading links from multiple sources

In some cases, we may need to load Links from multiple sources, instead of a single source as we have seen so far.
This may be because we have multiple source staging tables, each of which contains the same relationship between 
our business entities (here, which customer placed which order). 
A dbt model builds exactly one table, so rather than loading the Link once per source, 
we perform a union operation on the separate sources together and load them as one. 

The data can and should be combined because these records have truly identical keys (same business meaning).
The `link` macro will perform a union operation to combine the tables using that key, and create a link containing
a complete record set.

The metadata needed to create a multi-source Link is identical to a single-source Link, we just provide a 
list of sources (usually multiple [staging areas](tut_staging.md)) rather than a single source, and the [link](../macros/index.md#link) macro 
will handle the rest:

!!! warning "Important"

    If your primary key and foreign key columns have different names across the different
    tables, they will need to be aliased to the same name in the respective staging layers 
    via a `derived column` configuration, using the [stage](../macros/index.md#stage) macro in the staging layer.

#### Example

=== "Variable Metadata approach"

    ```jinja hl_lines="3-5"
    {{ config(materialized='incremental') }}
    
    {%- set source_model = ["stg_orders_web",   
                            "stg_orders_crm",   
                            "stg_orders_sap"]   -%}
    
    {%- set src_pk = "CUSTOMER_ORDER_HK"          -%}
    {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"]  -%}
    {%- set src_ldts = "LOAD_DATETIME"            -%}
    {%- set src_source = "RECORD_SOURCE"          -%}
    
    {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                        src_source=src_source, source_model=source_model) }}
    ```

=== "YAML Metadata approach"

    ```jinja
    {%- set yaml_metadata -%}
    source_model: 
      - stg_orders_web
      - stg_orders_crm
      - stg_orders_sap
    src_pk: CUSTOMER_ORDER_HK
    src_fk: 
      - CUSTOMER_HK
      - ORDER_HK
    src_ldts: LOAD_DATETIME
    src_source: RECORD_SOURCE
    {%- endset -%}
    
    {% set metadata_dict = fromyaml(yaml_metadata) %}
    
    {{ automate_dv.link(src_pk=metadata_dict["src_pk"],
                        src_fk=metadata_dict["src_fk"], 
                        src_ldts=metadata_dict["src_ldts"],
                        src_source=metadata_dict["src_source"], 
                        source_model=metadata_dict["source_model"]) }}
    ```

See the [Link metadata reference](../metadata.md#links) for more examples.

--8<-- "includes/abbreviations.md"