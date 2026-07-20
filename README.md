# Sales Data Warehouse — Access to SQL Server with SSIS

A small end-to-end data warehousing project: migrating a transactional Microsoft Access database (sales management) into a dimensional (star schema) data warehouse on SQL Server, using an ETL pipeline built with SQL Server Integration Services (SSIS).

## Project overview

The source system is a normalized OLTP Access database (`GestionVentesAccess.mdb`) with 5 tables: `Clients`, `Commandes`, `Ligne_Commande`, `Produits`, `Employes`. The goal was to design a star schema for sales analysis and build the ETL package that loads it automatically.

```
Access (OLTP)  →  Staging (SQL Server)  →  Star Schema (Dimensions + Fact)
```

## Data warehouse model

**Star schema**, grain = one row per order line:

| Table | Type | Key | Content |
|---|---|---|---|
| Dim_Client | Dimension | code_client | nom |
| Dim_Produit | Dimension | code_produit | code_famille, Designation, prix |
| Dim_Vendeur | Dimension | code_vendeur | nom, code_service, nom_service |
| Dim_Temps | Dimension | Date | Jour, Nsemaine, Mois, Annee |
| Faits_Ventes | Fact | id_ligne | code_client, code_produit, code_vendeur, Date, Montant_Ventes |

Reference/lookup tables (`Ref_Famille`, `Ref_Service`) map source attributes that don't exist in the same shape in the source system (e.g. product category → family code, employee department → service code/name).

## Data quality issues found and handled

Migrating real-world data always surfaces surprises. Some of the issues identified and resolved during this project:

- **Duplicate natural key**: the source `Ligne_Commande.ID` column contained a duplicate value used for two different rows — it could not be used as a key. A technical surrogate key was generated instead.
- **Unused/empty columns**: the `Clients` table contained several columns (from a previous query merge) that were always empty and excluded from the model.
- **Ambiguous/inconsistent date formats**: dates required explicit, tested conversion expressions rather than relying on implicit driver conversion.
- **Accented column names**: a mismatched column name between source (`Catégorie`) and staging (`Categorie`) silently produced NULLs on load — caught via row-count and NULL-count validation.
- **Sensitive data governance**: employee salary was intentionally excluded from the sales data warehouse (out of scope, HR-sensitive).
- **Referential integrity for late-arriving/missing dimension members**: every dimension includes an "UNKNOWN" member so fact rows are never lost or blocked when a lookup match fails.

## ETL pipeline (SSIS)

```
Truncate staging
      ↓
Load staging (5 parallel Data Flow Tasks: Access → SQL Server)
      ↓
Load dimensions (Dim_Client, Dim_Produit, Dim_Vendeur)
      ↓
Load fact table (Faits_Ventes)
```

Each dimension load uses Lookup transformations against reference tables where needed (e.g. product category → family code). The fact table load chains four Lookups (Date, Client, Produit, Vendeur) with "redirect to no match" error handling, defaulting to the "UNKNOWN" dimension member rather than failing the load.

## Repository contents

```
/sql
  01_staging_schema.sql      -- staging tables (raw copy of source tables)
  02_dw_star_schema.sql      -- star schema: dimensions, fact table, reference tables
/docs
  Guide_Entrepot_Donnees_SSIS.docx   -- detailed build guide (French)
/ssis
  Package.dtsx               -- SSIS package (add your own export here)
```

## Tech stack

- **Source**: Microsoft Access (.mdb)
- **Data warehouse**: SQL Server
- **ETL**: SQL Server Integration Services (SSIS) / Visual Studio (SSDT)

## Notes

This is a learning project built to practice dimensional modeling and ETL development end-to-end, including the messy, realistic parts (data quality issues, type mismatches, debugging a pipeline) rather than a clean textbook dataset.

---

*Built as a personal project to practice data warehousing and SSIS.*
