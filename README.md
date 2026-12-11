# Automated High-Resolution DEM Extraction and Mosaicking

A Python and ArcPy workflow for extracting LiDAR-derived elevation data from an online image service and assembling local DEM mosaics in ArcGIS Pro.

**Project:** Wisconsin Dells, Wisconsin  
**Portfolio:** [JL Cartographic](https://sites.google.com/view/jlcartographic/home)

## Terrain visualization

<p align="center">
  <img src="assets/wisconsin-dells-dem.png" alt="Color-rendered terrain showing river valleys and surrounding relief" width="248">
</p>

*Example elevation visualization provided for the Wisconsin Dells project.*

## Overview

This project explores how a repetitive raster extraction and mosaicking process can be automated with Python. Instead of manually clipping every section of a study area, the notebook uses named coordinate extents and loops to extract individual GeoTIFFs, then combines them into a continuous elevation dataset.

The study area was expanded in stages, allowing additional coverage to be incorporated into the existing workflow without starting over.

## Workflow

1. Configure the current ArcGIS Pro project, coordinate system and cell size.
2. Connect to the Wisconsin DNR LiDAR-derived elevation image service.
3. Define and extract three initial rectangular sections.
4. Mosaic the initial DEM tiles and add the result to the active map.
5. Extract two additional sections and create an extended mosaic.
6. Extract a southwest section and mosaic all six tiles into the final DEM.
7. Add the final GeoTIFF to the active map.

## Technical details

| Property | Configuration |
| --- | --- |
| Language | Python |
| Geoprocessing library | ArcPy |
| Environment | ArcGIS Pro notebook |
| Data source | Wisconsin DNR DEM from LiDAR image service |
| Spatial reference | EPSG:3071 — NAD83(HARN) / Wisconsin Transverse Mercator |
| Requested cell size | 1 meter |
| Output format | GeoTIFF |
| Mosaic pixel type | 32-bit floating point |
| Mosaic method | FIRST |
| Final input tile count | 6 |

## Notebook

[View the complete notebook](DEM_Extraction_Workflow.ipynb)

The notebook includes the extraction coordinates, geoprocessing calls and explanations of each stage. GitHub can display the code and Markdown without running ArcPy.

## Running the workflow

- Use ArcGIS Pro with access to its Python environment and ArcPy. A standalone Jupyter installation is not sufficient for this notebook as written.
- Open an ArcGIS Pro project with an active map and a dedicated project home folder. The notebook writes its GeoTIFF outputs there and overwrites matching filenames.
- Confirm internet access and availability of the source image service.
- Open the notebook in ArcGIS Pro and run the cells in order from the beginning.
- Inspect the final DEM's coverage, NoData areas, spatial reference and actual resolution before using it for analysis.

The three mosaic outputs are `WisconsinDells_DEM.tif`, `WisconsinDells_DEM_Extended.tif` and `WisconsinDells_DEM_Final.tif`. Generated raster files are not included in the repository.

## Results and limitations

The original notebook recorded successful extraction of all six sections and reported that the final mosaic was added to the map. The published copy has been cleaned of local execution outputs and has not been rerun after these documentation edits. The workflow is currently specific to ArcGIS Pro, the Wisconsin DNR service and manually defined coordinate extents. The requested cell size is not an independent verification of source data resolution.

## Potential improvements

- Accept an area of interest as an input rather than using hard-coded extents.
- Generate extraction tiles automatically based on the service's request limits.
- Add validation for output coverage, NoData and raster alignment.
- Introduce error handling and restart support for interrupted extractions.

## Data source

[Wisconsin Department of Natural Resources — DEM from LiDAR image service](https://dnrmaps.wi.gov/arcgis_image/rest/services/DW_Elevation/EN_DEM_from_LiDAR/ImageServer)

Source data remains subject to the provider's applicable terms. This repository contains the processing workflow, not a redistribution of the elevation dataset.

## Development note

I plan to expand on this and build it into a toolbox that will allow for an expanded use case and allows for interchanging different imagery streaming services.
