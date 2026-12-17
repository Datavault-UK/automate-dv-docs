Extended Tracking Satellites (XTS) keep track of every record loaded to one or more Satellites. 
A Satellite only stores a record when the payload changes, but an XTS records each hashdiff for each key every time 
it is loaded, even when nothing changed.

This is useful for reconstructing loads, auditing, change data capture and more. This full history of what was 
loaded and when is also what is needed to handle out of sequence loads (records which arrive later than records 
which came after them), as it tells you what the Satellite's timeline looked like before the late record arrived.

### Structure

Our Extended Tracking Satellite structures will contain:

#### Primary Key (src_pk)
A primary key (or surrogate key) which is usually a hashed representation of the natural key. For an XTS we would expect this to be the same as the corresponding Hub or Link PK.

#### Satellite name (src_satellite.sat_name)
The name of the Satellite that the payload is being staged to. This allows us to use one XTS table to track records for many Satellites and accurately maintain their timelines.


!!! note "Understanding the src_satellite parameter"
    [Read More](../metadata.md#understanding-the-src_satellite-parameter)


#### Hashdiff (src_satellite.hashdiff)
A hashed representation of the record's payload. As an XTS only needs to identify differences in payload, it is more suitable to store the hash rather than the full payload.

#### Load Date/Timestamp (src_ldts)
A load date or load date timestamp. This identifies when the record was first loaded into the database.

#### Record Source (src_source)
The source for the record. This can be a code which is assigned to a source name in an external lookup table, 
or a string directly naming the source system.
(i.e. `1` from the [staging tutorial](tut_staging.md#derived-columns), 
which is the code for the `raw_orders` source)

#### Extra Columns (src_extra_columns) - optional
Any additional columns from the stage which you would like to carry into the XTS. 
This parameter is optional and isn't needed for this tutorial. [Read more](../macros/index.md#xts)

### Adding the Satellite name to the stage

The XTS reads the name of each Satellite it tracks from a column in the stage. In this tutorial, we track the 
`sat_customer_details` Satellite from the [Satellites tutorial](tut_satellites.md), so we add a constant 
column holding its name to the derived columns of our `stg_orders` stage:

=== "stg_orders.sql"

    ```yaml hl_lines="7"
    derived_columns:
      RECORD_SOURCE: "!1"
      LOAD_DATETIME: "CRM_DATA_INGESTION_TIME"
      EFFECTIVE_FROM: "ORDER_DATE"
      START_DATE: "ORDER_DATE"
      END_DATE: "CAST('9999-12-31' AS DATE)"
      SATELLITE_CUSTOMER_DETAILS: "!SAT_CUSTOMER_DETAILS"
    ```

### Creating Extended Tracking Satellite models

Create a new dbt model as before. We'll call this one `xts_customer`. 

=== "xts_customer.sql"

    ```jinja
    {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                       src_source=src_source, source_model=source_model) }}
    ```

To create a XTS model, we simply copy and paste the above template into a model named after the XTS we
are creating. AutomateDV will generate an XTS using parameters provided in the next steps.

#### Materialisation

The recommended materialisation for **Extended Tracking Satellites** is `incremental`, as we load and add new records to the existing data set.

### Adding the metadata

Let's look at the metadata we need to provide to the [xts macro](../macros/index.md#xts).

We provide the column names which we would like to select from the staging area (`source_model`).

Using our [knowledge](#structure) of what columns we need in our `xts_customer` XTS, we can identify columns in our
staging layer which map to them:

| Parameter     | Value                                                                   |
|---------------|-------------------------------------------------------------------------|
| source_model  | stg_orders                                                            |
| src_pk        | CUSTOMER_HK                                                             |
| src_satellite | {"SAT_CUSTOMER_DETAILS":                                                |
|               | &emsp;&emsp;{"sat_name": {"SATELLITE_NAME": "SATELLITE_CUSTOMER_DETAILS"}, |
|               | &emsp;&emsp;&nbsp;"hashdiff": {"HASHDIFF": "CUSTOMER_HASHDIFF"}}        |
|               | }                                                                       |
| src_ldts      | LOAD_DATETIME                                                           |
| src_source    | RECORD_SOURCE                                                           |

When we provide the metadata above, our model should now look like the following:

=== "xts_customer.sql"

    ```jinja
    {{ config(materialized='incremental') }}
    
    {%- set yaml_metadata -%}
    source_model: stg_orders
    src_pk: CUSTOMER_HK
    src_satellite:
      SAT_CUSTOMER_DETAILS:
        sat_name:
          SATELLITE_NAME: SATELLITE_CUSTOMER_DETAILS
        hashdiff:                
          HASHDIFF: CUSTOMER_HASHDIFF
    src_ldts: LOAD_DATETIME
    src_source: RECORD_SOURCE
    {%- endset -%}
    
    {% set metadata_dict = fromyaml(yaml_metadata) %}

    {% set source_model = metadata_dict["source_model"] %}
    {% set src_pk = metadata_dict["src_pk"] %}
    {% set src_satellite = metadata_dict["src_satellite"] %}
    {% set src_ldts = metadata_dict["src_ldts"] %}
    {% set src_source = metadata_dict["src_source"] %}

    {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                       src_source=src_source, source_model=source_model) }}
    ```

!!! Note
    See our [metadata reference](../metadata.md#extended-tracking-satellites-xts) for more detail on how to provide metadata to XTS structures.

### Running dbt

With our model complete and our metadata stored in our YAML, we can run dbt to create our `xts_customer` table.

`dbt run -s +xts_customer`
    
The resulting Extended Tracking Satellite table will look like this:

| CUSTOMER_HK | HASHDIFF  | SATELLITE_NAME       | LOAD_DATETIME           | RECORD_SOURCE |
|-------------|-----------|----------------------|-------------------------|---------------|
| B8C37E...   | 3C5984... | SAT_CUSTOMER_DETAILS | 1993-01-01 00:00:00.000 | 1             |
| .           | .         | .                    | .                       | .             |
| .           | .         | .                    | .                       | .             |
| FED333...   | D8CB1F... | SAT_CUSTOMER_DETAILS | 1993-01-01 00:00:00.000 | 1             |

!!! tip
    To track more Satellites in the same XTS, add an entry for each one to `src_satellite`, along with a derived column holding its name. 
    See [Understanding the src_satellite parameter](../metadata.md#understanding-the-src_satellite-parameter).

--8<-- "includes/abbreviations.md"