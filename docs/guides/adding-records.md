# Adding records to the catalogue

This guide explains how to add a new workflow or notebook record to the catalogue.

## Directory structure

Records are organised by collection. Each collection has its own directory under `catalogue/`:

```
catalogue/
└── eodh-workflows-notebooks/    # collection ID
    ├── catalog.json              # collection metadata
    ├── workflows/                # workflow records
    │   └── my-workflow.json
    └── notebooks/                # notebook records
        └── my_notebook.json
```

To add a new collection, create a new directory under `catalogue/` with a `catalog.json` describing the collection. The directory name becomes the collection ID. On merge, the CD pipeline will automatically create the collection in the API if it does not exist yet.

## Step by step

1. **Copy a template** from the appropriate directory:

    - Workflow: `catalogue/eodh-workflows-notebooks/workflows/eodh-ndwi.json`
    - Notebook: `catalogue/eodh-workflows-notebooks/notebooks/ndvi_calculation.json`

2. **Rename the file** to match the record ID. The filename stem must equal the `id` field:

    - `my-workflow.json` → `"id": "my-workflow"`
    - `my_notebook.json` → `"id": "my_notebook"`

3. **Fill in the fields** (see sections below).

4. **Validate locally**:

    ```shell
    make validate-catalogue
    ```

5. **Open a PR** targeting `main`. CI runs schema validation, STAC URL checks, CWL syntax validation and a check of `inputParameters` against the CWL inputs.

6. **After merge**, CD registers the record in the API and publishes it.

## Workflow record fields

| Field                              | Required | Description                                                   |
| ---------------------------------- | -------- | ------------------------------------------------------------- |
| `id`                               | Yes      | Unique identifier, must match filename                        |
| `type`                             | Yes      | Always `"Feature"`                                            |
| `geometry`                         | Yes      | GeoJSON geometry or `null` for global                         |
| `conformsTo`                       | Yes      | `["http://www.opengis.net/doc/IS/ogcapi-records-1/1.0"]`      |
| `properties.type`                  | Yes      | `"workflow"`                                                  |
| `properties.title`                 | Yes      | Human-readable title                                          |
| `properties.summary`               | Yes      | One line for process lists, at most 120 characters. See below |
| `properties.description`           | Yes      | What the workflow does, in full                               |
| `properties.keywords`              | Yes      | Theme tag first, then a few search terms. See below           |
| `properties.language`              | Yes      | Language code, e.g. `"en"`                                    |
| `properties.license`               | Yes      | SPDX license identifier, e.g. `"Apache-2.0"`                  |
| `properties.created`               | Yes      | ISO 8601 datetime                                             |
| `properties.updated`               | Yes      | ISO 8601 datetime                                             |
| `properties.applicableCollections` | Yes      | List of STAC collection URLs this workflow operates on        |
| `properties.contacts`              | Yes      | At least one contact with name, organization, and roles       |
| `properties.inputParameters`       | Yes      | Map of parameter name to an input object. See below           |
| `properties.application:type`      | Yes      | `"cwl"`                                                       |
| `properties.application:container` | Yes      | `true`                                                        |
| `properties.application:language`  | Yes      | `"CWL"`                                                       |
| `properties.extent`                | No       | Spatial and temporal extent                                   |

## Summary and description

The run panel lists every process with its title and its `summary`. Write the summary as one plain sentence of at most 120 characters that says what the process gives the user, for example "Maps open water from one Sentinel-2 image over your area." Leave out formulas, band names, colour maps and other detail.

Put that detail in `description`. The run form shows it on its About step.

## Keywords

The first keyword is the record's theme tag. Use one of these lowercase tags:

| Tag          | Use for                                               |
| ------------ | ----------------------------------------------------- |
| `vegetation` | Vegetation indices and crop health                    |
| `water`      | Water detection and water indices                     |
| `fire`       | Burn and fire severity                                |
| `land-cover` | Land cover classification                             |
| `utility`    | General tools, such as clipping or loading saved sets |

The Resource Catalogue UI shows these tags as filters on the processes page and in the run panel. The filter matches exactly and is case-sensitive, so `Vegetation` does not match `vegetation`. If no tag fits, discuss a new one before adding it, because the UI keeps its own copy of this list.

After the theme tag, add one or two terms that people search for, such as the index name (`ndvi`). Keep the list short. Do not add terms that every record has, such as `sentinel-2` or `remote sensing`. Text search already looks at the title and description.

## Notebook record fields

Notebooks share most fields with workflows, with these differences:

| Field                              | Value                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------- |
| `properties.type`                  | `"notebook"`                                                              |
| `properties.application:type`      | `"jupyter-notebook"`                                                      |
| `properties.application:container` | `false`                                                                   |
| `properties.application:language`  | `"Python"`                                                                |
| `properties.jupyter_kernel_info`   | Kernel name, Python version, environment file URL                         |
| `properties.formats`               | `[{"name": "Jupyter Notebook", "mediaType": "application/x-ipynb+json"}]` |

Notebooks do not require `license`.

## Links

Every record should include the following links:

| `rel`                  | Purpose                                                         |
| ---------------------- | --------------------------------------------------------------- |
| `root`                 | `"../catalog.json"` — points to the root catalogue              |
| `parent`               | `"../catalog.json"` — points to the parent catalogue            |
| `self`                 | Canonical URL for this record                                   |
| `application`          | URL to the CWL file (workflows) or Jupyter notebook (notebooks) |
| `application-platform` | ADES or JupyterHub endpoint for execution                       |
| `vcs`                  | Source code repository                                          |

## Finding STAC collection URLs

Browse the EODH catalogue to find the STAC collection URLs for `applicableCollections`:

```
https://eodatahub.org.uk/api/catalogue/stac/catalogs/public/catalogs/ceda-stac-catalogue/collections
```

Each collection URL should be the full path, e.g.:

```
https://eodatahub.org.uk/api/catalogue/stac/catalogs/public/catalogs/ceda-stac-catalogue/collections/sentinel2_ard
```

## Input parameters

The `inputParameters` field maps parameter names to objects with:

| Field         | Required       | Description                                                                                                                                                           |
| ------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `label`       | Yes            | Display label for the parameter                                                                                                                                       |
| `type`        | Yes            | Parameter type: `"raster"`, `"vector"`, `"collection"`, `"catalog"`, `"netcdf"`, `"geotiff"`, `"wms"`, `"wfs"`, `"bbox"`, `"date"`, `"text"`, `"number"`, `"boolean"` |
| `description` | Yes            | What the parameter is for                                                                                                                                             |
| `default`     | No             | Default value                                                                                                                                                         |
| `placeholder` | No             | Placeholder text for UI input fields                                                                                                                                  |
| `required`    | No             | Set to `false` if the user can leave the input empty                                                                                                                  |
| `min`         | No             | Smallest allowed value, for a number input                                                                                                                            |
| `max`         | No             | Largest allowed value, for a number input                                                                                                                             |
| `pattern`     | No             | Regular expression that a text value must match                                                                                                                       |
| `enum`        | No             | List of allowed values                                                                                                                                                |
| `hubType`     | No             | What the Hub fills the input with at launch. Leave it out if the user types the value                                                                                 |
| `cwlType`     | Workflows only | The CWL type of the workflow input, without the optional marker `?`                                                                                                   |
| `staging`     | No             | How much stage-in fetches for a `Directory` input: `"assets"` or `"metadata"`                                                                                         |
| `variableRef` | No             | Deprecated. The old platform variable name. Use `hubType` for new records                                                                                             |

Each input object accepts only the fields in this table. A record with any other field fails validation.

### Set `hubType`

`hubType` tells the Hub what to put in the input when a user runs the workflow or opens the notebook. rc-ui still reads `variableRef` until it moves to `hubType`, so keep `variableRef` on inputs that already have it.

| `hubType`     | What the Hub sends                                    | Allowed `cwlType`         |
| ------------- | ----------------------------------------------------- | ------------------------- |
| `stac-item`   | One STAC item                                         | `Directory` or `string`   |
| `stac-items`  | A list of STAC items                                  | `Directory` or `string[]` |
| `stac-search` | A STAC search, as a string                            | `string`                  |
| `pin-set`     | The ID of a saved set. Notebooks only                 | None                      |
| `aoi`         | An area of interest, as a GeoJSON string              | `string`                  |
| `bbox`        | A bounding box, as `xmin,ymin,xmax,ymax` in EPSG:4326 | `string`                  |
| `date`        | One date                                              | `string`                  |
| `date-range`  | A start date and an end date                          | `string` or `string[]`    |

The Data Finder run panel sends a `date-range` input as one `start/end` string, so a workflow that it runs must use `string`.

If the `hubType` and `cwlType` do not fit this table, the record fails validation. A `stac-search` input cannot be a `Directory`. To stage the results of a search, use `stac-items`.

### Set `cwlType`

Every input in a workflow record needs a `cwlType`. Copy the type from the input of the `Workflow` process in the CWL file, and remove the `?` from the end. For example, the CWL type `string?` becomes `"cwlType": "string"`. If the CWL file has a `$graph`, use the inputs of the `Workflow`, not the inputs of a `CommandLineTool`.

Notebook inputs must not have `cwlType` or `staging`.

If an input is optional in the CWL, set `"required": false` on the input. If you leave `required` out, CI fails the record. An input is optional when its type ends with `?`, or when its type is a list of `"null"` and one other type. For example, `["null", "string"]` is optional, and its `cwlType` is `"string"`.

CI fetches the CWL file and compares it with `inputParameters`. The record fails if:

- an `inputParameters` key is not an input of the CWL `Workflow`
- a `cwlType` is not the same as the CWL input type, after the optional marker (`?` or `"null"`) is removed
- an input is optional in the CWL and `required` is not `false`

If CI cannot fetch the CWL file, it prints a warning and does not compare the inputs. The record does not fail. If the CWL link is a local path and not a URL, CI skips the link and does not compare the inputs.

`make validate-catalogue` does not do this check. To run it locally, use:

```shell
uv run python scripts/validate_ci.py --files catalogue/eodh-workflows-notebooks/workflows/my-workflow.json
```

### Set `staging`

`staging` applies only to a `Directory` input. It tells stage-in how much of each STAC item to fetch:

- `"assets"`: the item and its asset files. Use this if the workflow reads the data.
- `"metadata"`: the item JSON only. Use this if the workflow reads only the item properties or asset links.

If you set `staging` and `cwlType` is not `Directory`, the record fails validation.

### Examples

A single STAC item, staged with its assets (workflow, CWL type `Directory`):

```json
"stac_item": {
    "label": "STAC Item",
    "type": "raster",
    "description": "STAC item to calculate NDVI from",
    "hubType": "stac-item",
    "cwlType": "Directory",
    "staging": "assets"
}
```

A list of STAC items, staged as metadata only (workflow, CWL type `Directory`):

```json
"stac_items": {
    "label": "STAC Items",
    "type": "raster",
    "description": "STAC items to build the mosaic from",
    "hubType": "stac-items",
    "cwlType": "Directory",
    "staging": "metadata"
}
```

A STAC search that the workflow runs itself (workflow, CWL type `string`):

```json
"search": {
    "label": "STAC Search",
    "type": "text",
    "description": "STAC search request, as a JSON string",
    "hubType": "stac-search",
    "cwlType": "string"
}
```

A saved set (notebook, so no `cwlType`):

```json
"PIN_SET_ID": {
    "label": "Pin Set ID",
    "type": "text",
    "description": "ID of the saved set to load",
    "hubType": "pin-set"
}
```

An area of interest (notebook, so no `cwlType`):

```json
"AOI": {
    "label": "AOI",
    "type": "text",
    "description": "AOI in GeoJSON format",
    "hubType": "aoi"
}
```

An optional bounding box (workflow, CWL type `string?`):

```json
"bbox": {
    "label": "Bounding Box",
    "type": "bbox",
    "description": "Area to clip to, as xmin,ymin,xmax,ymax in EPSG:4326",
    "hubType": "bbox",
    "cwlType": "string",
    "required": false
}
```

A single date (workflow, CWL type `string`):

```json
"date": {
    "label": "Date",
    "type": "date",
    "description": "Date to process, as YYYY-MM-DD",
    "hubType": "date",
    "cwlType": "string"
}
```

A date range (workflow, CWL type `string[]`):

```json
"date_range": {
    "label": "Date Range",
    "type": "date",
    "description": "Start and end dates, as YYYY-MM-DD",
    "hubType": "date-range",
    "cwlType": "string[]"
}
```
