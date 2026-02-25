# Knowledge Sharing (KS) - Data access to Databricks data lakehouse

## Table of Content (ToC)

* [Knowledge Sharing (KS) \- Data access to Databricks data lakehouse](#knowledge-sharing-ks---data-access-to-databricks-data-lakehouse)
  * [Table of Content (ToC)](#table-of-content-toc)
  * [Overview](#overview)
  * [References](#references)
  * [Articles](#articles)
    * [ADBC Arrow Driver for Databricks](#adbc-arrow-driver-for-databricks)
  * [Use cases](#use-cases)
    * [Extract insights](#extract-insights)
    * [Alternative compute engines](#alternative-compute-engines)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

## Overview

[This project](https://github.com/data-engineering-helpers/databricks-data-access)
aims at exploring various ways to access data (in read and/or write mode)
from/into a lakehouse powered by Databricks, that is, with features like
Unity Catalog and Delta Lake.

Among the use cases, it may be interesting to use alternative data processing
engines (_e.g._, DuckDB, Polars, Data Fusion, Daft) outside of Databricks.

Even though the members of the GitHub organization may be employed by
some companies, they speak on their personal behalf and do not represent
these companies.

## References

* [Material for the Data platform - Benchmark of data processing engines](https://github.com/data-engineering-helpers/benchmark-processing-engines)
* [Data Engineering Helpers - Knowledge Sharing - Cheat sheets](https://github.com/data-engineering-helpers/ks-cheat-sheets)
  * [Data Engineering Helpers - Knowledge Sharing - Python](https://github.com/data-engineering-helpers/ks-cheat-sheets/tree/main/programming/python)
  * [Data Engineering Helpers - Knowledge Sharing - Spark](https://github.com/data-engineering-helpers/ks-cheat-sheets/blob/main/data-processing/spark/)
  * [Data Engineering Helpers - Knowledge Sharing - DuckDB](https://github.com/data-engineering-helpers/ks-cheat-sheets/blob/main/db/duckdb/)
  * [Data Engineering Helpers - Knowledge Sharing - SQLMesh](https://github.com/data-engineering-helpers/ks-cheat-sheets/blob/main/data-processing/sqlmesh/)
  * [Data Engineering Helpers - Knowledge Sharing - dbt](https://github.com/data-engineering-helpers/ks-cheat-sheets/blob/main/data-processing/dbt/)
* [Material for the Data platform - Architecture principles](https://github.com/data-engineering-helpers/architecture-principles)
* [Material for the Data platform - Modern Data Stack (MDS) in a box](https://github.com/data-engineering-helpers/mds-in-a-box/blob/main/README.md)
* [Material for the Data platform - Data life cycle](https://github.com/data-engineering-helpers/data-life-cycle)
* [Material for the Data platform - Data contracts](https://github.com/data-engineering-helpers/data-contracts)
* [Material for the Data platform - Metadata](https://github.com/data-engineering-helpers/metadata)
* [Material for the Data platform - Data quality](https://github.com/data-engineering-helpers/data-quality)

## Articles

### ADBC Arrow Driver for Databricks

* Title: ADBC Arrow Driver for Databricks
* Date: Jan. 2026
* Author: Daniel Beach
  ([Daniel Beach on LinkedIn](https://www.linkedin.com/in/daniel-beach-6ab8b4132/),
  [Daniel Beach on Substack](https://substack.com/@dataengineeringcentral))
* [Link to the post on Substack](https://dataengineeringcentral.substack.com/p/adbc-arrow-driver-for-databricks)

## Use cases

### Extract insights

* Golden path: SQL Warehouse and/or Lakebase
* Drivers:
  * Preferred when possible with SQL Warehouse: ADBC
  * Alternative (and main one for Lakebase): JDBC

### Alternative compute engines

* See also
  [Material for the Data platform - Benchmark of data processing engines](https://github.com/data-engineering-helpers/benchmark-processing-engines)
* Goal: exploration of alternatives (no golden path yet)
* Ways to access the data:
  * SQL Warehouse with a xDBC (e.g., ADBC, JDBC) driver
  * Delta Sharing:
    * Direct read-only access to underlying object storage (_e.g._, S3, GCS, ADLS)
    * SQL Warehouse to write-back the resulting data to the Databricks lakehouse
