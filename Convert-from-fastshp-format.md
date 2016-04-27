## Convert from fastshp

We can read the geometry-only data with [fastshp](https://github.com/s-u/fastshp), read the attribute data with `foreign` and put it back together as an `sp` object using `spFromTable`. 

```r
shpfile <- "tl_2015_us_county.shp"
dbffile <- "tl_2015_us_county.dbf"

library(fastshp)
x <- read.shp(shpfile, "table")
d <- foreign::read.dbf(dbffile)

library(dplyr)
library(spbabel)
## convert the fastshp table to spbabel form (basicaly fortify form)
## note there's no information about "island" vs "hole" in fastshp
county_sp <- x %>% as_data_frame() %>% 
  transmute(object_ = id, branch_ = part, island_ = is.numeric(object_), x_ = x, y_ = y) %>% 
  spFromTable(attr_tab = d)

## google("us county") tells me that Delaware has only 3 counties
## (https://en.wikipedia.org/wiki/List_of_United_States_counties_and_county_equivalents)
## but dplyr tells me two states have only 3
d  %>% group_by(STATEFP)  %>% summarize(n = n())  %>% filter(n == 3)
```

```
## Source: local data frame [2 x 2]
## 
##   STATEFP     n
##    (fctr) (int)
## 1      10     3
## 2      78     3
```

```r
## plots to make sure all is well
plot(subset(county_sp, STATEFP == 10))
text(coordinates(county_sp), lab = county_sp$NAME )
```

![plot of chunk unnamed-chunk-1](unnamed-chunk-1-1.png)

```r
plot(subset(county_sp, STATEFP == 78))
text(coordinates(county_sp), lab = county_sp$NAME )
```

![plot of chunk unnamed-chunk-1](unnamed-chunk-1-2.png)

```r
county_sp
```

```
## class       : SpatialPolygonsDataFrame 
## features    : 3233 
## extent      : -179.2311, 179.8597, -14.60181, 71.44106  (xmin, xmax, ymin, ymax)
## coord. ref. : NA 
## variables   : 17
## Source: local data frame [3,233 x 17]
## 
##    STATEFP COUNTYFP COUNTYNS  GEOID        NAME              NAMELSAD
##     (fctr)   (fctr)   (fctr) (fctr)      (fctr)                (fctr)
## 1       31      039 00835841  31039      Cuming         Cuming County
## 2       53      069 01513275  53069   Wahkiakum      Wahkiakum County
## 3       35      011 00933054  35011     De Baca        De Baca County
## 4       31      109 00835876  31109   Lancaster      Lancaster County
## 5       31      129 00835886  31129    Nuckolls       Nuckolls County
## 6       72      085 01804523  72085 Las Piedras Las Piedras Municipio
## 7       46      099 01265772  46099   Minnehaha      Minnehaha County
## 8       48      327 01383949  48327      Menard         Menard County
## 9       06      091 00277310  06091      Sierra         Sierra County
## 10      21      053 00516873  21053     Clinton        Clinton County
## ..     ...      ...      ...    ...         ...                   ...
## Variables not shown: LSAD (fctr), CLASSFP (fctr), MTFCC (fctr), CSAFP
##   (fctr), CBSAFP (fctr), METDIVFP (fctr), FUNCSTAT (fctr), ALAND (dbl),
##   AWATER (dbl), INTPTLAT (fctr), INTPTLON (fctr)
```
