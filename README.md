# ntn-products-jde-salesforce-sync-app

MuleSoft application that synchronizes product data from JD Edwards (Oracle) to Salesforce `Product2` records.

| | |
|---|---|
| Version | `1.3.0-RC82` (`pom.xml`) |
| Mule runtime | 4.9.2 Enterprise Edition (minimum 4.9.0) |
| Java | 17 |
| Build | Maven with `mule-maven-plugin` 4.10.1 |

## What it does

| Interface | Flow | Data | Default state |
|---|---|---|---|
| Products | `prodcuts-schedule-flow` | Creates and updates products, then updates landed cost min/max | `started` |
| CIF | `cif-min-max-flow` | `CIF_Min__c`, `CIF_Max__c` | `stopped` |
| Estimated production lead time (EPLT) | `eplt-min-max-flow` | `Estimated_Production_Lead_Time_Min__c`, `..._Max__c` | `stopped` |

Default states come from `products.initialState`, `cif.initialState` and `eplt.initialState` in `properties/common.yaml`.

All three schedulers use `scheduler.frequency`, which is read in **days** (default `30`).

### How a run works

1. Read the last run's date and time (the watermark) from an Object Store. If there is none, use the current time.
2. Run the environment's SQL script from `queryScript/` against JDE for rows changed since the watermark.
3. Map the rows to Salesforce fields and process them in batch jobs.
4. Store the current run's date and time as the new watermark.

Watermarks use JDE Julian format in `America/New_York`: date `CYYDDD` (1 December 2026 is `126335`) and time `HHmmss`.

### Products

- Mapping is in `dwl/metadata.dwl`. Product family and CPA general classification are looked up in `product-family-data.xlsx` (in `src/main/resources`).
- Records are split into base parts and industry parts, each keyed by `External_ID__c`:

  | Part type | `External_ID__c` |
  |---|---|
  | Base (draw), branch plant 1801/1802 | `<IMDRAW>-<IBPRP1>-NBCC` |
  | Base (draw), other | `<IMDRAW>-<IBPRP1>-<IBSRP4>` |
  | Industry (SRTX), branch plant 1801/1802 | `<IMSRTX>-NTN-NBCC` |
  | Industry (SRTX), other | `<IMSRTX>-NTN-NTN` |

- Each record is looked up in Salesforce (`Source__c = 'NBCC'`) to decide between create and update.
- For new products, the app reads the `Pricebook2` IDs for JDE price books 11, 3 and 4, then calls the Pricebooks API.
- Failed records are reported by email.

## Systems

| System | Use |
|---|---|
| JD Edwards (Oracle) | Source. Tables `F4101`, `F4102`, `F4105`, `F41291` and `F0005` |
| Salesforce | Target (`Product2`), through the Salesforce and Salesforce Composite connectors |
| Pricebooks API | Price book entries for new products (HTTPS) |
| Microsoft 365 (Outlook connector) | Error and failure emails to the `smtp.to` recipients |

## Project layout

```
src/main/mule/
  global.xml                          Connector and property configuration
  global-error-handler.xml            Shared error handling and alert email
  products.xml                        Products and landed cost
  cif-min-max.xml                     CIF min/max
  estimated-production-lead-time.xml  EPLT min/max
  redrive-flow.xml                    HTTP redrive endpoint
  subflow/                            Create, update and no-operation subflows
src/main/resources/
  dwl/                                DataWeave mappings
  properties/                         Common and per-environment configuration
  queryScript/                        JDE SQL, one file per query and environment
```

## Configuration

Set these when the app starts:

| Property | Purpose |
|---|---|
| `mule.env` | `dev`, `uat` or `prod`. Selects the property files and SQL scripts |
| `encrypt.key` | Decrypts the secure properties (Blowfish). Never commit it |

| File | Contents |
|---|---|
| `properties/common.yaml` | Batch sizes, timeouts, retries, initial flow states, email recipients |
| `properties/<env>-properties.yaml` | Hosts, ports and URLs for JDE, Salesforce, Pricebooks and Outlook |
| `properties/<env>-secure-properties.yaml` | Encrypted credentials |

JDE schemas differ by environment: `TESTDTA`/`TESTCTL` (dev), `CRPDTA`/`CRPCTL` (uat) and `PRODDTA`/`PRODCTL` (prod).

Salesforce uses OAuth client credentials and needs `sf.tokenEndpoint`, `sf.oauth.consumerKey` and `sf.oauth.consumerSecret` (the last two in the secure file).

## Build and run

Prerequisites:

- JDK 17 and Maven, or Anypoint Studio with a Mule 4.9.x EE runtime
- MuleSoft repository credentials in Maven `settings.xml`
- Network access to JDE, Salesforce, the Pricebooks API and Microsoft Graph

Build the deployable JAR (written to `target/`):

```sh
mvn clean package
```

In Anypoint Studio, import the project and add these VM arguments to the run configuration:

```
-M-Dmule.env=<env> -M-Dencrypt.key=<key>
```

For a deployed app, set `mule.env` and `encrypt.key` as runtime properties.

There are no MUnit tests, and `munit.skipTests` is `true`.

## Redrive endpoint

`POST /products` on port `8081` runs an interface on demand.

```json
{
  "interface": "PRODUCTS",
  "date": "126335",
  "time": "000000"
}
```

| `interface` | Behavior | Other fields |
|---|---|---|
| `PRODUCTS` | Reprocess products changed since `date`/`time` | `date`, `time` |
| `CIF` | Reprocess CIF min/max | `date`, `time` |
| `EPLT` | Reprocess lead time min/max | `date`, `time` |
| `PRODUCTSCODE` | Reprocess specific items | `prccode`, for example `"(ITEM1,ITEM2)"` |

Keep in mind:

- A redrive stores the **current** time as that interface's watermark. This includes `PRODUCTSCODE`, which moves the Products watermark, so the next scheduled run can skip other changes.
- `prccode` is inserted directly into the SQL, and the flow has no authentication. Do not expose the endpoint to untrusted networks.

## Error handling

`global-error-handler` logs errors and emails an alert. Two cases are only logged as warnings: database connectivity errors and `ORA-01013` (query cancelled). A run can continue past them and still advance the watermark, so check the logs and redrive if data is missing.

## Known issues

These come from reading the code and have not been confirmed by running the app.

- **`dev` and `uat` lack Salesforce OAuth settings.** `sf.tokenEndpoint`, `sf.oauth.consumerKey` and `sf.oauth.consumerSecret` exist only in the `prod` files, so `dev` and `uat` are expected to fail at startup.
- **Price book request may be empty.** `dwl/map-http-request-payload.dwl` reads `vars.createData`, but the variable is set as `createdata`. DataWeave names are case-sensitive.
- **Watermarks can expire between runs.** `os.ttl` is 3 days and the schedule is 30 days. An expired watermark falls back to the current time, so changes would be missed.
- **`dev` EPLT queries use a fixed date** instead of the watermark.
- **No `local` environment.** `local-*.yaml` files exist, but they are incomplete and there are no `local` SQL scripts.
- **Unencrypted values** `client-id` and `client-secret` are committed in `local-secure-properties.yaml`. If they are real, rotate them.
