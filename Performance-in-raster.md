There are a number of common workflows that hit performance problems in the R package raster. 

# Extract on a single layer raster is slower than for a brick

Because: 

For RasterLayer extract passes to .readCells, which is slow compared to the inMemory performance for a single-layer RasterBrick, which just indexes @data@values. 

You can see the difference in performance: 

```R
library(raster)
r <- disaggregate(raster(volcano), fact = 25)
if (fromDisk(r)) r <- readAll(r)
b <- brick(r)
if (fromDisk(b)) b <- readAll(b)

cells <- sample(ncell(r), 1e6)
 system.time(extract(r, cells))
#   user  system elapsed 
#   0.53    0.11    0.64 
 system.time(extract(b, cells))
#   user  system elapsed 
#   0.17    0.00    0.17 
```

# pre-caching cells for buffer extract

```R
library(raster)

## relatively large raster
r <- disaggregate(raster(volcano, xmn = 0, xmx = 100, ymn = 10, ymx = 150), fact = 5, method = "bilinear")
projection(r) <- "+proj=laea +ellps=sphere"
## 1e4 sample points
pts <- SpatialPoints(jitter(xyFromCell(r, sampleRandom(r, 1e4,  cells = TRUE)[, "cell"])), 
                     proj4string = CRS(projection(r)))

## extract is slow for a RasterLayer in some situations (not with buffer)
b <- brick(r)
## these take the same time, whether RasterLayer or RasterBrick
#system.time({extract(r, pts, buffer = 0.9)})
#system.time({extract(b, pts, buffer = 0.9)})

## if we need to do this many times, it makes sense to cache the cell numbers, 
## and tidy up from list-form
library(dplyr)
## this takes a while, function of n-points and buffer size
celldf <- bind_rows(lapply(extract(r, pts, buffer = 0.9, cellnumbers = TRUE), 
                           function(x) data_frame(cell = x[,"cell"])), .id = "ptid")

## extract on RasterBrick is faster with raw cells than it is with RasterLayer
## (I have reported to R Hijmans)
system.time({extract(b, celldf$cell)})
#user  system elapsed 
#0.03    0.00    0.03 

## That should be fast enough to apply to a long time series of rasters read in in a loop, or a single big stack or brick on file. file.copy(

a <- writeRaster(b, sprintf("%s.grd", tempfile())) 
lresult <- vector("list", 1000)
system.time({
  for (i in seq_along(lresult)) {
    ## simulate the process of loading from 1000 different files
    df <- celldf
    df$val <- extract(brick(filename(a)) * rnorm(1), celldf$cell)
    lresult[[i]] <- df %>% group_by(ptid) %>% summarize(val = mean(val))
  }
})
#user  system elapsed 
#216.43    7.44  225.95 

## back to dplyr for summarizing
d <- bind_rows(lresult, .id = "iteration")

## pick an iteration to visualize
r0 <- setValues(r, NA_real_)
r0[cellFromXY(r0, pts[(d %>% filter(iteration == 100))$ptid, ])] <- (d %>% filter(iteration == 100))$val

```


# Modifying layers in a RasterBrick

Paraphrasing for now . . .

" memory-based brick ... loading a 168-layer brick, removing top layer, adding a new bottom layer, took an hour. As a 3D matrix, seconds . . . a rolling weekly archive of hourly rasters that could be rapidly drilled at a location "

Need more info on what was being done here
"including forays into parallel processing, Rcpp and tools for dealing with stupid-big matrices"