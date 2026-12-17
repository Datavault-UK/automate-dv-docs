# Non-Historized Links

Non-Historized Links (also known as Transactional Links or no-history Links) record the transaction or 'event' components of 
their referenced Hub tables. They allow us to model the more granular relationships between entities. Some prime examples
are purchases, flights or emails; there is a record in the table for every event or transaction between the entities 
instead of just one record per relation.

!!! note "Coming from `t_link`?"
    In AutomateDV v0.11.5, the `t_link` macro was renamed to `nh_link`. The parameters are the same, so you only 
    need to change the macro name. `t_link` still works, but it is deprecated and logs a warning when used.

### Structure

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key. 
For Non-Historized Links, we take the natural keys (prior to hashing) represented by the foreign key columns below 
and create a hash on a concatenation of them. 

#### Foreign Keys (src_fk)
Foreign keys referencing the primary key for each Hub referenced in the Non-Historized Link (2 or more depending on the number of hubs 
referenced) 

#### Payload (src_payload) - optional
A Non-Historized Link payload consists of concrete data for the transaction record. This could be
a transaction number, an amount paid, transaction type or more. The payload will contain all the
concrete data for a transaction. This field is optional because you may want to model your transactions as a Non-Historized Link, and multiple Satellites (off of the Non-Historized Link).
This modelling approach can be useful if there are many fields, and these fields comprise multiple rates of change or types of data.

#### Effective From (src_eff)
An effectivity date. Usually called `EFFECTIVE_FROM`, this column is the business effective date of a 
transaction record. It records that a record is valid from a specific point in time. For a Non-Historized Link, this
is usually the date on which the transaction occurred. 

#### Load Date/Timestamp (src_ldts)
A load date or load date timestamp. This identifies when the record first gets loaded into the database.

#### Record Source (src_source)
The source for the record. This can be a code which is assigned to a source name in an external lookup table, 
or a string directly naming the source system.

#### Extra Columns (src_extra_columns) - optional
Any additional columns from the stage which you would like to carry into the Non-Historized Link, outside the payload. 
This parameter is optional and isn't needed for this tutorial. [Read more](../macros/index.md#nh_link)

### Load date vs. Effective From Date
`LOAD_DATETIME` is the time the record is loaded into the database. `EFFECTIVE_FROM` is different, 
holding the business effectivity date of the record (i.e. When it actually happened in the real world) and will usually 
hold a different value, especially if there is a batch processing delay between when a business event happens and the 
record arriving in the database for load. Having both dates allows us to ask the questions 'what did we know when' 
and 'what happened when' using the `LOAD_DATETIME` and `EFFECTIVE_FROM` date accordingly. 

The `EFFECTIVE_FROM` field is **not** part of the Data Vault 2.0 standard, and as such it is an optional field, however,
in our experience we have found it useful for processing and applying business rules in downstream Business Vault, for 
use in presentation layers.

### The transactions stage

Our `raw_orders` feed has one row per order, so it doesn't contain transactions. For this tutorial, we use a second 
raw table, `raw_transactions`, where each row is a payment or refund against an order. 
We stage it in the same way as in the [staging tutorial](tut_staging.md), as `stg_transactions`:

=== "stg_transactions.sql"

    ```jinja
    {{ config(materialized='view') }}

    {%- set yaml_metadata -%}
    source_model: 
      raw_staging: "raw_transactions"
    derived_columns:
      RECORD_SOURCE: "!2"
      LOAD_DATETIME: "CRM_DATA_INGESTION_TIME"
      EFFECTIVE_FROM: "TRANSACTION_DATE"
    hashed_columns:
      TRANSACTION_HK:
        - "CUSTOMER_ID"
        - "ORDER_ID"
        - "TRANSACTION_NUMBER"
      CUSTOMER_HK: "CUSTOMER_ID"
      ORDER_HK: "ORDER_ID"
    {%- endset -%}

    {% set metadata_dict = fromyaml(yaml_metadata) %}

    {{ automate_dv.stage(include_source_columns=true,
                         source_model=metadata_dict['source_model'],
                         derived_columns=metadata_dict['derived_columns'],
                         null_columns=none,
                         hashed_columns=metadata_dict['hashed_columns'],
                         ranked_columns=none) }}
    ```

Remember to add `raw_transactions` to the `raw_staging` source in your `sources.yml`. 
Its record source code is `2`, to tell it apart from `raw_orders`.

`CUSTOMER_HK` and `ORDER_HK` are hashed from the same business keys as in `stg_orders`, so they hold the same 
values and join to the same Hubs.

### Creating Non-Historized Link models

Create a new dbt model as before. We'll call this one `nh_link_transaction`. 

=== "nh_link_transaction.sql"

    ```jinja
    {{ automate_dv.nh_link(src_pk=src_pk, src_fk=src_fk, src_payload=src_payload,
                           src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model)                                 }}
    ```

To create a Non-Historized Link model, we simply copy and paste the above template into a model named after the Non-Historized Link we
are creating. AutomateDV will generate a Non-Historized Link using parameters provided in the next steps.

#### Materialisation

The recommended materialisation for **Non-Historized Links** is `incremental`, as we load and add new records to the existing data set.

### Adding the metadata

Let's look at the metadata we need to provide to the [nh_link macro](../macros/index.md#nh_link).

We provide the column names which we would like to select from the staging area (`source_model`).

Using our [knowledge](#structure) of what columns we need in our `nh_link_transaction` table, we can identify columns in our
staging layer which map to them:

| Parameter    | Value                                              |
|--------------|----------------------------------------------------|
| source_model | stg_transactions                                 |
| src_pk       | TRANSACTION_HK                                     |
| src_fk       | CUSTOMER_HK, ORDER_HK                              |
| src_payload  | TRANSACTION_NUMBER, TRANSACTION_DATE, TYPE, AMOUNT |
| src_eff      | EFFECTIVE_FROM                                     |
| src_ldts     | LOAD_DATETIME                                      |
| src_source   | RECORD_SOURCE                                      |

When we provide the metadata above, our model should look like the following:

=== "nh_link_transaction.sql"

    ```jinja
    {{ config(materialized='incremental') }}
    
    {%- set yaml_metadata -%}
    source_model: 'stg_transactions'
    src_pk: 'TRANSACTION_HK'
    src_fk: 
        - 'CUSTOMER_HK'
        - 'ORDER_HK'
    src_payload:
        - 'TRANSACTION_NUMBER'
        - 'TRANSACTION_DATE'
        - 'TYPE'
        - 'AMOUNT'
    src_eff: 'EFFECTIVE_FROM'
    src_ldts: 'LOAD_DATETIME'
    src_source: 'RECORD_SOURCE'
    {%- endset -%}
    
    {% set metadata_dict = fromyaml(yaml_metadata) %}
    
    {{ automate_dv.nh_link(src_pk=metadata_dict["src_pk"],
                           src_fk=metadata_dict["src_fk"],
                           src_payload=metadata_dict["src_payload"],
                           src_eff=metadata_dict["src_eff"],
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
    ```

!!! Note
    See our [metadata reference](../metadata.md#transactional-links) for more detail on how to provide metadata to 
    Non-Historized Links.

### Running dbt

With our model complete and our YAML written, we can run dbt to create our `nh_link_transaction` Non-Historized Link.

`dbt run -s +nh_link_transaction`

The resulting Non-Historized Link table will look like this:

| TRANSACTION_HK | CUSTOMER_HK | ORDER_HK  | TRANSACTION_NUMBER | TRANSACTION_DATE | TYPE | AMOUNT | EFFECTIVE_FROM | LOAD_DATETIME           | RECORD_SOURCE |
|----------------|-------------|-----------|--------------------|------------------|------|--------|----------------|-------------------------|---------------|
| BDEE76...      | B8C37E...   | A43F2E... | 123456789101       | 1993-01-01       | CR   | 100.00 | 1993-01-01     | 1993-01-02 00:00:00.000 | 2             |
| .              | .           | .         | .                  | .                | .    | .      | .              | .                       | 2             |
| .              | .           | .         | .                  | .                | .    | .      | .              | .                       | 2             |
| E0E7A8...      | FED333...   | 5C1D9B... | 123456789104       | 1993-01-01       | CR   | 678.23 | 1993-01-01     | 1993-01-02 00:00:00.000 | 2             |

--8<-- "includes/abbreviations.md"