# Flood Map

## Using the USGS Water API

To find out what a sensor records, use this endpoint:

`../collections/time-series-metadata/items?f=json&monitoring_location_id=USGS-...&properties=unit_of_measure,parameter_name,parameter_code`

The `parameter_code` will be used to get the actual measurements. Right now we will only use sensors that have active codes `00065` (gage height) and `62620` (estuary or ocean water-surface elevation). We also only want sensors that have `"computation_identifier": "Instantaneous"`, without "Instantaneous" we cannot use the live `latest-continuous` endpoint to get most recent readings. We should also make sure that the `end` date is within the last 24 hours for the sensor.

To get the actual readings at a sensor location, use this endpoint:

`../collections/latest-continuous/items?f=json&monitoring_location_id=[{list of ids}]&parameter_code=00065,62620`

## Schema

### `sites` Table
| Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `TEXT` | `PRIMARY KEY` | Unique identifier for each site |
| `monitoring_location_name` | `TEXT` | | Name of site |
| `site_type_code` | `TEXT` | `!= 'GW'` | Type of sensor at site |
| `altitude` | `DOUBLE PRECISION` | | Elevation above sea level? |
| `vertical_datum` | `TEXT` | | Measurement above or below zero-elevation. ex 'NAVD88' |
| `geom` | `GEOMETRY(Point, 4326)` | `NOT NULL` | latitude and longitude in WGS84 |
| `raw` | `jsonb` | | Raw geojson of each site |
| `last_synced_at` | `TIMESTAMPTZ` | | Time the metadata was last refreshed |

### `time_series` Table
| Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `TEXT` | `PRIMARY KEY` | Unique identifier for each time series |
| `site_id` | `TEXT` | `NOT NULL` | Identifier of a site |
| `parameter_code` | `TEXT` | `00065 OR 62620` | Type of measurement |
| `sublocation` | `TEXT` |  | `sublocation_identifier` from API, i.e. "Downstream" |
| `description` | `TEXT` |  | `web_description` from API, i.e. "DWS" |
| `units` | `TEXT` | | Unit of measurement for its reading |
| `is_primary` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Is this the primary reading? |

### `readings` Table
| Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `time_series_id` | `TEXT` | `NOT NULL REFERENCES time_series(id)` | Identifier of a time series |
| `recorded_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamp this reading was recorded |
| `value` | `DOUBLE PRECISION` | | Actual value of the reading |
| `approval_status` | `TEXT` | | Has a person reviewed the reading? |
| `qualifier` | `TEXT` | | Something unusual about this reading, i.e. Sensor is damages, estimated, ice, etc. |
| | `PRIMARY KEY` | (time_series_id, recorded_at) | Identifier of a site |