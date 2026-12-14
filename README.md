# Electrical Utility CAD–GIS Data Conversion

**GIS Portfolio | Sri Vydehi Marni**

**Software:** AutoCAD 2026 · ArcGIS Pro

## Project overview

Bidirectional DWG to Shapefile and Shapefile to DWG conversion using a simulated electrical distribution network. The project demonstrates CAD–GIS interoperability, geoprocessing, geometry QA/QC and spatial data management.

## Project scope

Poles, transformers, overhead and underground conductors, service connections, roads and building footprints. Local training coordinates; not actual utility infrastructure.

## Project workflow

### 1. Original CAD drawing

Imported the simulated electrical distribution DWG into ArcGIS Pro to view the CAD geometry layers.

![Original CAD drawing](images/original-cad.png)

### 2. DWG to GIS feature extraction

Used Data > Export Features to separate point, polyline and polygon geometry into GIS feature classes.

![DWG to GIS feature extraction](images/dwg-to-gis.png)

### 3. Geodatabase and map output

Created feature classes in a file geodatabase and displayed exported geometry independently of the original DWG. Annotation and CAD styling may require separate handling.

![Geodatabase and map output](images/geodatabase.png)

### 4. Map documentation

Configured the Export Map pane for PDF output. The screenshot demonstrates configuration, not confirmation of a completed export.

![Map documentation](images/map-export.png)

### 5. Shapefile geometry validation

Checked shapefile headers and DBF record counts. Corrected an initial polygon export that contained polyline geometry.

![Shapefile geometry validation](images/geometry-validation.png)

### 6. Shapefile to DWG conversion

Used Export To CAD with Electrical_Points, Electrical_Lines and Electrical_Polygons_Corrected. The successful output was Electrical_Converted.dwg in DWG_R2018 format.

![Shapefile to DWG conversion](images/export-to-cad.png)

## Geometry validation results

| Dataset | Geometry | Records |
| --- | --- | ---: |
| Electrical_Points | PointZ | 66 |
| Electrical_Lines | PolylineZ | 212 |
| Electrical_Polygons_Corrected | PolygonZ | 99 |

## Technical skills

- CAD–GIS interoperability
- DWG and shapefile conversion
- File geodatabase management
- Geometry QA/QC
- Electrical utility mapping
- Spatial data management

## Outcome and limitations

The source portfolio reports that both original and converted DWG files were present in its data archive. Internal CAD geometry, attribute preservation and network connectivity were not independently validated. Record counts include drawing elements, not necessarily unique utility assets. This documentation ZIP does not contain editable DWG, shapefile or geodatabase files.

## Project resources

- [GitHub repository](https://github.com/sri4252/CAD-GIS-Electrical-Utility-Data-Conversion)
- [Original portfolio PDF](Electrical_Utility_CAD_GIS_Portfolio.pdf)
- [Word documentation](README.docx)
