## Architecture

### Data Pipeline Flow

```text
[samples.nyctaxi.trips]
        │
        ▼ (Simulated Micro-Batch Ingestion)
[workspace.raw_landing]
   ├── taxi_trips (append-only trip telemetry)
   └── drivers    (mutable fleet & vehicle status)
        │
        ├──► [Seeds]         taxi_zone_lookup.csv
        ├──► [Staging]       stg_nyctaxi__trips (view)
        ├──► [Snapshots]     snap_drivers (SCD Type 2)
        ├──► [Intermediate]  int_trips_enriched (ephemeral)
        └──► [Marts]         fct_trips (incremental merge), dim_drivers (table), dim_zones (table)