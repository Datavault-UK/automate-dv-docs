Effectivity Satellites are built on Links and record the time period when the corresponding Link records
start and end effectivity. The next section will explore the need for Effectivity Satellites and explain why we
have them and how they work.

### The Driving Key problem and why we have Effectivity Satellites

Say we have a Table A. Table A contains a column which is a foreign key link to a Table B. In the Data Vault we model
this as a Link, as follows:

<figure markdown>

  ![A basic hub/link model](../assets/images/basic_hub_link.png)

</figure>

A Link does not have any temporal data; it declares that there is a relationship between A and B, but nothing about when or for how long.

To solve this, we create an Effectivity Satellite from `LINK_A_B` called `EFF_SAT_A_B`. This contains information about 
the status of `LINK_A_B`. Now we have two columns, `START_DATE` and `END_DATE`. When the Effectivity Satellite
record is created, we set the `START_DATE` and leave the `END_DATE` empty, or in our case set it to the maximal date of
`9999-12-31` to signify that the relationship will not expire - it is active, or 'open'.

Now imagine, the foreign key link in Table A changes for some reason, pointing to another record in Table B. 
The foreign key column in the row changes to point to the new record and it no longer points to the old record. This
gives us two important pieces of information: the new key and the fact that the old key is no longer valid.

In our tutorial data, this could happen if an order was placed against the wrong customer account, and is later 
corrected to point to the right customer.

The load will create a new `EFF_SAT_A_B` record. The old record now needs to be end-dated so that we do not have 2 open
Link records. Ideally, we should end-date the original Link relationship inside the same transaction to avoid 2 SQL queries
and possible de-syncing. 

In a Link, some of the FK columns will remain constant over time and the others may change. The ones that do not change
are called the **driving key** and the ones that do change are called the **driven key** (or secondary key).
In a Link between two Hubs, like ours, that's one of each.

#### Choosing the driving key

An Effectivity Satellite allows each driving key to have only **one** open relationship at a time. 
So, to choose the driving key, ask: _"which side of the relationship can only be linked to one record on the other side at a time?"_

In our `link_customer_order` Link, a customer places many orders, but each order belongs to exactly one customer. 
This makes `ORDER_HK` our driving key, and `CUSTOMER_HK` our secondary key:

- A customer placing a new order is a **new** relationship. Their earlier orders are still theirs, so nothing should be end-dated.
- An order moving to a different customer **replaces** a relationship. The old customer is no longer linked to 
  that order, so the old relationship should be end-dated.

!!! warning
    If we chose `CUSTOMER_HK` as the driving key instead, each customer could only have one open order: 
    every new order would end-date the customer's previous one. 
    In a 1-M relationship, the driving key is the key on the 'many' side (here, the order).

### Structure

An Effectivity Satellite contains:

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key.
For an Effectivity Satellite, this should be the same as the corresponding link's PK.

#### Driving Foreign Key (src_dfk)

The driving foreign key stores the primary key of one of the associated Hubs to the parent Link, which will remain constant over time.

For example, in a relationship between a customer and an order, the order will always have occurred, but the customer
attached to the order may change over time if the order is amended. In this case the DFK would be the `ORDER_HK` 
(Derived from the `ORDER_ID`).

More on the concept of driving keys is described above.

#### Secondary Foreign Key (src_sfk)

The secondary foreign key stores the primary key of one of the associated Hubs to the parent Link, which is likely to change over time.

As per the example in the DFK section above, this would be the `CUSTOMER_HK`, derived from the `CUSTOMER_ID`. 

#### Start Date (src_start_date)

The start date (along with the end date) form the Effectivity Satellite payload, and is metadata related to the corresponding 
Link table. The start date is the start date of the relationship in the Link, which is being tracked by the 
Effectivity Satellite. 

It is important to note that whilst this is usually the same or initialised to the same source data
as the `EFFECTIVE_FROM`, there can be divergence over time. The start date tracks the start date of the link, whilst
`EFFECTIVE_FROM` tracks the date that the Effectivity Satellite recorded a change in the relationship in the Link. 

#### End Date (src_end_date)

The end date also forms part of the effectivity satellite payload, and is metadata related to the corresponding 
Link table, in the same way the start date is.

In cases of 1-1 and 1-M relationships, this can usually be inferred. Unfortunately, 
with M-M relationships, it becomes impossible to infer the end date between a pair of specific 
business entities, so we must explicitly define it and track the end date separately. 

#### Effective From (src_eff)
An effectivity date. Usually called `EFFECTIVE_FROM`, this column is the business effective date of a 
satellite record. It records that a record is valid from a specific point in time.
If the link relationship changes, then the record with the old relation should no longer be valid, and it will no 
longer have the most recent `EFFECTIVE_FROM` value. 

#### Load Date/Timestamp (src_ldts)
A load date or load date timestamp. This identifies when the record was first loaded into the database.

#### Record Source (src_source)
The source for the record. This can be a code which is assigned to a source name in an external lookup table, 
or a string directly naming the source system.

#### Extra Columns (src_extra_columns) - optional
Any additional columns from the stage which you would like to carry into the Effectivity Satellite. 
This parameter is optional and isn't needed for this tutorial. [Read more](../macros/index.md#eff_sat)

### Load date vs. Effective From Date
`LOAD_DATETIME` is the time the record is loaded into the database. `EFFECTIVE_FROM` is different, 
holding the business effectivity date of the record (i.e. When it actually happened in the real world) and will usually 
hold a different value, especially if there is a batch processing delay between when a business event happens and the 
record arriving in the database for load. Having both dates allows us to ask the questions 'what did we know when' 
and 'what happened when' using the `LOAD_DATETIME` and `EFFECTIVE_FROM` date accordingly. 

The `EFFECTIVE_FROM` field is **not** part of the Data Vault 2.0 standard, and as such it is an optional field, however,
in our experience we have found it useful for processing and applying business rules in downstream Business Vault, for 
use in presentation layers.

### Creating effectivity satellite models

Create a new dbt model as before. We'll call this one `eff_sat_customer_order`, as it tracks the 
`link_customer_order` Link we created in the [Links tutorial](tut_links.md).

=== "eff_sat_customer_order.sql"

    ```jinja
    {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                           src_start_date=src_start_date, src_end_date=src_end_date,
                           src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model) }}
    ```

To create an Effectivity Satellite model, we simply copy and paste the above template into a model named after the Effectivity
Satellite we are creating. AutomateDV will generate an Effectivity Satellite using parameters provided in the next steps.

#### Materialisation

The recommended materialisation for **Effectivity Satellites** is `incremental`, as we load and add new records to the existing data set. 

### Adding the metadata 

Let's look at the metadata we need to provide to the [eff_sat](../macros/index.md#eff_sat) macro. 

We provide the column names which we would like to select from the staging area (`source_model`).

Using our [knowledge](#structure) of what columns we need in our `eff_sat_customer_order` Effectivity Satellite, we can identify columns in our
staging layer which map to them:

| Parameter      | Value             |
|----------------|-------------------|
| source_model   | stg_orders      |
| src_pk         | CUSTOMER_ORDER_HK |
| src_dfk        | ORDER_HK          |
| src_sfk        | CUSTOMER_HK       |
| src_start_date | START_DATE        |
| src_end_date   | END_DATE          |
| src_eff        | EFFECTIVE_FROM    |
| src_ldts       | LOAD_DATETIME     |
| src_source     | RECORD_SOURCE     |

`START_DATE` and `END_DATE` are the derived columns we added in the [staging tutorial](tut_staging.md#derived-columns).

When we provide the metadata above, our model should look like the following:

=== "eff_sat_customer_order.sql"

    ```jinja
    {{ config(materialized='incremental')  }}
    
    {%- set source_model = "stg_orders"   -%}
    {%- set src_pk = "CUSTOMER_ORDER_HK"    -%}
    {%- set src_dfk = "ORDER_HK"            -%}
    {%- set src_sfk = "CUSTOMER_HK"         -%}
    {%- set src_start_date = "START_DATE"   -%}
    {%- set src_end_date = "END_DATE"       -%}
    
    {%- set src_eff = "EFFECTIVE_FROM"      -%}
    {%- set src_ldts = "LOAD_DATETIME"      -%}
    {%- set src_source = "RECORD_SOURCE"    -%}
    
    {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                           src_start_date=src_start_date, 
                           src_end_date=src_end_date,
                           src_eff=src_eff, src_ldts=src_ldts, 
                           src_source=src_source,
                           source_model=source_model) }}
    ```

!!! Note
    See our [metadata reference](../metadata.md#effectivity-satellites) for more detail on how to provide metadata to Effectivity Satellites.

### Running dbt

With our metadata provided and our model complete, we can run dbt to create `eff_sat_customer_order` 
Effectivity Satellite, as follows:

`dbt run -s +eff_sat_customer_order`

The resulting Effectivity Satellite table will look like this:

| CUSTOMER_ORDER_HK | ORDER_HK  | CUSTOMER_HK | START_DATE              | END_DATE                | EFFECTIVE_FROM          | LOAD_DATETIME           | RECORD_SOURCE |
|-------------------|-----------|-------------|-------------------------|-------------------------|-------------------------|-------------------------|---------------|
| 72A160...         | A43F2E... | B8C37E...   | 1993-01-01 00:00:00.000 | 9999-12-31 00:00:00.000 | 1993-01-01 00:00:00.000 | 1993-01-01 00:00:00.000 | 1             |
| .                 | .         | .           | .                       | .                       | .                       | .                       | 1             |
| .                 | .         | .           | .                       | .                       | .                       | .                       | 1             |
| 1CE6A9...         | 5C1D9B... | FED333...   | 1993-01-01 00:00:00.000 | 9999-12-31 00:00:00.000 | 1993-01-01 00:00:00.000 | 1993-01-01 00:00:00.000 | 1             |

### Auto end-dating

So far, every record in our Effectivity Satellite is 'open'. If an order is moved to a different customer, the new 
relationship is loaded, but nothing closes the old one: we would need end dates in our source data to do that.

AutomateDV can do this for you. With auto end-dating enabled, when a driving key (here, the order) appears with a 
new secondary key (the customer), the Effectivity Satellite also adds a record which closes the old relationship, 
using the new record's `EFFECTIVE_FROM` as its `END_DATE`.

For example, say order `1002` was placed against Alice's account on 1993-01-05, and on 1993-01-08 it was corrected 
to Dom's account. After both loads, with auto end-dating enabled, our Effectivity Satellite would contain:

| CUSTOMER_ORDER_HK | ORDER_HK  | CUSTOMER_HK       | START_DATE | END_DATE   | EFFECTIVE_FROM | LOAD_DATETIME |
|-------------------|-----------|-------------------|------------|------------|----------------|---------------|
| 4A7B20...         | 9D3E11... | B8C37E... (Alice) | 1993-01-05 | 9999-12-31 | 1993-01-05     | 1993-01-05    |
| E61C93...         | 9D3E11... | FED333... (Dom)   | 1993-01-08 | 9999-12-31 | 1993-01-08     | 1993-01-08    |
| 4A7B20...         | 9D3E11... | B8C37E... (Alice) | 1993-01-05 | 1993-01-08 | 1993-01-08     | 1993-01-08    |

The second load opened the new relationship with Dom, and added the third record to close the old relationship with Alice. 
Alice's other orders are not affected, as order `1002` is the driving key.

!!! note
    With auto end-dating enabled, AutomateDV sets the `START_DATE` of new relationships from `EFFECTIVE_FROM`, 
    rather than from the `src_start_date` column in the stage.

Auto end-dating is **disabled** by default. To enable it, add the `is_auto_end_dating` config to your model:

=== "config level (compatible with dbt Core)"

    ```jinja
    {{ config(materialized='incremental', is_auto_end_dating=true) }}
    ```

=== "meta level (compatible with dbt Core and Fusion)"

    ```jinja
    {{ config(materialized='incremental', meta={'is_auto_end_dating': true}) }}
    ```

!!! warning
    Auto end-dating is safe for 1-1 and 1-M relationships like ours, where each order belongs to one customer at a time. 
    For M-M relationships, end dates cannot be inferred, so leave it disabled and provide end dates from your source data instead.

!!! tip "Planning to build Bridge tables?"
    [Bridge tables](tut_bridges.md) need to know when relationships ended. If your source data doesn't provide end dates, 
    we strongly recommend enabling auto end-dating on the Effectivity Satellites your Bridges use.

[Read more](../macros/index.md#auto-end-dating) about auto end-dating.

--8<-- "includes/abbreviations.md"
