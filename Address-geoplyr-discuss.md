---
title: "Ideal Spatial R"
author: "Michael Sumner"
date: "1 April 2016"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

Quick answers to https://github.com/ropenscilabs/geoplyr/blob/master/ideal_mockups.Rmd

Discussion prompted at: https://github.com/ropensci/unconf16/issues/22

# Ideal Spatial mockups

## Read in shapefiles

Read in shapefiles by specifying just the folder path (no layers) into R object
```{r, eval=FALSE}

raster::shapefile("/path/to/file.shp")         ## read

raster::shapefile(Sp_obj, "/path/to/file.shp") ## write
```

## Read from geojson into R object

Covered by `?geojsonio::geojson_read` ? 

## Read from WKT into R object

Covered by `?rgeos::readWKT`

##  Read data from geo-enabled databases 

Read data from geo-enabled databases (ex. Postgres + PostGIS) into R object

Example from [manifoldr](https://github.com/mdsumner/manifoldr). Manifold GIS installation and project files together are an ODBC-enabled geo-enabled database.  This uses wkb package to parse the binary blob, and otherwise SQL queries can obtain the projection etc. (Manifold's geometry binary store the projection with the blob, for easy transferability - but that's another story.)

```{r}
## extensions we need
library(wkb)    ## for parsing WKB blobs as Spatial R objects
library(sp)     ## Spatial R objects
library(RODBC)  ## ODBC in R
library(raster) ## just for nice print methods for sp objects
library(manifoldr)
## open a connection to a map file
## original  file has Local Scale 0.0001, so I use a modified copy "Provinces_"
con <- odbcConnectManifold("E:\\ManifoldDVD\\Data\\World\\Medium Resolution\\World Provinces.map")
## list the available tables if needed
##sqlTables(con)

## read in just the ID and the Geom (I) as WKB 
## (Manifold's Geom includes the CRS so we cast to OGC using CGeomWKB)
## remember this is just a data.frame
ProvincesGeom <- sqlQuery(con, "SELECT [ID], [Country], [Province], CGeomWKB(Geom(ID)) AS [geom] FROM [Provinces_] WHERE [Longitude (I)] > 100 AND [Latitude (I)] < 0")
## get the CRS (somehow)
## . . .
close(con)

## construct an R spatial object from the raw geometry
## this is just SpatialPolygons/Lines/Points (what happens to mixed geom layers?)
Rsp <- readWKB(ProvincesGeom$geom)
## reconstruct our original layer
Countries <- SpatialPolygonsDataFrame(Rsp, subset(ProvincesGeom, select = c("ID", "Country", "Province")))

```

## Objects for spatial data

I see this as pretty simple, just add a wkt or wkb column to a data frame? It certainly simplifies the Spatial model, and could work with judicious use of converters in rgeos and wkb packages. The hard work is in the choices, do you class the data.frame or just use it loosely 

The projection could be added as an attribute (strictly should be an attribute of the geometry object itself, or enforce transformation to a single-projection data frame). 

Something like . . .

```{r,eval=FALSE}
library(maptools)
data(wrld_simpl)

df <- as.data.frame(wrld_simpl)
wkt <- character(nrow(df))
for (i in seq(nrow(wrld_simpl))) wkt[i] <- rgeos::writeWKT(wrld_simpl[i, ])
     
attr(df, "crs") <- proj4string(wrld_simpl)
attr(df, "wktname") <- "wkt"
## now write methods for dealing with this spatially . . 

as_Spatial.wksp <- function(x, ...) {
  objects <- lapply(x[[attr(x, "wktname")]], rgeos::readWKT)
  x <- NULL
  ## pseudocode . . .
  SpatialPolygonsDataFrame(objects, x)
}
class(df) <- c("wksp", "data.frame")
plot.wksp <- function(x, ...) {
  plot(as_Spatial(x)) 
}
```

## Manipulation of spatial data

[spbabel](https://github.com/mdsumner/spbabel) shows a way to write methods for the dplyr verbs. 


Summarise: maybe just union the groupings? Options for union/intersection/difference ??  

Union/intersection etc. are pretty straigtforward I think using analogues from rgeos.

Project/reproject is eminently pipeable



Geoaxe kind of thing: 

```R
library(maptools)
data(wrld_simpl)
library(spbabel)
w <- wrld_simpl %>% filter(NAME %in% c("Australia",  "New Zealand"))
plot(w)
wtab <- sptable(w)
xy <- rgdal::project(wtab %>% dplyr::select(x_, y_) %>% as.matrix(), "+proj=laea +lon_0=160 +ellps=WGS84")
sptable(w) <- wtab %>% mutate(x_ = xy[,1], y_ = xy[,2])
proj4string(w) <- CRS("+proj=laea +lon_0=160 +lat_0=-40 +ellps=WGS84")
bufext <- function(e1, e2) {
  if (e2 == 0) return(e1)
  x <- e1     ## input object that has extent()
  chunk <- e2 ## rounding chunk
  num0 <- c(xmin(x), xmax(x), ymin(x), ymax(x))

  extent(    c((num0[c(1L, 3L)] %/% chunk) * chunk, 
               (num0[c(2L, 4L)] %/% chunk) * chunk + chunk)[c(1, 3, 2, 4)])

}
plot(w)
library(raster)
g <- rasterToPolygons(raster(bufext(w, 2e5), res = 2e5, crs = projection(w)), n = 4)
#g <- rasterToPolygons(raster(bufext(w, 5), res = 5, crs = projection(w)))

plot(g, add = TRUE)

gint <- intersect(w, g) 
gtab <- sptable(gint)
gtab$NAME <- as.character(gint$NAME[gtab$object_])
library(ggplot2)
ggplot(gtab) + aes(x_, y_, group = branch_, fill = NAME) + geom_polygon() + geom_path(col = "black")

ggplot(gtab) + aes(x_, y_, group = branch_, fill = object_) + geom_polygon()  + geom_path(col = "black")


reproj <- function (tbl, crs = NULL, cnames = c("x_", "y_")) 
{
  source <- 
  xy <- rgdal::project(as.matrix(dplyr::select_(.data, x, y)), crs)
  mutate_(.data, x_ = xy[,1], y_ = xy[,2])
}
```