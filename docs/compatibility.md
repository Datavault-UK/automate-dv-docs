# Compatibility

## dbt versions

This section shows which versions of AutomateDV and dbt have been tested together.

Other versions of dbt may be compatible with the specified AutomateDV version, however there may be unpredictable
results. Please take care!

Only the last 10 versions of AutomateDV will be shown below.

### Version matrix

| AutomateDV version                                                 | dbt version(s)  | Advice                                                                |
|--------------------------------------------------------------------|-----------------|-----------------------------------------------------------------------|
| [v0.12.0](https://hub.getdbt.com/Datavault-UK/automate_dv/0.12.0/) | >=1.9.x, <3.0.0 | Use latest dbt 1.12.x version.                                        |
| [v0.11.5](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.5/) | >=1.9.x, <3.0.0 | Use latest dbt 1.10.x version. Improved dbt Fusion support! ***       |
| [v0.11.4](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.4/) | >=1.9.x, <3.0.0 | Use latest dbt 1.10.x version. Now dbt Fusion compatible! ***         |
| [v0.11.3](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.3/) | >=1.4.0, <2.0.0 | Use latest dbt 1.9.x version.***                                      |
| [v0.11.2](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.2/) | >=1.4.0, <2.0.0 | Use latest dbt 1.9.x version.***                                      |
| [v0.11.1](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.1/) | >=1.4.0, <2.0.0 | AVOID THIS VERSION - A Hotfix for this version is provided in v0.11.2 |
| [v0.11.0](https://hub.getdbt.com/Datavault-UK/automate_dv/0.11.0/) | >=1.4.0, <2.0.0 | Use latest dbt 1.8.x version.***                                      |
| [v0.10.2](https://hub.getdbt.com/Datavault-UK/automate_dv/0.10.2/) | >=1.4.0, <2.0.0 | Use latest dbt 1.7.x version.                                         |
| [v0.10.1](https://hub.getdbt.com/Datavault-UK/automate_dv/0.10.1/) | >=1.4.0, <2.0.0 | Use latest dbt 1.4.x version.                                         |
| [v0.10.0](https://hub.getdbt.com/Datavault-UK/automate_dv/0.10.0/) | >=1.4.0, <2.0.0 | Use latest dbt 1.4.x version.                                         |

### A note on dbt Fusion support

dbt Fusion is a new offering from dbt which rebuilds dbt from the ground up with Rust, adding performance enhancements 
and opening up opportunities for new capabilities. 

AutomateDV now supports dbt fusion officially as of v0.11.4, though v0.11.3 had some initial changes to pave the way 
for full support. dbt Fusion is continually changing, and we will endeavour to support it moving forward.

If you have any issues with dbt Fusion compatibility, or indeed any AutomateDV functionality, please feel free to [open 
an issue on GitHub](https://github.com/Datavault-UK/automate-dv/issues). Thank you!


### Notes

\*\*\*For Microsoft SQL Server, use AutomateDV v0.12.0 or later.

## Platform support

The table below indicates which macros and templates are officially available for each platform.

AutomateDV is primarily developed on Snowflake, and we release support for other platforms as and when possible.
Most of the time this will be at the same time as the Snowflake release unless it is snowflake-only functionality
with no equivalent in another platform.

Thanks for your patience and continued support!

| Macro/Template | Snowflake                                     | Google BigQuery                               | MS SQL Server                                 | Databricks                                    | Postgres                                      | Redshift**                                        |
|----------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------------------|---------------------------------------------------|
| ref_table      | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| lat_sat        | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } | :fontawesome-solid-circle-minus:{ .not-required } | :fontawesome-solid-circle-minus:{ .not-required } | :fontawesome-solid-circle-minus:{ .not-required } | :fontawesome-solid-circle-minus:{ .not-required } |
| hash           | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| stage          | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| hub            | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| link           | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| sat            | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| nh_link        | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| eff_sat        | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| ma_sat         | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| xts            | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| pit            | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |
| bridge         | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-check:{ .required } | :fontawesome-solid-circle-minus:{ .not-required } |

!!! note "**"
    These platforms are either planned or actively being worked on by the community and/or internal AutomateDV team.
    See the issues below for more information:

    - [Redshift](https://github.com/Datavault-UK/automate-dv/issues/86)
