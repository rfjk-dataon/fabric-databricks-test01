# Databricks warehouse linked to Microsoft Fabric

This is a starting point for an **Azure Databricks** warehouse with separate
dev, test, and production Unity Catalog catalogs. A Databricks Asset Bundle
deploys a SQL job that creates `bronze`, `silver`, and `gold` schemas and an
empty `gold.integration_probe` Delta table. The job is safe to rerun: it does
not replace existing schemas, tables, or data. Add source-specific ingestion,
transformations, and business tables once those requirements are known.

Fabric can read supported gold tables through a mirrored Azure Databricks
catalog. This mirrors metadata and uses OneLake shortcuts to the underlying
data; it is not an independent backup or a writable replica. The SQL warehouse,
catalogs, Fabric connections, and mirror are prerequisites/manual setup, not
resources provisioned by this bundle.

## Prerequisites and isolation

For each environment, prepare:

| Target | Existing Unity Catalog catalog | Fabric workspace | SQL warehouse |
| --- | --- | --- | --- |
| `dev` | `warehouse_dev` | development | development warehouse ID |
| `test` | `warehouse_test` | test | test warehouse ID |
| `prod` | `warehouse_prod` | production | production warehouse ID |

Use separate Azure Databricks and Fabric workspaces, identities, compute, and
storage per environment where possible. At minimum, catalogs and Fabric
workspaces must be separate, with permissions restricting cross-environment
access. Catalog names are defined in `databricks.yml`; change them to match
your existing catalogs, keeping them distinct. The bundle does not enforce
isolation if settings or permissions are changed. Catalogs must have managed
storage configured, and the deploying identity must have permission to use the
catalog, create schemas and tables, use the SQL warehouse, and deploy jobs.
The SQL job requires a serverless or pro SQL warehouse.

Install the [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/install)
and authenticate a profile for each workspace using an approved method. Do not
put credentials, tokens, or profile files in this repository. For test and
production, use an appropriately restricted deployment/service identity and
restrict write access to `/Workspace/Shared/.bundle/fabric_databricks_warehouse`.
The deployed job runs with its configured Databricks job identity, which must
retain the necessary catalog and warehouse permissions.

## Deploy and initialize

From the repository root, select the profile and SQL warehouse ID belonging to
the **same** environment. Repeat for each target, using its own values:

```sh
export DATABRICKS_CONFIG_PROFILE="profile-for-target"
export BUNDLE_VAR_warehouse_id="sql-warehouse-id-for-target"
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run -t dev initialize_warehouse
```

Replace `dev` in all three commands with `test` or `prod` for those
environments. Review the resolved target, workspace, catalog, and warehouse
before deploying or running, especially in production. Deployment creates the
job; running it creates the schemas and table. No schedule is configured.
Verify in Databricks SQL using the catalog for that target:

```sql
SHOW SCHEMAS IN warehouse_dev;
SELECT * FROM warehouse_dev.gold.integration_probe;
```

The probe table is initially empty. Use a disposable row if an end-to-end data
check is needed, then remove it; don't insert test data into production without
approval. Configure production deployment approvals, monitoring, and recovery
according to your organization's policies.

## Link Fabric

In **each matching Fabric workspace**, follow Microsoft's
[mirrored Azure Databricks catalog tutorial](https://learn.microsoft.com/en-us/fabric/mirroring/azure-databricks-tutorial):

1. Enable external data access on the Unity Catalog metastore and ensure the
   Fabric capacity, networking, and supported storage/table prerequisites are
   satisfied. The underlying ADLS Gen2 storage must be accessible from Fabric.
2. Create an Azure Databricks connection using an appropriately scoped Entra
   identity. Grant it the required Unity Catalog catalog/schema access,
   `EXTERNAL USE SCHEMA`, and `SELECT` on the intended tables. Consult the
   tutorial for the full, current prerequisites and firewall setup.
3. Create a mirrored Azure Databricks catalog pointing at the corresponding
   environment's catalog and include the `gold` schema. Confirm that
   `integration_probe` appears and is queryable through the Fabric SQL
   analytics endpoint. Metadata/data visibility can be delayed.
4. Grant Fabric users access only to the intended Fabric items and data. Repeat
   independently for dev, test, and production; never point the test workspace
   at production as a shortcut.

Fabric access uses the connection identity's Unity Catalog privileges, not
each querying user's Unity Catalog privileges. Databricks row filters, column
masks, and other Unity Catalog governance are not automatically enforced for
Fabric users: review exposure and enforce appropriate controls in Fabric before
sharing. See the [Databricks security guidance](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror)
and [Fabric limitations](https://learn.microsoft.com/en-us/fabric/mirroring/azure-databricks-limitations);
for example, views and tables with row filters or column masks are unsupported.
