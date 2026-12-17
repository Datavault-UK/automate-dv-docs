!!! warning
    **Deprecated since v0.11.0**

    The **bridge()** macro is deprecated, and logs a warning when used. It is not currently fit-for-purpose and needs significant 
    usability and performance improvements, as well as a design overhaul. An improved implementation will be released in a 
    future version of AutomateDV, and this tutorial will be updated to match. [Read more](../macros/index.md#bridge)

Bridge tables are query assistant tables that are part of the Business Vault. Similar to PIT tables, their purpose is
to improve performance of queries on the Raw Data Vault by reducing the number of required joins for such queries to 
simple equi-joins. A Bridge table spans across a Hub and one or more associated Links. 

This means that it is essentially a specialised form of Link table, containing hash keys from the Hub and the Links its spans. 
It does not contain information from Satellites, however, it may contain computations and aggregations (according to grain) to increase 
query performance upstream when creating virtualised data marts. Bridge tables provide a timeline for valid sets of 
Hub and Link relationships for a given set of dates described in an [As of Date table](tut_as_of_date.md).

Below, is a diagram showing Effectivity Satellites, Hubs and Links which would be spanned by a Bridge table:

![alt text](../assets/images/bridge_diagram.png "A basic bridge table model for a Hub and two Links")

!!! note "Effectivity Satellites and end dates"
    A Bridge uses the end dates in each Link's Effectivity Satellite to work out which relationships were valid on each date. 
    If your source data doesn't provide end dates, we strongly recommend enabling 
    [auto end-dating](tut_eff_satellites.md#auto-end-dating) on these Effectivity Satellites.

    In this tutorial, `EFF_SAT_CUSTOMER_ORDER` is the `eff_sat_customer_order` model from the 
    [Effectivity Satellites tutorial](tut_eff_satellites.md). The `ORDER_PRODUCT` Link and Effectivity Satellite 
    are built in the same way, from a stage of order lines which our orders feed doesn't include.

### Structure

Our Bridge structures will contain:

#### Hub Table Name (source_model)
This is the name of the Hub that contains the primary key (`src_pk`) and to which the Links are connected to.

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key. This will be the primary 
key used by the Hub.

#### As of Date Table (as_of_dates_table) 
The As of Date table describes the history needed to construct the Bridge table as a list of dates. This is where you 
would supply the name of your As of Date table.

#### Bridge Table Parameters (bridge_walk)
This is a dictionary of Bridge table metadata subdivided into dictionaries for each link relationship. The metadata for 
each link relationship includes Bridge table column aliases (bridge_x), Link table name and foreign key column names 
(link_x), and the related Effectivity Satellite table details (eff_sat_x).

#### Stage Load Date Timestamps (stage_tables_ldts)
List of stage table load date timestamp columns. These are used to find the water-level, i.e. the latest date that hasn't 
yet been impacted by the stage table.

#### Hub Load Date Timestamp (src_ldts)
Hub load date timestamp column. This is used to distinguish new key relationships when compared to the water-level.

### Creating Bridge models

Create a new dbt model as before. We'll call this one `bridge_customer_order`. 

=== "bridge_customer_order.sql"

    ``` jinja
    {{ automate_dv.bridge(source_model=source_model, src_pk=src_pk,
                          src_ldts=src_ldts,
                          bridge_walk=bridge_walk,
                          as_of_dates_table=as_of_dates_table,
                          stage_tables_ldts=stage_tables_ldts) }}
    ```


To create a Bridge model, we simply copy and paste the above template into a model named after the Bridge table we
are creating. AutomateDV will generate a Bridge table using parameters provided in the following steps.

#### Materialisation

Bridge tables should use the `bridge_incremental` materialisation, as the Bridge is remade with each new As of Date table. 

### Adding the metadata

Let's look at the metadata we need to provide to the [bridge](../macros/index.md#bridge) macro.

| Parameter         | Value                                                                    |
|-------------------|--------------------------------------------------------------------------|
| source_model      | hub_customer                                                             |
| src_pk            | CUSTOMER_HK                                                              |
| src_ldts          | LOAD_DATETIME                                                            |
| as_of_dates_table | AS_OF_DATE                                                               |
| bridge_walk       | {'CUSTOMER_ORDER':                                                       |
|                   | &emsp;&emsp;{'bridge_link_pk': 'LINK_CUSTOMER_ORDER_HK',                 |
|                   | &emsp;&emsp;&nbsp;'bridge_end_date': 'EFF_SAT_CUSTOMER_ORDER_ENDDATE',   |
|                   | &emsp;&emsp;&nbsp;'bridge_load_date': 'EFF_SAT_CUSTOMER_ORDER_LOADDATE', |
|                   | &emsp;&emsp;&nbsp;'link_table': 'LINK_CUSTOMER_ORDER',                   |
|                   | &emsp;&emsp;&nbsp;'link_pk': 'CUSTOMER_ORDER_HK',                        |
|                   | &emsp;&emsp;&nbsp;'link_fk1': 'CUSTOMER_HK',                             |
|                   | &emsp;&emsp;&nbsp;'link_fk2': 'ORDER_HK',                                |
|                   | &emsp;&emsp;&nbsp;'eff_sat_table': 'EFF_SAT_CUSTOMER_ORDER',             |
|                   | &emsp;&emsp;&nbsp;'eff_sat_pk': 'CUSTOMER_ORDER_HK',                     |
|                   | &emsp;&emsp;&nbsp;'eff_sat_end_date': 'END_DATE',                        |
|                   | &emsp;&emsp;&nbsp;'eff_sat_load_date': 'LOAD_DATETIME'},                 |
|                   | &nbsp;'ORDER_PRODUCT':                                                   |
|                   | &emsp;&emsp;{'bridge_link_pk': 'LINK_ORDER_PRODUCT_HK',                  |
|                   | &emsp;&emsp;&nbsp;'bridge_end_date': 'EFF_SAT_ORDER_PRODUCT_ENDDATE',    |
|                   | &emsp;&emsp;&nbsp;'bridge_load_date': 'EFF_SAT_ORDER_PRODUCT_LOADDATE',  |
|                   | &emsp;&emsp;&nbsp;'link_table': 'LINK_ORDER_PRODUCT',                    |
|                   | &emsp;&emsp;&nbsp;'link_pk': 'ORDER_PRODUCT_HK',                         |
|                   | &emsp;&emsp;&nbsp;'link_fk1': 'ORDER_HK',                                |
|                   | &emsp;&emsp;&nbsp;'link_fk2': 'PRODUCT_HK',                              |
|                   | &emsp;&emsp;&nbsp;'eff_sat_table': 'EFF_SAT_ORDER_PRODUCT',              |
|                   | &emsp;&emsp;&nbsp;'eff_sat_pk': 'ORDER_PRODUCT_HK',                      |
|                   | &emsp;&emsp;&nbsp;'eff_sat_end_date': 'END_DATE',                        |
|                   | &emsp;&emsp;&nbsp;'eff_sat_load_date': 'LOAD_DATETIME'}}                 |
| stage_tables_ldts | {'STG_CUSTOMER_ORDER': 'LOAD_DATETIME',                                  |
|                   | &nbsp;'STG_ORDER_PRODUCT': 'LOAD_DATETIME'}                              |


#### Source table

Here we will define the metadata for the source_model. We will use the `HUB_CUSTOMER` that we built before.

=== "bridge_customer_order.sql"

    ```jinja
    {%- set yaml_metadata -%}
    source_model: hub_customer
    ...
    ```

#### Source columns

Next we need to choose which source columns we will use in our `BRIDGE_CUSTOMER_ORDER`:

1. The primary key of the parent Hub, which is a hashed natural key. 
The `CUSTOMER_HK` we created earlier in the [Hub](tut_hubs.md) section will be used for `BRIDGE_CUSTOMER_ORDER` as the origin Primary Key.

2. The `LOAD_DATETIME` column of the Hub, which represents the load date timestamp the `CUSTOMER_HK` is valid for.

=== "bridge_customer_order.sql"

    ```jinja hl_lines="3 4"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    ...
    ```

#### As of Date Table

The As of Date table is the source information of the [As of Dates](tut_as_of_date.md).
This will provide the dates for which to generate the Bridge table.

Here we name our As of Date table `AS_OF_DATE`. 

=== "bridge_customer_order.sql"

    ```jinja hl_lines="5"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    ...
    ```

#### Bridge table parameters (`bridge_walk`)

Finally, we need to choose which Links to incorporate in our `BRIDGE_CUSTOMER_ORDER`. 

Below there are described the different Bridge aliases, Links table and column names, Effectivity Satellite table and column names associated with one of the Link - Effectivity Satellite pair (`CUSTOMER_ORDER`).

1. The `LINK_CUSTOMER_ORDER_HK` will be the alias for the Primary Key column of the `LINK_CUSTOMER_ORDER` Link inside the `BRIDGE_CUSTOMER_ORDER` tables.
2. The `EFF_SAT_CUSTOMER_ORDER_ENDDATE` is the Bridge alias for the `END_DATE` column of the `EFF_SAT_CUSTOMER_ORDER` Effectivity Satellite.
3. The `EFF_SAT_CUSTOMER_ORDER_LOADDATE` is the Bridge alias for the `LOAD_DATETIME` column of the `EFF_SAT_CUSTOMER_ORDER` Effectivity Satellite.
4. The full table name of the Link connecting the _Customer_ and _Order_ Hubs is `LINK_CUSTOMER_ORDER`.
5. The name of the Primary Key column of `LINK_CUSTOMER_ORDER` is `CUSTOMER_ORDER_HK`.   
6. The first Foreign Key is `CUSTOMER_HK`.
7. The second Foreign Key is `ORDER_HK`.
8. The full table name of the associated Effectivity Satellite is `EFF_SAT_CUSTOMER_ORDER`.
9. The Primary Key of the `EFF_SAT_CUSTOMER_ORDER` table is the same as of the parent link: `CUSTOMER_ORDER_HK`
10. The name of the column inside the `EFF_SAT_CUSTOMER_ORDER` table describing the timestamp when a `CUSTOMER_ORDER` relationship ended is `END_DATE`.  
11. The name of the column inside the `EFF_SAT_CUSTOMER_ORDER` table recording the load date/timestamp of a `CUSTOMER_ORDER` relationship is `LOAD_DATETIME`.

In a similar fashion, continue defining the different aliases for the `ORDER_PRODUCT` Link and Effectivity Satellite columns. 

The model below only defines two Link relationships, but to add others you would follow the same method inside 
the `bridge_walk` metadata, adding one entry per Link.

=== "bridge_customer_order.sql"

    ```jinja hl_lines="6-30"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    bridge_walk:
      CUSTOMER_ORDER:
        bridge_link_pk: LINK_CUSTOMER_ORDER_HK
        bridge_end_date: EFF_SAT_CUSTOMER_ORDER_ENDDATE
        bridge_load_date: EFF_SAT_CUSTOMER_ORDER_LOADDATE
        link_table: LINK_CUSTOMER_ORDER
        link_pk: CUSTOMER_ORDER_HK
        link_fk1: CUSTOMER_HK
        link_fk2: ORDER_HK
        eff_sat_table: EFF_SAT_CUSTOMER_ORDER
        eff_sat_pk: CUSTOMER_ORDER_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
      ORDER_PRODUCT:
        bridge_link_pk: LINK_ORDER_PRODUCT_HK
        bridge_end_date: EFF_SAT_ORDER_PRODUCT_ENDDATE
        bridge_load_date: EFF_SAT_ORDER_PRODUCT_LOADDATE
        link_table: LINK_ORDER_PRODUCT
        link_pk: ORDER_PRODUCT_HK
        link_fk1: ORDER_HK
        link_fk2: PRODUCT_HK
        eff_sat_table: EFF_SAT_ORDER_PRODUCT
        eff_sat_pk: ORDER_PRODUCT_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
    ...
    ```

#### Stage metadata 

Finally, we add the Links & Effectivity Satellites stage table names and their Load Date/Timestamp column name. 

=== "bridge_customer_order.sql"

    ```jinja hl_lines="31-33"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    bridge_walk:
      CUSTOMER_ORDER:
        bridge_link_pk: LINK_CUSTOMER_ORDER_HK
        bridge_end_date: EFF_SAT_CUSTOMER_ORDER_ENDDATE
        bridge_load_date: EFF_SAT_CUSTOMER_ORDER_LOADDATE
        link_table: LINK_CUSTOMER_ORDER
        link_pk: CUSTOMER_ORDER_HK
        link_fk1: CUSTOMER_HK
        link_fk2: ORDER_HK
        eff_sat_table: EFF_SAT_CUSTOMER_ORDER
        eff_sat_pk: CUSTOMER_ORDER_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
      ORDER_PRODUCT:
        bridge_link_pk: LINK_ORDER_PRODUCT_HK
        bridge_end_date: EFF_SAT_ORDER_PRODUCT_ENDDATE
        bridge_load_date: EFF_SAT_ORDER_PRODUCT_LOADDATE
        link_table: LINK_ORDER_PRODUCT
        link_pk: ORDER_PRODUCT_HK
        link_fk1: ORDER_HK
        link_fk2: PRODUCT_HK
        eff_sat_table: EFF_SAT_ORDER_PRODUCT
        eff_sat_pk: ORDER_PRODUCT_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
    stage_tables_ldts:
      STG_CUSTOMER_ORDER: LOAD_DATETIME
      STG_ORDER_PRODUCT: LOAD_DATETIME
    {%- endset -%}
    ```

In the end, our model should look like the following: 

=== "bridge_customer_order.sql"

    ```jinja
    {{ config(materialized="bridge_incremental") }}

    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    bridge_walk:
      CUSTOMER_ORDER:
        bridge_link_pk: LINK_CUSTOMER_ORDER_HK
        bridge_end_date: EFF_SAT_CUSTOMER_ORDER_ENDDATE
        bridge_load_date: EFF_SAT_CUSTOMER_ORDER_LOADDATE
        link_table: LINK_CUSTOMER_ORDER
        link_pk: CUSTOMER_ORDER_HK
        link_fk1: CUSTOMER_HK
        link_fk2: ORDER_HK
        eff_sat_table: EFF_SAT_CUSTOMER_ORDER
        eff_sat_pk: CUSTOMER_ORDER_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
      ORDER_PRODUCT:
        bridge_link_pk: LINK_ORDER_PRODUCT_HK
        bridge_end_date: EFF_SAT_ORDER_PRODUCT_ENDDATE
        bridge_load_date: EFF_SAT_ORDER_PRODUCT_LOADDATE
        link_table: LINK_ORDER_PRODUCT
        link_pk: ORDER_PRODUCT_HK
        link_fk1: ORDER_HK
        link_fk2: PRODUCT_HK
        eff_sat_table: EFF_SAT_ORDER_PRODUCT
        eff_sat_pk: ORDER_PRODUCT_HK
        eff_sat_end_date: END_DATE
        eff_sat_load_date: LOAD_DATETIME
    stage_tables_ldts:
      STG_CUSTOMER_ORDER: LOAD_DATETIME
      STG_ORDER_PRODUCT: LOAD_DATETIME
    {%- endset -%}

    {% set metadata_dict = fromyaml(yaml_metadata) %}

    {% set source_model = metadata_dict["source_model"] %}
    {% set src_pk = metadata_dict["src_pk"] %}
    {% set src_ldts = metadata_dict["src_ldts"] %}
    {% set as_of_dates_table = metadata_dict["as_of_dates_table"] %}
    {% set bridge_walk = metadata_dict["bridge_walk"] %}
    {% set stage_tables_ldts = metadata_dict["stage_tables_ldts"] %}

    {{ automate_dv.bridge(source_model=source_model, src_pk=src_pk,
                          src_ldts=src_ldts,
                          bridge_walk=bridge_walk,
                          as_of_dates_table=as_of_dates_table,
                          stage_tables_ldts=stage_tables_ldts) }}
    ```

### Running dbt

In order to finalise the creation of the `bridge_customer_order` table we use the following dbt command:

`dbt run -s +bridge_customer_order`

The resulting Bridge table should look like this:

| CUSTOMER_HK | AS_OF_DATE              | LINK_CUSTOMER_ORDER_HK | LINK_ORDER_PRODUCT_HK |
|-------------|-------------------------|------------------------|-----------------------|
| B8C37E...   | 2018-06-01 00:00:00.000 | 72A160...              | 8A2C0A...             |
| .           | .                       | .                      | .                     |
| .           | .                       | .                      | .                     |
| FED333...   | 2018-06-01 12:00:00.000 | 1CE6A9...              | B45674...             |

--8<-- "includes/abbreviations.md"
