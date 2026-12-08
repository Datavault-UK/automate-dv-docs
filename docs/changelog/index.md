# Changelog (Stable)

All stable and notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

!!! note
    To view documentation for a specific version, please click the 'docs' badges under the specific changelog entry.

[View Beta Releases](beta.md){ .md-button .md-button--primary }
[View Archived Releases](archived.md){ .md-button .md-button--primary }

---

# [v0.12.0] - 2026-12-08
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.12.0)](https://automate-dv.readthedocs.io/en/v0.12.0/?badge=v0.12.0)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.9.x%20%3C=3.0.0-orange?logo=dbt)

v0.12.0 is the first of a series of releases we have lined up. It brings a new Latest Satellite macro, one of our
most-requested options (separate casing for hashdiffs), a round of Ghost Record fixes, and support for the latest dbt
versions. We know there are a good number of open issues and pull requests, and we'll be working through them over the
coming releases. Thank you for raising them! There's plenty more in the pipeline, starting with Latest Satellites on
more platforms, so please keep the [issues and ideas](https://github.com/Datavault-UK/automate-dv/issues) coming.
Happy Data Vaulting! :smile:

!!! warning "Upgrading? Action required for Ghost Records on Postgres, and on Databricks with native hashes"
    Ghost Record hash keys and hashdiffs are now zero bytes on these platforms, so each Satellite gets a new
    Ghost Record on its next load. Delete the old one: see the [migration guide](../migration_guides.md#migrating-from-0115-to-0120).

👍 Tested on dbt 1.12.x (dbt-core 1.12.7), with dbt-snowflake 1.12, dbt-databricks 1.13, dbt-bigquery 1.12, dbt-postgres 1.11 and dbt-sqlserver 1.12.

## New

### Latest Satellites (Snowflake)

- A new `lat_sat()` macro builds a Latest Satellite: one record per key from an existing Satellite, the most recent by the column given as `src_latest`. We recommend materialising it as a `view`. [Read more](../macros/index.md#lat_sat)  
  _Snowflake only for now. Other platforms will follow in a future release._

### All Platforms

- [#247](https://github.com/Datavault-UK/automate-dv/issues/247) Hashdiffs can now be case-sensitive while hash keys stay upper-cased, with the new `hashdiff_content_casing` global variable. [Read more](../macros/index.md#hashdiff_content_casing-1)  
  _It defaults to the value of `hash_content_casing`, so your existing hashdiffs don't change._

## Improved

### All Platforms

- AutomateDV now requires dbt 1.9 or later, and dbt will refuse to run it on older versions. Our documented minimum has been dbt 1.9 since v0.11.4, but the package didn't enforce it until now.

### Ghost Records

- Clearer errors when a Satellite's source model is missing its key, hashdiff, load date or record source columns, or is ephemeral. `dbt compile`, `docs generate` and `parse` now log a warning instead of failing. [Read more](../macros/index.md#source-model-requirements)
- The relation that Ghost Record column types are read from can now be overridden (`ghost_record_source_relation`), e.g. in dbt unit tests or when using `--defer`. [Read more](../macros/index.md#ghost-records-in-dbt-unit-tests)

### Google BigQuery

- The string-hash Ghost Record warning is clearer (`STRING` is still the default; native `BYTES` hashes are recommended) and is only logged when a model is built, not repeatedly during `dbt test`.

### Microsoft SQL Server

- SQL Server is supported and tested again on current dbt versions: v0.12.0 is tested on dbt 1.12 with dbt-sqlserver 1.12, on every macro it supports. Since v0.11.1 it had been untested on dbt 1.9 and later.  
  _`vault_insert_by_period` and `vault_insert_by_rank` are still disabled on SQL Server._

## Fixed

!!! note "PITs and Bridges"
    PITs and Bridges have been deprecated since v0.11.0, and a rework of both is planned next. Until then, we're still
    fixing bugs in the current macros for anyone using them, including the PIT fixes below.

### Postgres

- Ghost Record hash keys and hashdiffs are now zero bytes (16 for MD5), as on every other platform, instead of the text `0000...` stored as `BYTEA` (32 bytes). PITs use the same key.  
  :warning: _See the [migration guide](../migration_guides.md#migrating-from-0115-to-0120) if you use Ghost Records._

### Databricks

- With `enable_native_hashes`, Ghost Record hash keys and hashdiffs are now zero bytes instead of the text `0000...` cast to `BINARY`.  
  :warning: _See the [migration guide](../migration_guides.md#migrating-from-0115-to-0120) if you use Ghost Records with native hashes._
- PITs with `enable_native_hashes` produced invalid SQL on incremental runs. They now build.

### Google BigQuery

- PITs with `enable_native_hashes` produced invalid SQL on incremental runs, and gave gaps a hash key of the text `FROM_HEX(000...)` instead of zero bytes. They now build with the correct zero key.

### Microsoft SQL Server

- PITs failed to build with _"Error converting data type varchar to varbinary"_ (shown as _"Null value is eliminated by an aggregate"_). They now build.
- Hashes whose columns are given as a one-item list (e.g. `CUSTOMER_HK: [CUSTOMER_ID]`) failed with _"The concat_ws function requires 3 to 254 arguments"_. They now work, and give the same value as the single-column form.

### All Platforms

- The _"Loading ... from N source(s)"_ message (and its XTS equivalent, _"... and N satellite(s)"_) is now only logged when a model is built (`dbt run`, `build`, `retry`), not during `dbt test`, `compile` or `show`, or once per unit test.

___

# [v0.11.5] - 2026-02-05
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.5)](https://automate-dv.readthedocs.io/en/v0.11.5/?badge=v0.11.5)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.9.x%20%3C=3.0.0-orange?logo=dbt)

## New

- A new `nh_link()` (Non-historized Link) macro is now available. This is an alias of the existing `t_link()` (Transactional Link) macro which will eventually be deprecated - for now the two are interchangeable. This change was made to fall in-line with modern Data Vault 2.0 naming. 

## Fixes

- [#268](https://github.com/Datavault-UK/automate-dv/pull/268) Update dbt fusion compatibility to better handle the dbt meta config due to a loud warning. Thank you to @JordyHeusdensDT for the suggestion and accompanying code
- [#238](https://github.com/Datavault-UK/automate-dv/issues/238) Fixed how Databricks hashes are typed (now `STRING` not `VARCHAR`)  


## Backend

- Changes to many supporting, metadata processing and other backend macros to better fit new dbt Fusion macro linting/syntax recommendations as well as improve maintainability and reduce complexity. 

___

# [v0.11.4] - 2025-12-02
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.4)](https://automate-dv.readthedocs.io/en/v0.11.4/?badge=v0.11.4)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.9.x%20%3C=3.0.0-orange?logo=dbt)

## Improved

### Databricks

- Numerous optimisations on join conditions for Databricks, for the following table macros:
  - `hub()`
  - `sat()`
  - `link()`
  - `t_link()`
  - `ref_table()`
  - `eff_sat()`

### dbt Fusion

- Incremented maximum dbt version compatibility to be <3.0.0 to allow for dbt Fusion users (dbt Fusion is dbt 2.0.0)

---

# [v0.11.3] - 2025-09-16
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.3)](https://automate-dv.readthedocs.io/en/v0.11.3/?badge=v0.11.3)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E%3D1.4%20%3C%3D1.9.x-orange?logo=dbt)

## Fixed

### All Platforms

- Fixed #262: Replaced all usage of `itertools` with equivalent functionality 

## Other

- #263 Add support for dbt Fusion `config` changes. Thank you @b-per from the dbt Team

---

# [v0.11.2] - 2025-03-12
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.2)](https://automate-dv.readthedocs.io/en/v0.11.2/?badge=v0.11.2)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E%3D1.4%20%3C%3D1.9.x-orange?logo=dbt)

## Hot fixes

- Fixed an issue introduced in v0.11.1 which effectively forced the `src_eff` attribute to be required unintentionally [#255](https://github.com/Datavault-UK/automate-dv/issues/255)

---

# [v0.11.1] - 2025-03-06
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.1)](https://automate-dv.readthedocs.io/en/v0.11.1/?badge=v0.11.1)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E%3D1.4%20%3C%3D1.9.x-orange?logo=dbt)

## New

### dbt Versions

👍 Officially tested on dbt v1.9.x 
 **_Note: AutomateDV running with dbt v1.9 is currently untested on MS SQLServer due to compatibility issues. Use at your own risk._**

### All Platforms

- Fixed an edge case where data would be ignored when loading Satellites [#233](https://github.com/Datavault-UK/automate-dv/issues/233)
- Added improved support for out-of-sequence loading by making use of the `src_eff` parameter _**when provided**_ [#253](https://github.com/Datavault-UK/automate-dv/issues/253)

---

# [v0.11.0] - 2024-06-07
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.11.0)](https://automate-dv.readthedocs.io/en/v0.11.0/?badge=v0.11.0)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E%3D1.3%20%3C%3D1.8.x-orange?logo=dbt)

## The 'Jossy' release

This release is dedicated to our friend and colleague at Datavault who recently left the company. Your hard work, dedication, and significant contributions to this release and to AutomateDV over the years have been invaluable. You will always be remembered and greatly missed! Thank you ❤️  

## New

### dbt Versions

👍 Officially tested on dbt 1.8.x _**(on all platforms except MS SQLServer, which does not yet support 1.8.x)**_

### All Platforms

- **QUALIFY Statement Usage**: Improved across all applicable platforms. Previously, the in-line WINDOW + QUALIFY syntax was not used correctly; instead, columns were materialized before applying QUALIFY. This issue has now been resolved, resulting in a noticeable performance improvement.

### Google BigQuery & Databricks

- Native Hashing now available, hashes no longer stored as strings!  [docs](../macros/index.md#hashing-configuration)
   - Hashes now correctly use the `BYTES` type on BigQuery (instead of `STRING`)
   - Hashes now correctly use the `BINARY` type on Databricks (instead of `STRING`)
   
   :fast_forward: Enable this with the new `enable_native_hashes` global variable.  
   _**Note this behaviour is opt-in to avoid forcing a breaking change**_

## Fixed

### All Platforms

- Fix for multi-column `src_pk` fields not working with Ghost Records correctly ([#232](https://github.com/Datavault-UK/automate-dv/issues/232))
- Fixed an issue introduced in 0.10.0 which caused a column not found error during incremental satellite loads ([#227](https://github.com/Datavault-UK/automate-dv/issues/227))
- Fixed an issue where setting `enable_ghost_records` to false resulted in the use of local Ghost Records with incorrect values in PITs ([#196](https://github.com/Datavault-UK/automate-dv/issues/196))
- Fixed an issue where some loading edge-cases would trigger a cartesian JOIN in Effectivity Satellites
- Fixed an edge case for duplicate ghost records during base loads in Satellites

### Databricks 

- Fixed [#219](https://github.com/Datavault-UK/automate-dv/issues/219) as a result of the new Native Hashing functionality described above. 

### Microsoft SQLServer

- Resolved an issue caused by the transition from `CONCAT_WS` to `CONCAT` in v0.9.1 ([#188](https://github.com/Datavault-UK/automate-dv/issues/188))
  - `CONCAT_WS` is now correctly used on Databricks, MS SQLServer, Snowflake, and Postgres. For Google BigQuery, which does not support CONCAT_WS, CONCAT continues to be used.

## Deprecations

### **PITs & Bridges**
We are planning a major overhaul and re-implementation of these macros to address performance issues and ensure compliance with DV 2.0 standards. They are currently not meeting their intended purposes effectively.

### **Custom Materializations** 
In version 0.10.0, we introduced new functionality that replaces the `vault_insert_by_x` materializations (improved satellite loading etc.). These materializations were initially designed to provide an option for rapid iterative development of incremental loading patterns in local environments for development and testing, allowing users to bypass the need for a comprehensive PSA or delta-loading solution. In this release, v0.11.0, we are deprecating the `vault_insert_by_x` materializations to encourage the use of more robust solutions.

___

# [v0.10.2] - 2024-02-27
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.10.2)](https://automate-dv.readthedocs.io/en/v0.10.2/?badge=v0.10.2)
![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E%3D1.3%20%3C%3D1.7.x-orange?logo=dbt)

## New

### dbt Versions

:+1: Officially tested on dbt 1.7.x

### All Platforms

- A new SHA-1 Hashing option is now available for all platforms!* [docs](../best_practises/hashing.md#configuring)

###### *Not available on Postgres due to requiring pgcrypto extension

## Fixed

### All Platforms

- Fixed an issue where the payload-exclusion feature was not enable for payload definitions in Multi-Active Satellites [#217](https://github.com/Datavault-UK/automate-dv/issues/217)
- Fixed an issue where in some cases duplicates would be loaded into Satellites [#221](https://github.com/Datavault-UK/automate-dv/issues/221)

### SQLServer/Postgres

- Fixed multiple SQL code case inconsistencies causing compilation issues in SQLServer ([#211](https://github.com/Datavault-UK/automate-dv/issues/211), [#209](https://github.com/Datavault-UK/automate-dv/issues/209))


## Notes

- dbt SQLServer 1.7.x has caused the `vault_insert_by_x` materialisations provided by AutomateDV to behave inconsistently - both materialisations have been temporarily disabled in SQLServer _**only**_ and will raise an error, and output an error message when used on SQLServer _**only**_.

___

# [v0.10.1] - 2023-08-28
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.10.1)](https://automate-dv.readthedocs.io/en/v0.10.0/?badge=v0.10.0)
[![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.3%20%3C=1.4.x-orange?logo=dbt)](https://dbtvault.readthedocs.io/en/latest/versions/)

## Fixes 

### All Platforms

- Fixed the case where repeating a load would cause duplicates when using the Satellites as released in 0.10.0 (#207)
  - Implemented as a new Behaviour Flag for Satellites `apply_source_filter` 
    - [Read more in loading best practises](../best_practises/loading.md#the-apply_source_filter-config-option)
    - [Read more on sat() macro Behaviour Flags](../macros/index.md#satellite-behaviour-flags)

___

# [v0.10.0] - 2023-08-14
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.10.0)](https://automate-dv.readthedocs.io/en/v0.10.0/?badge=v0.10.0)
[![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.3%20%3C=1.4.x-orange?logo=dbt)](https://dbtvault.readthedocs.io/en/latest/versions/)

## New

### All Platforms

- Reference Tables ([ref_table macro](../macros/index.md#ref_table)) 

    - [Tutorial](../tutorial/tut_ref_tables.md)

## Improved 

### All Platforms

Satellite loading limitations resolved :tada::tada::tada:

- [Migration Guide](../migration_guides.md#migrating-from-097-to-0100) 
- Updated [Loading Guide](../best_practises/loading.md#satellites) 


___

# [v0.9.7] - 2023-07-19
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.7)](https://automate-dv.readthedocs.io/en/v0.9.7/?badge=v0.9.7)
[![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.3%20%3C=1.4.x-orange?logo=dbt)](https://dbtvault.readthedocs.io/en/latest/versions/)

## New

### Databricks and Postgres

**Databricks and Postgres are now fully supported in v0.9.7!**

- Transactional Links ([t_link macro](../macros/index.md#nh_link))
- Effectivity Satellites ([eff_sat macro](../macros/index.md#eff_sat))
- Multi-active Satellites ([ma_sat macro](../macros/index.md#ma_sat))
- Extended Tracking Satellites ([xts macro](../macros/index.md#xts))
- Point in Time tables (PITs) ([pit macro](../macros/index.md#pit))
- Bridges ([bridge macro](../macros/index.md#bridge))

## Fixes

### All platforms

#### Error handling and error messages 

- Cases where escape characters are empty now correctly use the platform default instead.
- Cases where too many iterations (>100,000) would occur for custom vault_insert_by_x materialisations on SQLServer now raise an error.

### Postgres
- Fixed a hashing length bug (#176)

___

# [v0.9.6] - 2023-05-16
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.6)](https://automate-dv.readthedocs.io/en/v0.9.6/?badge=v0.9.6)
[![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.3%20%3C=1.4.x-orange?logo=dbt)](https://dbtvault.readthedocs.io/en/latest/versions/)

## The rebrand update! - dbtvault is now AutomateDV

## Changes

- Macros are now called using `automate_dv` instead of `dbtvault`. e.g. `automate_dv.hub(...)`
- The default `system_record_value` is now `AUTOMATE_DV_SYSTEM` instead of `DBTVAULT_SYSTEM`

___

# [v0.9.5] - 2023-03-22
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.5)](https://automate-dv.readthedocs.io/en/v0.9.5/?badge=v0.9.5)
[![dbt Versions](https://img.shields.io/badge/compatible%20dbt%20versions-%3E=1.3%20%3C=1.4.x-orange?logo=dbt)](https://automate-dv.readthedocs.io/en/latest/versions/)

## Fixes

### All platforms
- Added error handling for when the number of iterations in `vault_insert_by_x` exceeds 100,000 (#175)
- Fixed a regression in PITs where an incorrect join was causing a performance hit and in some cases, incorrect data
- Fixed an issue causing 'LOADING...' log messages to appear when running `dbt docs generate` or `dbt docs serve` 
- Fixed a bug in the `vault_insert_by_period` materialisation affecting executions with 'hour' as the period (#178)

### SQLServer
- Fixed a minor casing issue in the SQLServer `eff_sat` macro (#182)

### Databricks
- Fixed an issue related to #183 but for MD5 hashing in Databricks

___

# [v0.9.4] - 2023-02-16
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.4)](https://automate-dv.readthedocs.io/en/v0.9.4/?badge=v0.9.4)

This is a minor hotfix update. More bug fixes to come soon! :smile: 

## Fixes

- Binary type not defaulting correctly (Snowflake) (#183)

___

# [v0.9.3] - 2023-01-27
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.3)](https://automate-dv.readthedocs.io/en/v0.9.3/?badge=v0.9.3)

## Fixes

- Updated `packages.yml` for compatibility with dbt-utils 1.0.0

## Notes

- Fully tested (and passing) with dbt-utils 1.0.0 and dbt 1.3.2 

## Thank you to our community

Thank you to all those who were being patient for this release. The delay was due to us wanting to release this with a few other bug fixes and new features. This additional content is being released at a later date so that we could get this dbt-utils fix out to our community sooner.

___

# [v0.9.2] - 2022-12-22
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.2)](https://automate-dv.readthedocs.io/en/v0.9.2/?badge=v0.9.2)

## Fixes

- Hotfixes for issues with Ghost Record creation under certain circumstances ([#173](https://github.com/Datavault-UK/automate-dv/issues/173),[#174](https://github.com/Datavault-UK/automate-dv/issues/174))

In other news: Happy Holidays!

___

# [v0.9.1] - 2022-12-16
[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.1)](https://automate-dv.readthedocs.io/en/v0.9.1/?badge=v0.9.1)

## New 

### New Features: 

:star2: Ghost Records -> [docs](../macros/index.md#ghost-record-configuration)

:star2: Hashing Casing config (#123) -> [Docs](../macros/index.md#global-variables)

### dbt Versions

:+1: dbt support updated to 1.3.x

:+1: dbt-utils support updated to 0.9.x (1.0.x will be officially supported shortly)

## Fixes

### Escaping

We have made significant changes to how escaping now works as per #168. We believe this will fix the bugs collected in this master issue.

**_Whilst we have tested this extensively, we cannot yet be 100% this has fixed every edge case. Please bear with us as we collect community feedback. We welcome your feedback on this!_**

Related issues:

- https://github.com/Datavault-UK/automate-dv/issues/168 
- https://github.com/Datavault-UK/automate-dv/issues/159 

### Casing

In addition to the above, we have also done an overhaul of casing in our templates. Users should now not experience any unwanted casing changes. As above, please provide feedback if any issues are found! 

Related issues:

- https://github.com/Datavault-UK/automate-dv/issues/166
- https://github.com/Datavault-UK/automate-dv/issues/163 
- https://github.com/Datavault-UK/automate-dv/issues/157 

### Other

- Fixed a few edge cases where excludes for payload and hashdiffs would not work as expected 

## Behind the scenes

- Major re-factor of Hashing to improve maintainability, readability and extensibility.  **_The functionality remains the same and should not affect users_**

## Docs

- Split best practises into separate pages for ease of navigation and to reduce clutter
- Moved old release notes to a new "archived" releases page

___

# [v0.9.0] - 2022-09-13

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.9.0)](https://automate-dv.readthedocs.io/en/v0.9.0/?badge=v0.9.0)

### New Platform Support

#### Databricks

:sparkles: Staging

:sparkles: Hubs

:sparkles: Links

:sparkles: Satellites

#### Postgres**

:sparkles: Staging

:sparkles: Hubs

:sparkles: Links

:sparkles: Satellites


!!! note
    There are currently limitations on Postgres. [Click here for more details](https://automate-dv.readthedocs.io/en/v0.9.0/macros/#limitations)


### New Features

Introducing:

:star2: Payload column exclusion: Satellite's payload can now be configured to select all columns, except a user-defined
list using an `exclude` configuration (https://github.com/Datavault-UK/automate-dv/issues/128)

:star2: Null Business Key Handling: Now users can provide a configuration in their staging tables to handle NULL keys
elegantly, according to business needs (https://github.com/Datavault-UK/automate-dv/issues/133)

:star2: Extra Columns Parameter: All table macros now provide a `src_extra_columns` parameter which allows users to add
extra columns outside the standard template for business needs.

:star2: More logging: Hubs and Links now provide additional logging about the number of sources they are loading from.
Minor but helpful! This is our first step towards giving our users more information.

### Fixes

:white_check_mark: Fixed an edge case for `vault_insert_by_period` when the staging table and the target table were in
different databases (https://github.com/Datavault-UK/automate-dv/issues/121)

:white_check_mark: Removed the uppercase conversion in the staging
macro (https://github.com/Datavault-UK/automate-dv/issues/122, https://github.com/Datavault-UK/automate-dv/issues/134)

:white_check_mark: Fixed an issue where duplicate records (same hashdiff) would sometimes be loaded into a
Satellite (https://github.com/Datavault-UK/automate-dv/issues/126)

:white_check_mark: Disabled automatic column name escaping in derived columns when using the `stage()` macro. Escaping
can now be configured on a case-by-case basis for each column to escape when they are reserved words
etc. (https://github.com/Datavault-UK/automate-dv/issues/114, https://github.com/Datavault-UK/automate-dv/issues/141)

### Breaking changes

- [Read our 0.83 to 0.9.0 migration guide](https://automate-dv.readthedocs.io/en/latest/migration_guides/#migrating-from-083-to-090)

### Behind the scenes

- Re-factor PIT and Bridge macros to ensure better maintainability and readability

### Docs

- Moved stage configuration details to
  a [new page](https://automate-dv.readthedocs.io/en/latest/macros/stage_macro_configurations)
- Updated packages behind the scenes for security and bug fixes
- Created landing pages for sections, which should make navigation easier, e.g. getting started is now the home page
  when clicking 'Tutorials' in the menu, instead of having to click twice.

### Thanks

[View on GitHub](https://github.com/Datavault-UK/automate-dv/releases/tag/v0.9.0])

___

# [v0.8.3] - 2022-05-10

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.8.3)](https://automate-dv.readthedocs.io/en/v0.8.3/?badge=v0.8.3)

All existing macros are now supported by all platforms!

### New

#### General

- dbt 1.1.x support

#### Google BigQuery and MS SQL Server

- PITs ([pit macro](../macros/index.md#pit))
- Bridges ([bridge macro](../macros/index.md#bridge))

### Fixed

##### Effectivity Satellites

- Fixed an issue affecting auto-end-dating in flip-flop
  situations [eff_sat](../macros/index.md#eff_sat) ([#115](https://github.com/Datavault-UK/automate-dv/issues/115))

##### Staging

- Fixed an issue where hashed columns with lower-case columns provided to an `exclude_columns` config, behaved
  incorrectly ([#110](https://github.com/Datavault-UK/automate-dv/issues/110))

___

# [v0.8.2] - 2022-03-14

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.8.2)](https://automate-dv.readthedocs.io/en/v0.8.2/?badge=v0.8.2)

More Google BigQuery and MS SQL Server support, plus fixes!

### New

#### Google BigQuery and MS SQL Server

- T-Links ([t_link macro](../macros/index.md#nh_link))
- Effectivity Satellites ([eff_sat macro](../macros/index.md#eff_sat))
- Multi-Active Satellites ([ma_sat macro](../macros/index.md#ma_sat))
- Extended Tracking Satellites ([xts macro](../macros/index.md#xts))

See our [Platform support matrix](../platform_support.md) for more details.

### Fixed

- Fixed a bug where `vault_insert_by_period` would give an error during incremental
  loads ([#108](https://github.com/Datavault-UK/automate-dv/issues/108))
- Fixed `vault_insert_by_x` issues for MS SQL Server
- Fixed (increased) datetime precision in `max_datetime` for Google BigQuery

___

# [v0.8.1] - 2022-02-22

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.8.1)](https://automate-dv.readthedocs.io/en/v0.8.1/?badge=v0.8.1)

HOTFIX RELEASE

### Fixed

- Fixed a bug where `vault_insert_by_rank` unintentionally used logic from `vault_insert_by_period` when in full-refresh
  mode or replacing an existing view.

___

# [v0.8.0] - 2022-02-21

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.8.0)](https://automate-dv.readthedocs.io/en/v0.8.0/?badge=v0.8.0)

This is a big release for AutomateDV. It's the first time we are releasing support for new platforms!
Please welcome to the AutomateDV family, Google BigQuery and MS SQL Server!

This is just the start, and we're excited to bring even more platforms (and further support for existing platforms)
to you in the future!

### New

#### Google BigQuery and MS SQL Server

- Hubs (hub macro)
- Links (link macro)
- Satellites (sat macro)

!!! tip "New"
[Platform support matrix](../platform_support.md)

#### All platforms

- Column Escaping ([#28](https://github.com/Datavault-UK/automate-dv/issues/28)
  , [#23](https://github.com/Datavault-UK/automate-dv/issues/23))
  - [Docs](../macros/index.md#escape_char_leftescape_char_right):
  AutomateDV now automatically surrounds all column names with quotes. This is to allow for columns with reserved words,
  spaces, and other oddities.
  The type of quotes is configurable, please refer to the docs linked above.

___

# [v0.7.9] - 2021-12-13

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.9)](https://automate-dv.readthedocs.io/en/v0.7.9/?badge=v0.7.9)

### Dependencies

#### Breaking

- dbt v1.0.0 Support
    - Support for earlier dbt versions (dbt <=0.21.0) removed. This is as a result of the upgrade to dbt v1.0.0.
      [How do I upgrade my project?](https://docs.getdbt.com/docs/guides/migration-guide/upgrading-to-1-0-0)
- Updated to dbt_utils v0.8.0 (for dbt 1.0.0 compatibility)

### New

#### Table structures

- Point in Time tables [Tutorial](../tutorial/tut_point_in_time.md) - [Macro docs](../macros/index.md#pit)
- Bridge tables [Tutorial](../tutorial/tut_bridges.md) - [Macro docs](../macros/index.md#bridge)
- Extended Tracking Satellites (XTS) [Tutorial](../tutorial/tut_xts.md) - [Macro docs](../macros/index.md#xts)

#### Materialisations

- Custom materialisation for PITs [Docs](../materialisations.md#pit_incremental)
- Custom materialisation for Bridges [Docs](../materialisations.md#bridge_incremental)

#### Behind the Scenes

- More test coverage for incremental loading.
- Improved consistency and support for Composite PKs.
- Significantly simplified Multi-Active Satellite (MAS) logic.

### Bug Fixes

- Multi-Active Satellite record duplication under some
  circumstances [#50](https://github.com/Datavault-UK/automate-dv/issues/50)

___

# [v0.7.8] - 2021-10-25

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.8)](https://automate-dv.readthedocs.io/en/v0.7.8/?badge=v0.7.8)

### Dependencies

- dbt 0.21.0 support
- dbt utils package dependency now has a version range (sorry!)

### Fixes

- Effectivity Satellites **with auto-end-dating off** now handle the use case where records may already be end-dated in
  the staging layer,
  as a result of loading data 'manually' end-dated by business rules.

### Features

#### Rank column configurations in stage macro (ranked_columns):

- Provide ASC or DESC for an `order_by` column [Read More](../macros/stage_macro_configurations.md#order-by-direction)
- Configure the ranking to use `DENSE_RANK()`
  or `RANK()` [Read More](../macros/stage_macro_configurations.md#dense-rank)

#### Configuration for hash strings

[Read More](../best_practises/hashing.md#configuring-hash-strings)

- Concatenation string can now be user defined
- Null placeholder string can now be user defined

___

# [v0.7.7] - 2021-08-24

- Re-release of v0.7.6.1 to ensure deployment to dbt Hub

## [v0.7.6.1] - 2021-07-14

- Hotfix for 0.7.6 to remove unintentionally added macros from the beta
  branch. [#36](https://github.com/Datavault-UK/automate-dv/issues/36)

### Installing

**Note:** This version **cannot** be installed via dbt hub, please install as follows:

```
packages:
  - git: "https://github.com/Datavault-UK/automate-dv.git"
    revision: v0.7.6.1
```

___

# [v0.7.6] - 2021-07-13

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.6)](https://automate-dv.readthedocs.io/en/v0.7.6/?badge=v0.7.6)

- Updated to dbt 0.20.0 and incorporated `adapter.dispatch`
  changes [(#32)](https://github.com/Datavault-UK/automate-dv/issues/32)

___

# [v0.7.5] - 2021-06-10

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.5)](https://automate-dv.readthedocs.io/en/v0.7.5/?badge=v0.7.5)

### New structures

- Multi-Active Satellites [Read More](../tutorial/tut_multi_active_satellites.md)

### Bug Fixes

- Fixed a bug where an Effectivity Satellite with multiple DFKs or SDKs would incorrectly handle changes in the
  corresponding link records, meaning
  one-to-many relationships were not getting handled as intended.

### Improvements

- Added support for multiple `order_by` or `partition_by` columns when creating ranked columns in the `stage`
  or `ranked_columns` macros.
- Performance improvement for the Satellite macro, which aims to reduce the number of records handled in the
  initial selection of records from the source data.

___

# [v0.7.4] - 2021-03-27

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.4)](https://automate-dv.readthedocs.io/en/v0.7.4/?badge=v0.7.4)

### Bug Fixes

- Fixed NULL handling bugs in Hubs, Links and Satellites [(#26)](https://github.com/Datavault-UK/automate-dv/issues/26)
- Fixed a bug where Effectivity Satellites would incorrectly end-date (with auto-end-dating enabled) records other than
  the
  latest, resulting in duplicate end-date records for previously end-dated records.

### Improvements

- Added check for matching primary key when inserting new satellite records in the sat macro. This removes the
  requirement to
  add the natural key to the hashdiff, but it is still
  recommended. [Read More](../best_practises/hashing.md#hashdiff-components)

### Quality of Life

- Payload in Transactional (Non-Historised) Links now optional
- Effective From in Satellites now optional

___

# [v0.7.3] - 2021-01-28

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=v0.7.3)](https://automate-dv.readthedocs.io/en/v0.7.3/?badge=v0.7.3)

- Updated dbt to v0.19.0
- Updated dbt utils to 0.6.4