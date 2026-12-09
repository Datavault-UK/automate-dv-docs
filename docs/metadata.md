AutomateDV is metadata driven. On this page, we provide an overview of how to provide and store the data for **AutomateDV
macros**.

For all other metadata and configurations, please refer to
the [dbt configurations reference](https://docs.getdbt.com/reference/dbt_project.yml).

For further details about how to use the macros in this section, see [table templates](macros/index.md#table-templates).

### Approaches

This page describes two ways of providing metadata to the macros: [variables](#per-model-variables) and
[YAML strings](#per-model-yaml-strings). There are many other ways to do it, and the choice comes down to user and
organisation preference.

!!! note
    The macros **do not care** how the metadata parameters get provided, as long as they are of the correct type.
    Parameter data types definitions are available on the [macros](macros/index.md) page. The approaches below are simply our
    recommendations, which we hope provide a good balance of manageability and readability.

**All approaches for the same structure will produce the same result/output, the only difference is how the metadata is provided.**

It is worth noting that with larger projects, metadata management gets increasingly harder and can become unwieldy.
See [managing metadata at scale](#managing-metadata-at-scale) for a more detailed discussion.

We can reduce the impact of this problem by providing the metadata for a given model, in the model itself. This approach
does have the drawback that the creation of models is significantly less copy-and-paste, but the metadata management
improvements are usually worth it.

#### Per-model - Variables

You may provide metadata on a per-model basis by assigning each parameter to its own variable with `set`. This is useful
if you have a small amount of metadata, made up of strings and short lists.

##### Example

=== "hub_customer.sql"

    ```jinja
    {%- set source_model = "stg_customer" -%}
    {%- set src_pk = "CUSTOMER_HK" -%}
    {%- set src_nk = "CUSTOMER_ID" -%}
    {%- set src_ldts = "LOAD_DATETIME" -%}
    {%- set src_source = "RECORD_SOURCE" -%}
    
    {{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_ldts=src_ldts,
                       src_source=src_source, source_model=source_model) }}
    ```

#### Per-model - YAML strings

If you want to provide metadata inside the model itself, but find yourself disliking the variables format for larger collections
of metadata or certain data types (e.g. dict literals), then providing a YAML string inside a block
`set` assignment is a good alternative to using multiple individual `set` assignments. This approach takes advantage of
the `fromyaml()` built-in jinja function provided by dbt, which is
documented [here](https://docs.getdbt.com/reference/dbt-jinja-functions/fromyaml/).

The below example for a Hub is a little excessive for the small amount of metadata provided, so there is also a stage
example provided to help better convey the difference.

!!! warning 

    dbt does not yet provide any syntax checking in these YAML strings, often leading to confusing and
    misleading error messages. If you find that variables which are extracted from the YAML string are empty, it is an
    indicator that the YAML did not compile correctly, and you should check your formatting; including indentation.

##### Examples

=== "hub_customer.sql"

    ```jinja
    {%- set yaml_metadata -%}
    source_model: stg_customer
    src_pk: CUSTOMER_HK
    src_nk: CUSTOMER_ID
    src_ldts: LOAD_DATETIME
    src_source: RECORD_SOURCE
    {%- endset -%}
    
    {% set metadata_dict = fromyaml(yaml_metadata) %}
    
    {{ automate_dv.hub(src_pk=metadata_dict["src_pk"],
                       src_nk=metadata_dict["src_nk"], 
                       src_ldts=metadata_dict["src_ldts"],
                       src_source=metadata_dict["src_source"],
                       source_model=metadata_dict["source_model"]) }}
    ```

=== "stg_customer.sql"

    ```jinja
    {%- set yaml_metadata -%}
    source_model: raw_customer
    derived_columns:
      RECORD_SOURCE: "!RAW_CUSTOMER"
      EFFECTIVE_FROM: BOOKING_DATE
    hashed_columns:
      CUSTOMER_HK: CUSTOMER_ID
      NATION_HK: NATION_ID
      CUSTOMER_HASHDIFF:
        is_hashdiff: true
        columns:
          - CUSTOMER_NAME
          - CUSTOMER_ID
          - CUSTOMER_PHONE
          - CUSTOMER_DOB
    null_columns:
      required: 
        - CUSTOMER_ID
      optional:
        - NATION_ID
    ranked_columns:
      AUTOMATE_DV_RANK:
        partition_by: CUSTOMER_ID
        order_by: BOOKING_DATE
    {%- endset -%}
       
    {% set metadata_dict = fromyaml(yaml_metadata) %}

    {% set source_model = metadata_dict["source_model"] %}
    {% set derived_columns = metadata_dict["derived_columns"] %}
    {% set null_columns = metadata_dict["null_columns"] %}
    {% set hashed_columns = metadata_dict["hashed_columns"] %}
    {% set ranked_columns = metadata_dict["ranked_columns"] %}
    
    {{ automate_dv.stage(include_source_columns=true,
                         source_model=source_model,
                         derived_columns=derived_columns,
                         null_columns=null_columns,
                         hashed_columns=hashed_columns,
                         ranked_columns=ranked_columns) }}
    ```

    !!! note
        '!' at the beginning of strings is syntactic sugar provided by AutomateDV for creating constant values. 
        [Read More](macros/stage_macro_configurations.md#defining-constants)

### Example names used on this page

All examples on this page use the same set of models and columns, so you can follow one structure through to the next.

??? info "Models and columns used in the examples"

    | Model                     | Kind              | Key columns                                                    | Other columns used                                                                                     |
    |---------------------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
    | `stg_customer`          | Stage             | `CUSTOMER_HK`, `NATION_HK`                                     | `CUSTOMER_ID`, `NATION_ID`, `CUSTOMER_NAME`, `CUSTOMER_DOB`, `CUSTOMER_PHONE`, `CUSTOMER_HASHDIFF`, `CUSTOMER_PHONE_HASHDIFF`, `CUSTOMER_LOGIN_HASHDIFF`, `BOOKING_DATE`, `TENANT_ID` |
    | `stg_orders`            | Stage             | `ORDER_HK`, `CUSTOMER_HK`, `CUSTOMER_ORDER_HK`                 | `ORDER_ID`, `CUSTOMER_ID`, `START_DATE`, `END_DATE`, `TENANT_ID`                                       |
    | `stg_transactions`      | Stage             | `TRANSACTION_HK`, `CUSTOMER_HK`, `ORDER_HK`, `CUSTOMER_ORDER_HK` | `TRANSACTION_NUMBER`, `TRANSACTION_DATE`, `TYPE`, `AMOUNT`, `TENANT_ID`                              |
    | `hub_customer`            | Hub               | `CUSTOMER_HK`                                                  | `CUSTOMER_ID`                                                                                          |
    | `link_customer_order`     | Link              | `CUSTOMER_ORDER_HK`                                            | `CUSTOMER_HK`, `ORDER_HK`                                                                              |
    | `sat_customer_details`    | Satellite         | `CUSTOMER_HK`                                                  | `CUSTOMER_HASHDIFF`, `CUSTOMER_NAME`, `CUSTOMER_DOB`, `CUSTOMER_PHONE`                                 |
    | `eff_sat_customer_order`  | Eff. Satellite    | `CUSTOMER_ORDER_HK`                                            | Driving key `ORDER_HK`, secondary key `CUSTOMER_HK`                                                    |

    Every stage also provides `LOAD_DATETIME`, `RECORD_SOURCE` and `EFFECTIVE_FROM`.

___

### Staging

#### Parameters

[stage macro parameters](macros/index.md#stage)

#### Metadata

!!! note
    Stage metadata is made up of nested mappings, which are hard to read as Jinja dict literals, so only the YAML strings
    approach is shown.

=== "Per-model - YAML strings"

    === "All components"
    
        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        derived_columns:
          RECORD_SOURCE: "!RAW_CUSTOMER"
          EFFECTIVE_FROM: BOOKING_DATE
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
          NATION_HK: NATION_ID
          CUSTOMER_HASHDIFF:
            is_hashdiff: true
            columns:
              - CUSTOMER_NAME
              - CUSTOMER_ID
              - CUSTOMER_PHONE
              - CUSTOMER_DOB
        null_columns:
          required: 
            - CUSTOMER_ID
          optional:
            - NATION_ID
        ranked_columns:
          AUTOMATE_DV_RANK:
            partition_by: CUSTOMER_ID
            order_by: BOOKING_DATE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
    
        {% set source_model = metadata_dict["source_model"] %}
        {% set derived_columns = metadata_dict["derived_columns"] %}
        {% set null_columns = metadata_dict["null_columns"] %}
        {% set hashed_columns = metadata_dict["hashed_columns"] %}
        {% set ranked_columns = metadata_dict["ranked_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=true,
                             source_model=source_model,
                             derived_columns=derived_columns,
                             null_columns=null_columns,
                             hashed_columns=hashed_columns,
                             ranked_columns=ranked_columns) }}
        ```

    === "Only Source (ref style)"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        
        {{ automate_dv.stage(include_source_columns=true,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=none,
                             hashed_columns=none,
                             ranked_columns=none) }}
        ```
    
    === "Only Source (source style)"

        ```jinja
        {%- set yaml_metadata -%}
        source_model:
          raw_staging: raw_customer
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        
        {{ automate_dv.stage(include_source_columns=true,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=none,
                             hashed_columns=none,
                             ranked_columns=none) }}
        ```

    === "Only hashing"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
          NATION_HK: NATION_ID
          CUSTOMER_HASHDIFF:
            is_hashdiff: true
            columns:
              - CUSTOMER_NAME
              - CUSTOMER_ID
              - CUSTOMER_PHONE
              - CUSTOMER_DOB
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        {% set hashed_columns = metadata_dict["hashed_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=false,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=none,
                             hashed_columns=hashed_columns,
                             ranked_columns=none) }}
        ```

    === "Only derived"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        derived_columns:
          RECORD_SOURCE: "!RAW_CUSTOMER"
          EFFECTIVE_FROM: BOOKING_DATE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        {% set derived_columns = metadata_dict["derived_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=false,
                             source_model=source_model,
                             derived_columns=derived_columns,
                             null_columns=none,
                             hashed_columns=none,
                             ranked_columns=none) }}
        ```

    === "Only null key columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        null_columns:
          required: 
            - CUSTOMER_ID
          optional:
            - NATION_ID
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        {% set null_columns = metadata_dict["null_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=false,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=null_columns,
                             hashed_columns=none,
                             ranked_columns=none) }}
        ```

    === "Only ranked"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        ranked_columns:
          AUTOMATE_DV_RANK:
            partition_by: CUSTOMER_ID
            order_by: BOOKING_DATE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        {% set ranked_columns = metadata_dict["ranked_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=false,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=none,
                             hashed_columns=none,
                             ranked_columns=ranked_columns) }}
        ```

    === "Exclude Columns flag"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: raw_customer
        hashed_columns:
          CUSTOMER_HK: CUSTOMER_ID
          CUSTOMER_HASHDIFF:
            is_hashdiff: true
            exclude_columns: true
            columns:
              - BOOKING_DATE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {% set source_model = metadata_dict["source_model"] %}
        {% set hashed_columns = metadata_dict["hashed_columns"] %}
        
        {{ automate_dv.stage(include_source_columns=false,
                             source_model=source_model,
                             derived_columns=none,
                             null_columns=none,
                             hashed_columns=hashed_columns,
                             ranked_columns=none) }}
        ```

___

### Hubs

#### Parameters

[hub macro parameters](macros/index.md#hub)

#### Metadata

=== "Per-model - YAML strings"

    === "Single Source"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_nk: CUSTOMER_ID
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.hub(src_pk=metadata_dict["src_pk"],
                           src_nk=metadata_dict["src_nk"], 
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```
    
    === "Multi Source"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: 
          - stg_customer
          - stg_orders
        src_pk: CUSTOMER_HK
        src_nk: CUSTOMER_ID
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.hub(src_pk=metadata_dict["src_pk"],
                           src_nk=metadata_dict["src_nk"], 
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```

    === "Composite NK"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_nk: 
          - CUSTOMER_ID
          - CUSTOMER_DOB
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.hub(src_pk=metadata_dict["src_pk"],
                           src_nk=metadata_dict["src_nk"], 
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_nk: CUSTOMER_ID
        src_extra_columns:
          - TENANT_ID
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.hub(src_pk=metadata_dict["src_pk"],
                           src_nk=metadata_dict["src_nk"],
                           src_extra_columns=metadata_dict["src_extra_columns"],
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Single Source"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_nk = "CUSTOMER_ID" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Multi Source"

        ```jinja
        {%- set source_model = ["stg_customer", "stg_orders"] -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_nk = "CUSTOMER_ID" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Composite NK"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_nk = ["CUSTOMER_ID", "CUSTOMER_DOB"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_nk = "CUSTOMER_ID" -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.hub(src_pk=src_pk, src_nk=src_nk, src_extra_columns=src_extra_columns,
                           src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model) }}
        ```

`src_extra_columns` adds columns from the source model to the Hub without changing its loading logic.
It is optional, and is also accepted by the Link, Non-Historized Link, Satellite, Effectivity Satellite,
Multi-Active Satellite and Extended Tracking Satellite macros.

___

### Links

#### Parameters

[link macro parameters](macros/index.md#link)

#### Metadata

=== "Per-model - YAML strings"

    === "Single Source"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_orders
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

    === "Multi Source"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: 
          - stg_orders
          - stg_transactions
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

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_orders
        src_pk: CUSTOMER_ORDER_HK
        src_fk: 
          - CUSTOMER_HK
          - ORDER_HK
        src_extra_columns:
          - TENANT_ID
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.link(src_pk=metadata_dict["src_pk"],
                            src_fk=metadata_dict["src_fk"],
                            src_extra_columns=metadata_dict["src_extra_columns"],
                            src_ldts=metadata_dict["src_ldts"],
                            src_source=metadata_dict["src_source"], 
                            source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Single Source"

        ```jinja
        {%- set source_model = "stg_orders" -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                            src_source=src_source, source_model=source_model) }}
        ```

    === "Multi Source"

        ```jinja
        {%- set source_model = ["stg_orders", "stg_transactions"] -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_ldts=src_ldts,
                            src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_orders" -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.link(src_pk=src_pk, src_fk=src_fk, src_extra_columns=src_extra_columns,
                            src_ldts=src_ldts, src_source=src_source,
                            source_model=source_model) }}
        ```

___

### Non-Historized Links

###### (also known as transactional links)

#### Parameters

[nh_link macro parameters](macros/index.md#nh_link)

#### Metadata

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_transactions
        src_pk: TRANSACTION_HK
        src_fk: 
          - CUSTOMER_HK
          - ORDER_HK
        src_payload:
          - TRANSACTION_NUMBER
          - TRANSACTION_DATE
          - TYPE
          - AMOUNT
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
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

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_transactions
        src_pk: TRANSACTION_HK
        src_fk: 
          - CUSTOMER_HK
          - ORDER_HK
        src_payload:
          - TRANSACTION_NUMBER
          - TRANSACTION_DATE
          - TYPE
          - AMOUNT
        src_extra_columns:
          - TENANT_ID
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.nh_link(src_pk=metadata_dict["src_pk"],
                               src_fk=metadata_dict["src_fk"],
                               src_payload=metadata_dict["src_payload"],
                               src_extra_columns=metadata_dict["src_extra_columns"],
                               src_eff=metadata_dict["src_eff"],
                               src_ldts=metadata_dict["src_ldts"],
                               src_source=metadata_dict["src_source"],
                               source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Standard"

        ```jinja
        {%- set source_model = "stg_transactions" -%}
        {%- set src_pk = "TRANSACTION_HK" -%}
        {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_payload = ["TRANSACTION_NUMBER", "TRANSACTION_DATE", "TYPE", "AMOUNT"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.nh_link(src_pk=src_pk, src_fk=src_fk, src_payload=src_payload,
                               src_eff=src_eff, src_ldts=src_ldts,
                               src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_transactions" -%}
        {%- set src_pk = "TRANSACTION_HK" -%}
        {%- set src_fk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_payload = ["TRANSACTION_NUMBER", "TRANSACTION_DATE", "TYPE", "AMOUNT"] -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.nh_link(src_pk=src_pk, src_fk=src_fk, src_payload=src_payload,
                               src_extra_columns=src_extra_columns, src_eff=src_eff,
                               src_ldts=src_ldts, src_source=src_source,
                               source_model=source_model) }}
        ```

!!! note
    `t_link` is a deprecated alias of `nh_link` and logs a deprecation warning when used.
    Use `nh_link` for new models.

___

### Satellites

#### Parameters

[sat macro parameters](macros/index.md#sat)

#### Metadata

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_hashdiff: CUSTOMER_HASHDIFF
        src_payload:
          - CUSTOMER_NAME
          - CUSTOMER_DOB
          - CUSTOMER_PHONE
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

    === "Hashdiff Aliasing"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_hashdiff: 
          source_column: CUSTOMER_HASHDIFF
          alias: HASHDIFF
        src_payload:
          - CUSTOMER_NAME
          - CUSTOMER_DOB
          - CUSTOMER_PHONE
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

    === "Exclude Payload Columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_hashdiff: CUSTOMER_HASHDIFF
        src_payload:
          exclude_columns: true
          columns:
            - CUSTOMER_NAME
            - CUSTOMER_PHONE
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

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_hashdiff: CUSTOMER_HASHDIFF
        src_payload:
          - CUSTOMER_NAME
          - CUSTOMER_DOB
          - CUSTOMER_PHONE
        src_extra_columns:
          - TENANT_ID
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
    
        {{ automate_dv.sat(src_pk=metadata_dict["src_pk"],
                           src_hashdiff=metadata_dict["src_hashdiff"],
                           src_payload=metadata_dict["src_payload"],
                           src_extra_columns=metadata_dict["src_extra_columns"],
                           src_eff=metadata_dict["src_eff"],
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```

    === "Source filter"

        ```jinja
        {{ config(meta={'apply_source_filter': true}) }}

        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_hashdiff: CUSTOMER_HASHDIFF
        src_payload:
          - CUSTOMER_NAME
          - CUSTOMER_DOB
          - CUSTOMER_PHONE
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

=== "Per-model - Variables"

    === "Standard"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_hashdiff = "CUSTOMER_HASHDIFF" -%}
        {%- set src_payload = ["CUSTOMER_NAME", "CUSTOMER_DOB", "CUSTOMER_PHONE"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff,
                           src_payload=src_payload, src_eff=src_eff,
                           src_ldts=src_ldts, src_source=src_source, 
                           source_model=source_model) }}
        ```

    === "Hashdiff Aliasing"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_hashdiff = {"source_column": "CUSTOMER_HASHDIFF", "alias": "HASHDIFF"} -%}
        {%- set src_payload = ["CUSTOMER_NAME", "CUSTOMER_DOB", "CUSTOMER_PHONE"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff,
                           src_payload=src_payload, src_eff=src_eff,
                           src_ldts=src_ldts, src_source=src_source, 
                           source_model=source_model) }}
        ```

    === "Exclude Payload Columns"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_hashdiff = "CUSTOMER_HASHDIFF" -%}
        {%- set src_payload = {"exclude_columns": true, "columns": ["CUSTOMER_NAME", "CUSTOMER_PHONE"]} -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff,
                           src_payload=src_payload, src_eff=src_eff,
                           src_ldts=src_ldts, src_source=src_source, 
                           source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_hashdiff = "CUSTOMER_HASHDIFF" -%}
        {%- set src_payload = ["CUSTOMER_NAME", "CUSTOMER_DOB", "CUSTOMER_PHONE"] -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff,
                           src_payload=src_payload, src_extra_columns=src_extra_columns,
                           src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                           source_model=source_model) }}
        ```

    === "Source filter"

        ```jinja
        {{ config(meta={'apply_source_filter': true}) }}

        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_hashdiff = "CUSTOMER_HASHDIFF" -%}
        {%- set src_payload = ["CUSTOMER_NAME", "CUSTOMER_DOB", "CUSTOMER_PHONE"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.sat(src_pk=src_pk, src_hashdiff=src_hashdiff,
                           src_payload=src_payload, src_eff=src_eff,
                           src_ldts=src_ldts, src_source=src_source, 
                           source_model=source_model) }}
        ```

- **Hashdiff aliasing** allows you to set an alias for the `HASHDIFF` column.
  [Read more](./best_practises/hashing.md#hashdiff-aliasing)
- **`src_eff`** is optional. When provided, it is used to order records that share a load timestamp, as well as being
  loaded into the Satellite. [Read more](macros/index.md#providing-the-src_eff-parameter)
- **`apply_source_filter`** is a model config. In incremental runs it filters the source model to records loaded after
  the latest load timestamp already in the Satellite. Use it if your stage may contain data that has already been loaded.
  It can also be set at config level as `{{ config(apply_source_filter=true) }}`; the `meta` form shown above also works on
  dbt Fusion. [Read more](macros/index.md#sat)

___

### Effectivity Satellites

#### Parameters

[eff_sat macro parameters](macros/index.md#eff_sat)

#### Metadata

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_orders
        src_pk: CUSTOMER_ORDER_HK
        src_dfk: 
          - ORDER_HK
        src_sfk: CUSTOMER_HK
        src_start_date: START_DATE
        src_end_date: END_DATE
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.eff_sat(src_pk=metadata_dict["src_pk"],
                               src_dfk=metadata_dict["src_dfk"],
                               src_sfk=metadata_dict["src_sfk"],
                               src_start_date=metadata_dict["src_start_date"],
                               src_end_date=metadata_dict["src_end_date"],
                               src_eff=metadata_dict["src_eff"],
                               src_ldts=metadata_dict["src_ldts"],
                               src_source=metadata_dict["src_source"],
                               source_model=metadata_dict["source_model"]) }}
        ```

    === "Auto end-dating"

        ```jinja
        {{ config(meta={'is_auto_end_dating': true}) }}

        {%- set yaml_metadata -%}
        source_model: stg_orders
        src_pk: CUSTOMER_ORDER_HK
        src_dfk: 
          - ORDER_HK
        src_sfk: CUSTOMER_HK
        src_start_date: START_DATE
        src_end_date: END_DATE
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.eff_sat(src_pk=metadata_dict["src_pk"],
                               src_dfk=metadata_dict["src_dfk"],
                               src_sfk=metadata_dict["src_sfk"],
                               src_start_date=metadata_dict["src_start_date"],
                               src_end_date=metadata_dict["src_end_date"],
                               src_eff=metadata_dict["src_eff"],
                               src_ldts=metadata_dict["src_ldts"],
                               src_source=metadata_dict["src_source"],
                               source_model=metadata_dict["source_model"]) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_orders
        src_pk: CUSTOMER_ORDER_HK
        src_dfk: 
          - ORDER_HK
        src_sfk: CUSTOMER_HK
        src_extra_columns:
          - TENANT_ID
        src_start_date: START_DATE
        src_end_date: END_DATE
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.eff_sat(src_pk=metadata_dict["src_pk"],
                               src_dfk=metadata_dict["src_dfk"],
                               src_sfk=metadata_dict["src_sfk"],
                               src_extra_columns=metadata_dict["src_extra_columns"],
                               src_start_date=metadata_dict["src_start_date"],
                               src_end_date=metadata_dict["src_end_date"],
                               src_eff=metadata_dict["src_eff"],
                               src_ldts=metadata_dict["src_ldts"],
                               src_source=metadata_dict["src_source"],
                               source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Standard"

        ```jinja
        {%- set source_model = "stg_orders" -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_dfk = ["ORDER_HK"] -%}
        {%- set src_sfk = "CUSTOMER_HK" -%}
        {%- set src_start_date = "START_DATE" -%}
        {%- set src_end_date = "END_DATE" -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                               src_start_date=src_start_date, src_end_date=src_end_date, 
                               src_eff=src_eff, src_ldts=src_ldts, src_source=src_source, 
                               source_model=source_model) }}
        ```

    === "Auto end-dating"

        ```jinja
        {{ config(meta={'is_auto_end_dating': true}) }}

        {%- set source_model = "stg_orders" -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_dfk = ["ORDER_HK"] -%}
        {%- set src_sfk = "CUSTOMER_HK" -%}
        {%- set src_start_date = "START_DATE" -%}
        {%- set src_end_date = "END_DATE" -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                               src_start_date=src_start_date, src_end_date=src_end_date, 
                               src_eff=src_eff, src_ldts=src_ldts, src_source=src_source, 
                               source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_orders" -%}
        {%- set src_pk = "CUSTOMER_ORDER_HK" -%}
        {%- set src_dfk = ["ORDER_HK"] -%}
        {%- set src_sfk = "CUSTOMER_HK" -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_start_date = "START_DATE" -%}
        {%- set src_end_date = "END_DATE" -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.eff_sat(src_pk=src_pk, src_dfk=src_dfk, src_sfk=src_sfk,
                               src_extra_columns=src_extra_columns,
                               src_start_date=src_start_date, src_end_date=src_end_date, 
                               src_eff=src_eff, src_ldts=src_ldts, src_source=src_source, 
                               source_model=source_model) }}
        ```

`is_auto_end_dating` is a model config and is off by default. When enabled, the Effectivity Satellite closes the
previous relationship for a driving key when a new one arrives. It can also be set at config level as
`{{ config(is_auto_end_dating=true) }}`; the `meta` form shown above also works on dbt Fusion.
[Read more](macros/index.md#auto-end-dating)

___

### Multi-Active Satellites (MAS)

#### Parameters

[ma_sat macro parameters](macros/index.md#ma_sat)

#### Metadata

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_cdk: 
          - CUSTOMER_PHONE
        src_hashdiff: CUSTOMER_PHONE_HASHDIFF
        src_payload:
          - CUSTOMER_NAME
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.ma_sat(src_pk=metadata_dict["src_pk"],
                              src_cdk=metadata_dict["src_cdk"],
                              src_hashdiff=metadata_dict["src_hashdiff"],
                              src_payload=metadata_dict["src_payload"],
                              src_eff=metadata_dict["src_eff"],
                              src_ldts=metadata_dict["src_ldts"],
                              src_source=metadata_dict["src_source"],
                              source_model=metadata_dict["source_model"]) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_cdk: 
          - CUSTOMER_PHONE
        src_hashdiff: CUSTOMER_PHONE_HASHDIFF
        src_payload:
          - CUSTOMER_NAME
        src_extra_columns:
          - TENANT_ID
        src_eff: EFFECTIVE_FROM
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
        
        {{ automate_dv.ma_sat(src_pk=metadata_dict["src_pk"],
                              src_cdk=metadata_dict["src_cdk"],
                              src_hashdiff=metadata_dict["src_hashdiff"],
                              src_payload=metadata_dict["src_payload"],
                              src_extra_columns=metadata_dict["src_extra_columns"],
                              src_eff=metadata_dict["src_eff"],
                              src_ldts=metadata_dict["src_ldts"],
                              src_source=metadata_dict["src_source"],
                              source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Standard"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_cdk = ["CUSTOMER_PHONE"] -%}
        {%- set src_hashdiff = "CUSTOMER_PHONE_HASHDIFF" -%}
        {%- set src_payload = ["CUSTOMER_NAME"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.ma_sat(src_pk=src_pk, src_cdk=src_cdk, src_hashdiff=src_hashdiff, 
                              src_payload=src_payload, src_eff=src_eff, src_ldts=src_ldts, 
                              src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_cdk = ["CUSTOMER_PHONE"] -%}
        {%- set src_hashdiff = "CUSTOMER_PHONE_HASHDIFF" -%}
        {%- set src_payload = ["CUSTOMER_NAME"] -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_eff = "EFFECTIVE_FROM" -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.ma_sat(src_pk=src_pk, src_cdk=src_cdk, src_hashdiff=src_hashdiff, 
                              src_payload=src_payload, src_extra_columns=src_extra_columns,
                              src_eff=src_eff, src_ldts=src_ldts, src_source=src_source,
                              source_model=source_model) }}
        ```

`src_eff` is optional for Multi-Active Satellites. When provided, it is selected into the Satellite.

___

### Extended Tracking Satellites (XTS)

#### Parameters

[xts macro parameters](macros/index.md#xts)

#### Metadata

=== "Per-model - YAML strings"

    === "Tracking a single satellite"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_satellite:
          SAT_CUSTOMER_DETAILS:
            sat_name:
              SATELLITE_NAME: SATELLITE_NAME_1
            hashdiff:                
              HASHDIFF: CUSTOMER_HASHDIFF
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
    
        {% set source_model = metadata_dict["source_model"] %}
        {% set src_pk = metadata_dict["src_pk"] %}
        {% set src_ldts = metadata_dict["src_ldts"] %}
        {% set src_satellite = metadata_dict["src_satellite"] %}
        {% set src_source = metadata_dict["src_source"] %}
    
        {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Tracking multiple satellites"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_satellite:
          SAT_CUSTOMER_DETAILS: 
            sat_name:
              SATELLITE_NAME: SATELLITE_NAME_1
            hashdiff:
              HASHDIFF: CUSTOMER_HASHDIFF
          SAT_CUSTOMER_LOGIN: 
            sat_name:
              SATELLITE_NAME: SATELLITE_NAME_2
            hashdiff:
              HASHDIFF: CUSTOMER_LOGIN_HASHDIFF
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
    
        {% set source_model = metadata_dict["source_model"] %}
        {% set src_pk = metadata_dict["src_pk"] %}
        {% set src_ldts = metadata_dict["src_ldts"] %}
        {% set src_satellite = metadata_dict["src_satellite"] %}
        {% set src_source = metadata_dict["src_source"] %}
    
        {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: stg_customer
        src_pk: CUSTOMER_HK
        src_satellite:
          SAT_CUSTOMER_DETAILS:
            sat_name:
              SATELLITE_NAME: SATELLITE_NAME_1
            hashdiff:                
              HASHDIFF: CUSTOMER_HASHDIFF
        src_extra_columns:
          - TENANT_ID
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}
    
        {{ automate_dv.xts(src_pk=metadata_dict["src_pk"],
                           src_satellite=metadata_dict["src_satellite"],
                           src_extra_columns=metadata_dict["src_extra_columns"],
                           src_ldts=metadata_dict["src_ldts"],
                           src_source=metadata_dict["src_source"],
                           source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Tracking a single satellite"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_satellite = {"SAT_CUSTOMER_DETAILS": {
                                   "sat_name": {"SATELLITE_NAME": "SATELLITE_NAME_1"},
                                   "hashdiff": {"HASHDIFF": "CUSTOMER_HASHDIFF"}
                                }} -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Tracking multiple satellites"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_satellite = {"SAT_CUSTOMER_DETAILS": {
                                   "sat_name": {"SATELLITE_NAME": "SATELLITE_NAME_1"}, 
                                   "hashdiff": {"HASHDIFF": "CUSTOMER_HASHDIFF"}
                                 },
                                 "SAT_CUSTOMER_LOGIN": {
                                   "sat_name": {"SATELLITE_NAME": "SATELLITE_NAME_2"},
                                   "hashdiff": {"HASHDIFF": "CUSTOMER_LOGIN_HASHDIFF"}
                                }} -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

    === "Extra columns"

        ```jinja
        {%- set source_model = "stg_customer" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_satellite = {"SAT_CUSTOMER_DETAILS": {
                                   "sat_name": {"SATELLITE_NAME": "SATELLITE_NAME_1"},
                                   "hashdiff": {"HASHDIFF": "CUSTOMER_HASHDIFF"}
                                }} -%}
        {%- set src_extra_columns = ["TENANT_ID"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.xts(src_pk=src_pk, src_satellite=src_satellite,
                           src_extra_columns=src_extra_columns, src_ldts=src_ldts,
                           src_source=src_source, source_model=source_model) }}
        ```

#### Understanding the `src_satellite` parameter

The `src_satellite` parameter provides the means to define the satellites which the XTS tracks.

The mapping matches columns in the stage layer (using the `stage` macro) to the `SATELLITE_NAME` and `HASHDIFF` columns in the XTS.

```
...
"sat_name": {"SATELLITE_NAME": "SATELLITE_NAME_1"}
...
```

In the above example we expect a `SATELLITE_NAME_1` column in the Stage, defined as follows:

```
...
derived_columns:
    SATELLITE_NAME_1: "!SAT_CUSTOMER_DETAILS"
...
```

This works exactly the same way for the `HASHDIFF` column, as defined by:

```
...
"hashdiff": {"HASHDIFF": "CUSTOMER_LOGIN_HASHDIFF"}
...
```

For example, the 'Tracking multiple satellites' metadata examples above would produce the XTS in the table below, given
the following derived columns:

```
...
derived_columns:
    SATELLITE_NAME_1: "!SAT_CUSTOMER_DETAILS"
    SATELLITE_NAME_2: "!SAT_CUSTOMER_LOGIN"
...
```

| CUSTOMER_HK | HASHDIFF | SATELLITE_NAME       | LOAD_DATETIME | RECORD_SOURCE |
|-------------|----------|----------------------|---------------|---------------|
| B8C37E...   | 3C598... | SAT_CUSTOMER_DETAILS | 1993-01-01    | RAW_CUSTOMER  |
| .           | .        | .                    | .             | .             |
| .           | .        | .                    | .             | .             |
| B8C37E...   | 6C958... | SAT_CUSTOMER_LOGIN   | 1993-01-01    | RAW_CUSTOMER  |

___

### Point-In-Time (PIT) Tables

!!! warning "Deprecated since v0.11.0"
    The `pit()` macro is deprecated. It still works, but it needs significant usability and performance improvements
    and a design overhaul. A reworked PIT is coming soon: we are working on it.
    [Read more](macros/index.md#pit)

#### Parameters

[pit macro parameters](macros/index.md#pit)

#### Metadata

!!! note
    PIT metadata is made up of nested mappings, which are hard to read as Jinja dict literals, so only the YAML strings
    approach is shown.

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: hub_customer
        src_pk: CUSTOMER_HK
        as_of_dates_table: as_of_date
        satellites: 
          sat_customer_details:
            pk:
              PK: CUSTOMER_HK
            ldts:
              LDTS: LOAD_DATETIME
          sat_customer_login:
            pk:
              PK: CUSTOMER_HK
            ldts:
              LDTS: LOAD_DATETIME
          sat_customer_profile:
            pk:
              PK: CUSTOMER_HK
            ldts:
              LDTS: LOAD_DATETIME
        stage_tables_ldts:
          stg_customer: LOAD_DATETIME
          stg_customer_login: LOAD_DATETIME
          stg_customer_profile: LOAD_DATETIME
        src_ldts: LOAD_DATETIME
        {%- endset -%}
        
        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.pit(source_model=metadata_dict["source_model"], 
                           src_pk=metadata_dict["src_pk"],
                           as_of_dates_table=metadata_dict["as_of_dates_table"],
                           satellites=metadata_dict["satellites"],
                           stage_tables_ldts=metadata_dict["stage_tables_ldts"],
                           src_ldts=metadata_dict["src_ldts"]) }}
        ```

The keys under `satellites` and `stage_tables_ldts` are model names, so they must match your model names exactly.

`src_extra_columns` is not yet supported for PITs: if you provide it, it is ignored and a warning is logged.

___

### Bridge tables

!!! warning "Deprecated since v0.11.0"
    The `bridge()` macro is deprecated. It still works, but it needs significant usability and performance improvements
    and a design overhaul. A reworked Bridge is coming soon: we are working on it.
    [Read more](macros/index.md#bridge)

#### Parameters

[bridge macro parameters](macros/index.md#bridge)

#### Metadata

!!! note
    Bridge metadata is made up of nested mappings, which are hard to read as Jinja dict literals, so only the YAML strings
    approach is shown.

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {%- set yaml_metadata -%}
        source_model: hub_customer
        src_pk: CUSTOMER_HK
        src_ldts: LOAD_DATETIME
        as_of_dates_table: as_of_date
        bridge_walk:
          CUSTOMER_ORDER:
            bridge_link_pk: LINK_CUSTOMER_ORDER_HK
            bridge_end_date: EFF_SAT_CUSTOMER_ORDER_ENDDATE
            bridge_load_date: EFF_SAT_CUSTOMER_ORDER_LOADDATE
            link_table: link_customer_order
            link_pk: CUSTOMER_ORDER_HK
            link_fk1: CUSTOMER_HK
            link_fk2: ORDER_HK
            eff_sat_table: eff_sat_customer_order
            eff_sat_pk: CUSTOMER_ORDER_HK
            eff_sat_end_date: END_DATE
            eff_sat_load_date: LOAD_DATETIME
          ORDER_PRODUCT:
            bridge_link_pk: LINK_ORDER_PRODUCT_HK
            bridge_end_date: EFF_SAT_ORDER_PRODUCT_ENDDATE
            bridge_load_date: EFF_SAT_ORDER_PRODUCT_LOADDATE
            link_table: link_order_product
            link_pk: ORDER_PRODUCT_HK
            link_fk1: ORDER_HK
            link_fk2: PRODUCT_HK
            eff_sat_table: eff_sat_order_product
            eff_sat_pk: ORDER_PRODUCT_HK
            eff_sat_end_date: END_DATE
            eff_sat_load_date: LOAD_DATETIME
        stage_tables_ldts:
          stg_orders: LOAD_DATETIME
          stg_order_product: LOAD_DATETIME
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}   

        {{ automate_dv.bridge(source_model=metadata_dict["source_model"], 
                              src_pk=metadata_dict["src_pk"],
                              src_ldts=metadata_dict["src_ldts"],
                              bridge_walk=metadata_dict["bridge_walk"],
                              as_of_dates_table=metadata_dict["as_of_dates_table"],
                              stage_tables_ldts=metadata_dict["stage_tables_ldts"]) }}
        ```

The `link_table`, `eff_sat_table` and `stage_tables_ldts` keys are model names, so they must match your model names
exactly.

`src_extra_columns` is not yet supported for Bridges: if you provide it, it is ignored and a warning is logged.

___

### Reference Tables

#### Parameters

[ref_table macro parameters](macros/index.md#ref_table)

#### Metadata

=== "Per-model - YAML strings"

    === "Without Record Source and Load Date/Timestamp"

        ```jinja
        {{ config(materialized='incremental') }}

        {%- set yaml_metadata -%}
        source_model: stg_airports
        src_pk: CODE
        src_extra_columns:
          - NAME
          - COMMENTS
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.ref_table(src_pk=metadata_dict["src_pk"],
                                 src_extra_columns=metadata_dict["src_extra_columns"],
                                 source_model=metadata_dict["source_model"]) }}
        ```

    === "With Record Source and Load Date/Timestamp"

        ```jinja
        {{ config(materialized='incremental') }}

        {%- set yaml_metadata -%}
        source_model: stg_airports
        src_pk: CODE
        src_extra_columns:
          - NAME
          - COMMENTS
        src_ldts: LOAD_DATETIME
        src_source: RECORD_SOURCE
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.ref_table(src_pk=metadata_dict["src_pk"],
                                 src_extra_columns=metadata_dict["src_extra_columns"],
                                 src_ldts=metadata_dict["src_ldts"],
                                 src_source=metadata_dict["src_source"],
                                 source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Without Record Source and Load Date/Timestamp"

        ```jinja
        {{ config(materialized='incremental') }}
                                                         
        {%- set source_model = "stg_airports" -%}
        {%- set src_pk = "CODE" -%}
        {%- set src_extra_columns = ["NAME", "COMMENTS"] -%}
        
        {{ automate_dv.ref_table(src_pk=src_pk, 
                                 src_extra_columns=src_extra_columns,
                                 source_model=source_model) }}
        ```

    === "With Record Source and Load Date/Timestamp"

        ```jinja
        {{ config(materialized='incremental') }}
                                                         
        {%- set source_model = "stg_airports" -%}
        {%- set src_pk = "CODE" -%}
        {%- set src_extra_columns = ["NAME", "COMMENTS"] -%}
        {%- set src_ldts = "LOAD_DATETIME" -%}
        {%- set src_source = "RECORD_SOURCE" -%}
        
        {{ automate_dv.ref_table(src_pk=src_pk, 
                                 src_extra_columns=src_extra_columns,
                                 src_ldts=src_ldts, src_source=src_source,
                                 source_model=source_model) }}
        ```

___

### Latest Satellites

!!! note "Snowflake only"
    `lat_sat()` is currently available on Snowflake only. Other platforms will follow in a future release.

#### Parameters

[lat_sat macro parameters](macros/index.md#lat_sat)

#### Metadata

=== "Per-model - YAML strings"

    === "Standard"

        ```jinja
        {{ config(materialized='view') }}

        {%- set yaml_metadata -%}
        source_model: sat_customer_details
        src_pk: CUSTOMER_HK
        src_latest: EFFECTIVE_FROM
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.lat_sat(src_pk=metadata_dict["src_pk"],
                               src_latest=metadata_dict["src_latest"],
                               source_model=metadata_dict["source_model"]) }}
        ```

    === "Using Load Datetime"

        ```jinja
        {{ config(materialized='view') }}

        {%- set yaml_metadata -%}
        source_model: sat_customer_details
        src_pk: CUSTOMER_HK
        src_latest: LOAD_DATETIME
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.lat_sat(src_pk=metadata_dict["src_pk"],
                               src_latest=metadata_dict["src_latest"],
                               source_model=metadata_dict["source_model"]) }}
        ```

    === "Composite Primary Key"

        ```jinja
        {{ config(materialized='view') }}

        {%- set yaml_metadata -%}
        source_model: sat_customer_order_details
        src_pk:
          - CUSTOMER_HK
          - ORDER_HK
        src_latest: EFFECTIVE_FROM
        {%- endset -%}

        {% set metadata_dict = fromyaml(yaml_metadata) %}

        {{ automate_dv.lat_sat(src_pk=metadata_dict["src_pk"],
                               src_latest=metadata_dict["src_latest"],
                               source_model=metadata_dict["source_model"]) }}
        ```

=== "Per-model - Variables"

    === "Standard"

        ```jinja
        {{ config(materialized='view') }}

        {%- set source_model = "sat_customer_details" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_latest = "EFFECTIVE_FROM" -%}

        {{ automate_dv.lat_sat(src_pk=src_pk, src_latest=src_latest,
                               source_model=source_model) }}
        ```

    === "Using Load Datetime"

        ```jinja
        {{ config(materialized='view') }}

        {%- set source_model = "sat_customer_details" -%}
        {%- set src_pk = "CUSTOMER_HK" -%}
        {%- set src_latest = "LOAD_DATETIME" -%}

        {{ automate_dv.lat_sat(src_pk=src_pk, src_latest=src_latest,
                               source_model=source_model) }}
        ```

    === "Composite Primary Key"

        ```jinja
        {{ config(materialized='view') }}

        {%- set source_model = "sat_customer_order_details" -%}
        {%- set src_pk = ["CUSTOMER_HK", "ORDER_HK"] -%}
        {%- set src_latest = "EFFECTIVE_FROM" -%}

        {{ automate_dv.lat_sat(src_pk=src_pk, src_latest=src_latest,
                               source_model=source_model) }}
        ```

___

### Managing metadata at scale

A Data Vault grows quickly: every new source adds stages, Hubs, Links and Satellites, and each model carries its own
metadata. Keeping the metadata in the model itself, as shown on this page, keeps each model readable and self-contained,
but on its own it does not stop the same names being written slightly differently across hundreds of files.
The practices below help keep metadata consistent as a project grows.

#### Agree naming conventions first

Decide how hash keys, hashdiffs and models are named before building many models, and write the conventions down.
For example, every hash key could be `<ENTITY>_HK` and every hashdiff `<ENTITY>_HASHDIFF`, and models could be named
`stg_<entity>`, `hub_<entity>`, `link_<entity>_<entity>` and `sat_<entity>_<subject>`. Predictable names make metadata
easier to write, review and search, and mistakes easier to spot.

#### Keep one source of truth

Hash keys and hashdiffs are defined once, in the stage, and then referenced by name in every Hub, Link and Satellite
built from it. Treat the stage as the source of truth for those names, and change them there first.

For larger projects, consider generating model files from a single metadata source, such as a set of YAML files or a
table describing your sources and entities, using a script or templates. Generated models stay consistent with each
other, and adding a new source becomes a change to the metadata rather than a set of hand-written files.

#### Review metadata like code

Metadata lives in your dbt project, so it is version controlled with everything else. Review metadata changes in pull
requests, and pay particular attention to changes to hash key and hashdiff definitions: changing them changes the
hash values, which affects data that has already been loaded.

#### Test the results

AutomateDV raises an error when a required parameter is missing, but it cannot tell whether a column name is the one
you meant. Add dbt tests to catch mistakes early, for example `not_null` and `unique` tests on Hub and Link keys, and
`relationships` tests from Satellites and Links to their parent Hubs.

#### Use model configs for flags

Options such as `apply_source_filter` and `is_auto_end_dating` are model configs rather than macro parameters. You can
set them in the model, as shown in the examples above, or for many models at once in `dbt_project.yml` or a
properties file. Use the `meta` form if you need to support dbt Fusion.
