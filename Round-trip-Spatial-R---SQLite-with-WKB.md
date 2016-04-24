
The possibility of serializing and de-serializing from WKB seems under-used in R. It's a tricky format to parse efficiently, but the `wkb` package (on CRAN since 28-Feb-2015) makes it very simple to use. 

Here we create a simple table with R's Spatial geometry stored as WKB in SQLite. In a real DB, this column format can be created a native "Geometry type" with SQL functions (in Manifold it is CGeomWKB, and PostGIS I believe it is ST_AsBinary). 


Create a dummy data set to read from. 


```r
## create a table with raw WKB
library(maptools)
data(wrld_simpl)
world <- as.data.frame(wrld_simpl)
library(wkb)
world$wkb <- writeWKB(geometry(wrld_simpl))

## write this table to sqlite
library(dplyr)
spdb <- src_sqlite("spdb.sqlite3", create = TRUE)
wrld <- copy_to(spdb, world, temporary = FALSE, indexes = list("FIPS"))
```



Read back in with tbl on the table name, with SQL, and with dplyr verbs


```r
## 1. 
tbl(spdb, "world")
```

```
## Source: sqlite 3.8.6 [spdb.sqlite3]
## From: world [246 x 12]
## 
##     FIPS  ISO2  ISO3    UN                NAME   AREA  POP2005 REGION
##    (chr) (chr) (chr) (int)               (chr)  (int)    (dbl)  (int)
## 1     AC    AG   ATG    28 Antigua and Barbuda     44    83039     19
## 2     AG    DZ   DZA    12             Algeria 238174 32854159      2
## 3     AJ    AZ   AZE    31          Azerbaijan   8260  8352021    142
## 4     AL    AL   ALB     8             Albania   2740  3153731    150
## 5     AM    AM   ARM    51             Armenia   2820  3017661    142
## 6     AO    AO   AGO    24              Angola 124670 16095214      2
## 7     AQ    AS   ASM    16      American Samoa     20    64051      9
## 8     AR    AR   ARG    32           Argentina 273669 38747148     19
## 9     AS    AU   AUS    36           Australia 768230 20310208      9
## 10    BA    BH   BHR    48             Bahrain     71   724788    142
## ..   ...   ...   ...   ...                 ...    ...      ...    ...
## Variables not shown: SUBREGION (int), LON (dbl), LAT (dbl), wkb (chr)
```

```r
## 2. native in the db
nx <- tbl(spdb, sql('SELECT [NAME], [wkb], [FIPS]FROM [world] WHERE [ISO3] = "AUS" OR [FIPS] = "GY"'))

## 3. or translated from verbs in R
dx <- tbl(spdb, "world") %>% 
  dplyr::filter(ISO3 == "AUS" | FIPS == "GY") %>% 
  dplyr::select(NAME, wkb, FIPS) %>% collect()
```

Restore to sp. Note that we have lost the projection information (in a just world it would live in the WKB but it does not). 


```r
# restore to sp
library(raster) ## for nice printing
SpatialPolygonsDataFrame(wkb::readWKB(dx$wkb), dplyr::select(dx, -wkb) %>% as.data.frame())
```

```
## class       : SpatialPolygonsDataFrame 
## features    : 2 
## extent      : -61.38972, 159.1019, -54.74973, 8.535276  (xmin, xmax, ymin, ymax)
## coord. ref. : NA 
## variables   : 2
## names       :      NAME, FIPS 
## min values  : Australia,   AS 
## max values  :    Guyana,   GY
```


This approach is used in the [manifoldr](https://github.com/mdsumner/manifoldr) package to read drawing layers from Manifold sources via ODBC. 