# Data Directory

Run from the repository root:

```bash
python scripts/download_datasets.py
```

This creates the complete dataset folder structure and `SOURCE.json` metadata for all 18 dataset groups.

## Why large data is not committed

GitHub repositories are not appropriate for multi-GB DEM, Sentinel, SAR, NetCDF, and raw imagery archives. These should be downloaded into `data/raw/` locally or stored using object storage/data repositories. The project tracks source, format, intended use and processing instructions so the data pipeline remains reproducible.

## Dataset groups

1. Historical landslides
2. Historical rainfall
3. Live weather
4. DEM and terrain
5. Soil
6. Soil moisture
7. Land cover
8. Roads
9. Villages and population
10. Hospitals
11. Emergency contacts
12. Shelters
13. Administrative boundaries
14. Road blockages
15. Sentinel-1 SAR
16. Sentinel-2
17. Slope images
18. Citizen reports
