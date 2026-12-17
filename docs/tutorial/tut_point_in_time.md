!!! warning
    **Deprecated since v0.11.0**

    The **pit()** macro is deprecated, and logs a warning when used. It is not currently fit-for-purpose and needs significant 
    usability and performance improvements, as well as a design overhaul. An improved implementation will be released in a 
    future version of AutomateDV, and this tutorial will be updated to match. [Read more](../macros/index.md#pit)

A Point-In-Time table is a query assistant structure, part of the Business Vault, meant to improve the performance of 
loading and creating the information marts. Given a supplied list of dates/timestamps in an 
[As of Date table](tut_as_of_date.md), the PIT table will identify the relevant records from 
each Satellite for that specific date/timestamp and record the Hash Key and the LDTS value of that Satellite record. 
By identifying the coordinates of the relevant records at each point-in-time a priori, the information marts queries 
can make use of equi-joins which offer a significant boost in performance.    

The recommendation is to use the PIT table when referencing at least two Satellites and especially when the Satellites
have different rates of update. 

### Structure

Our Point-In-Time structures will contain:

#### Source Model (source_model)
This is the name of the parent Hub that contains the primary key (src_pk) and to which the Satellites are connected to. 

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key. This will be the primary key used
by the parent Hub.

#### Load Date/Timestamp (src_ldts)
This is a string with the name of the Hub's Load Date/Timestamp column 

#### As of Date Table (as_of_dates_table) 
The `as_of_dates_table` describes the history needed to construct the PIT table as a list of dates. This is where you would 
supply the name of your As of Date table.

#### Satellites (satellites)
This is a dictionary that contains the metadata for the Satellites in subject. It will have three levels of keys. 

The first level key is the name of the Satellite in uppercase.

The second level keys will be _pk_ and _ldts_.

The third level key will be _'PK'_ and _'LDTS'_. The expected value for the _'PK'_ key is the Hash Key column name of the Satellite (e.g. CUSTOMER_HK). 
The expected value for the _'LDTS'_ key is the Load Date/Timestamp column name of the Satellite (e.g. LOAD_DATETIME).

#### Stage Models (stage_tables_ldts)
This is a dictionary that contains the names of the Load Date/Timestamp columns for each stage table sourcing the Satellites.

The keys in the dictionary will be the stage table names (e.g. 'STG_CUSTOMER_DETAILS'), whereas the values will be 
the name of the Load Date/Timestamp column for that stage table (e.g. 'LOAD_DATETIME')

!!! tip
    To see a full example of how the metadata needs to be defined for a PIT object, please check the PIT section on the [metadata](../metadata.md#point-in-time-pit-tables) page.

### Creating PIT models

Create a new dbt model as before. We'll call this one `pit_customer`. 

=== "pit_customer.sql"

    ``` jinja
    {{ automate_dv.pit(source_model=source_model, src_pk=src_pk,
                       as_of_dates_table=as_of_dates_table,
                       satellites=satellites,
                       stage_tables_ldts=stage_tables_ldts,
                       src_ldts=src_ldts) }}
    ```

To create a PIT model, we simply copy and paste the above template into a model named after the PIT we
are creating. AutomateDV will generate a PIT using parameters provided in the next steps.

#### Materialisation

PIT tables should use the `pit_incremental` materialisation, as they will be remade with every new As of Date table. 

### Adding the metadata

Let's look at the metadata we need to provide to the [pit](../macros/index.md#pit) macro.

| Parameter         | Value                                                                         |
|-------------------|-------------------------------------------------------------------------------|
| source_model      | hub_customer                                                                  |
| src_pk            | CUSTOMER_HK                                                                   |
| as_of_dates_table | AS_OF_DATE                                                                    |
| satellites        | {"SAT_CUSTOMER_DETAILS":                                                      |
|                   | &emsp;&emsp;{"pk": {"PK": "CUSTOMER_HK"}, "ldts": {"LDTS": "LOAD_DATETIME"}}, |
|                   | &nbsp;"SAT_CUSTOMER_LOGIN":                                                   |
|                   | &emsp;&emsp;{"pk": {"PK": "CUSTOMER_HK"}, "ldts": {"LDTS": "LOAD_DATETIME"}}  |
|                   | }                                                                             |
| stage_tables_ldts | {"STG_CUSTOMER_DETAILS": "LOAD_DATETIME",                                     |
|                   | "STG_CUSTOMER_LOGIN": "LOAD_DATETIME"}                                        |
| src_ldts          | LOAD_DATETIME                                                                 |

#### Source table

Here we will define the metadata for the source_model. We will use the HUB_CUSTOMER that we built before.

=== "pit_customer.sql"

    ```jinja
    {%- set yaml_metadata -%}
    source_model: hub_customer
    ...
    ```

#### Primary Key

Next, we need to add the Hub's Primary Key column 

=== "pit_customer.sql"

    ```jinja hl_lines="3"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    ...
    ```

#### Load Date/Timestamp

Next, we add the Load Date/Timestamp column name of the parent Hub 

=== "pit_customer.sql"

    ```jinja hl_lines="4"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    ...
    ```

#### As of Date Table 

Next, we provide the table name of the PIT's As of Date table.

=== "pit_customer.sql"

    ```jinja hl_lines="5"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    ...
    ```

#### Satellites metadata

Here we add the Satellite related details (i.e. the Primary/Hash Key and the Load Date/Timestamp column names)

=== "pit_customer.sql"

    ```jinja hl_lines="6-16"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    satellites: 
      SAT_CUSTOMER_DETAILS:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
      SAT_CUSTOMER_LOGIN:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
    ...
    ```

#### Stage metadata 

Finally, we add Satellites' stage table names and their Load Date/Timestamp column names

=== "pit_customer.sql"

    ```jinja hl_lines="17-19"
    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    satellites: 
      SAT_CUSTOMER_DETAILS:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
      SAT_CUSTOMER_LOGIN:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
    stage_tables_ldts: 
      STG_CUSTOMER_DETAILS: LOAD_DATETIME
      STG_CUSTOMER_LOGIN: LOAD_DATETIME    
    {%- endset -%}
    ```

Now, our model should look like the following:

=== "pit_customer.sql"

    ```jinja
    {{ config(materialized='pit_incremental') }}

    {%- set yaml_metadata -%}
    source_model: hub_customer
    src_pk: CUSTOMER_HK
    src_ldts: LOAD_DATETIME
    as_of_dates_table: AS_OF_DATE
    satellites: 
      SAT_CUSTOMER_DETAILS:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
      SAT_CUSTOMER_LOGIN:
        pk:
          PK: CUSTOMER_HK
        ldts:
          LDTS: LOAD_DATETIME
    stage_tables_ldts: 
      STG_CUSTOMER_DETAILS: LOAD_DATETIME
      STG_CUSTOMER_LOGIN: LOAD_DATETIME    
    {%- endset -%}

    {% set metadata_dict = fromyaml(yaml_metadata) %}
    
    {% set source_model = metadata_dict['source_model'] %}
    {% set src_pk = metadata_dict['src_pk'] %}
    {% set as_of_dates_table = metadata_dict['as_of_dates_table'] %}
    {% set satellites = metadata_dict['satellites'] %}
    {% set stage_tables_ldts = metadata_dict['stage_tables_ldts'] %}
    {% set src_ldts = metadata_dict['src_ldts'] %}

    {{ automate_dv.pit(source_model=source_model, src_pk=src_pk,
                       as_of_dates_table=as_of_dates_table,
                       satellites=satellites,
                       stage_tables_ldts=stage_tables_ldts,
                       src_ldts=src_ldts) }}
    ```

!!! Note 
    
    See our [metadata reference](../metadata.md#point-in-time-pit-tables) for more details on how to provide metadata to PITs.

### Running dbt

With our model complete and our YAML written, we can run dbt to create our `pit_customer` table.

`dbt run -s +pit_customer`

The resulting Point in Time table would look like this:

| CUSTOMER_HK | AS_OF_DATE | SAT_CUSTOMER_DETAILS_PK | SAT_CUSTOMER_DETAILS_LDTS | SAT_CUSTOMER_LOGIN_PK | SAT_CUSTOMER_LOGIN_LDTS |
|-------------|------------|-------------------------|---------------------------|-----------------------|-------------------------|
| B8C37E...   | 2021-11-01 | B8C37E...               | 2020-06-05                | 000000...             | 1900-01-01              |
| FED333...   | 2021-11-01 | FED333...               | 2017-04-24                | FED333...             | 2021-04-01              |
| .           | .          | .                       | .                         | .                     | .                       |
| .           | .          | .                       | .                         | .                     | .                       |
| B8C37E...   | 2021-11-15 | B8C37E...               | 2021-11-09                | B8C37E...             | 2021-11-14              |
| FED333...   | 2021-11-15 | FED333...               | 2017-04-24                | FED333...             | 2021-04-01              |
| .           | .          | .                       | .                         | .                     | .                       |
| .           | .          | .                       | .                         | .                     | .                       |
| B8C37E...   | 2021-11-30 | B8C37E...               | 2021-11-09                | B8C37E...             | 2021-11-29              |
| FED333...   | 2021-11-30 | FED333...               | 2021-11-20                | FED333...             | 2021-04-01              |

--8<-- "includes/abbreviations.md"