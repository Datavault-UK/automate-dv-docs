!!! info
    This walk-through intends to give you a detailed understanding of the Data Vault 2.0 
    concepts which AutomateDV supports, and how to use AutomateDV to create a Data Vault 2.0 Data Warehouse.
    If you're looking get started quickly with sample data in the cloud, take a look at 
    our [worked example](../worked_example/index.md).

In this section we teach you how to use AutomateDV, by example, explaining the use of macros and the
different components of the Data Vault in detail.

We will:

- process a raw staging layer.
- create a raw vault

## Pre-requisites 

1. Some prior knowledge of Data Vault 2.0 architecture. 
Read more: [AutomateDV pre-requisite knowledge](../index.md#pre-requisites)

2. We assume you already have a raw staging layer, PSA or Data Lake.

3. You should read our [best practices](../best_practises/index.md) guidance.

## Installation 

### dbt

AutomateDV is a dbt package, so you'll need a working dbt project first.

- [Install dbt](https://docs.getdbt.com/docs/core/installation-overview) along with the adapter for your platform.
- [Connect dbt to your platform](https://docs.getdbt.com/docs/core/connect-data-platform/about-core-connections) by setting up a profile.

!!! warning "dbt version"
    AutomateDV v0.12.0 requires dbt **1.9.0 or later**. The package checks this when dbt runs, and older versions
    will fail with an error. See [dbt Compatibility](../versions.md) for older AutomateDV versions.

!!! note "dbt Fusion"
    Some AutomateDV configuration options can be set at config level or at meta level. The meta level 
    (inside a `meta` dictionary under `config()`) works with both dbt Core and dbt Fusion, so prefer it if you use Fusion. 
    Where this applies, the tutorials link to examples of both.

### AutomateDV

Add AutomateDV to the `packages.yml` file in the root of your dbt project (create the file if it doesn't exist yet):

=== "packages.yml"

    ```yaml
    packages:
      - package: Datavault-UK/automate_dv
        version: [">=0.12.0", "<0.13.0"]
    ```

Then install it:

`dbt deps`

This also installs [dbt_utils](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/), which AutomateDV depends on.

!!! tip
    The latest version and installation instructions are always available on [dbt Hub](https://hub.getdbt.com/datavault-uk/automate_dv/latest/).

### Configuring your project

You don't need any configuration to get started: every option has a sensible default. 
Global options (such as the hashing algorithm) are set as `vars` in your `dbt_project.yml`. 
[Read more](../macros/index.md#global-variables) about them when you need them.

## The example data

The tutorials build on each other. Each one uses the models created in the tutorials before it, so we recommend 
following them in order.

Our example is a raw feed of customer orders called `raw_orders`. 
Each row is one order, and holds the order ID, the ID and details of the customer who placed it, and the order date.

| Tutorial                                                 | Model(s) we create           |
|----------------------------------------------------------|------------------------------|
| [Staging](tut_staging.md)                                | `stg_orders`               |
| [Hubs](tut_hubs.md)                                      | `hub_customer`               |
| [Links](tut_links.md)                                    | `link_customer_order`        |
| [Non-Historized Links](tut_nh_links.md)                  | `nh_link_transaction`        |
| [Satellites](tut_satellites.md)                          | `sat_customer_details`       |
| [Effectivity Satellites](tut_eff_satellites.md)          | `eff_sat_customer_order`     |
| [Multi-Active Satellites](tut_multi_active_satellites.md)| `ma_sat_customer_detail`     |
| [Extended Tracking Satellites](tut_xts.md)               | `xts_customer`               |
| [As of Date Tables](tut_as_of_date.md)                   | `as_of_date`                 |
| [Point In Time (PIT) tables](tut_point_in_time.md)       | `pit_customer`               |
| [Bridge Tables](tut_bridges.md)                          | `bridge_customer_order`      |
| [Reference Tables](tut_ref_tables.md)                    | `ref_airports`               |

!!! note
    A few tutorials need data our orders feed doesn't have, such as transactions or airport codes. 
    Where this is the case, the tutorial says so and shows the extra stage it uses.

--8<-- "includes/abbreviations.md"
