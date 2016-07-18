http://r-spatial.org/r/2016/07/18/sf2.html

```R
library(sf)
pt <- POINT(c(2,3))
ln <- LINESTRING(rbind(c(2,2), c(3,3), c(3,2)))
mln <- MULTILINESTRING(list(rbind(c(2,2), c(3,3), c(3,2)), rbind(c(2,1),c(0,0))))

outer = matrix(c(0,0,10,0,10,10,0,10,0,0),ncol=2, byrow=TRUE)
hole1 = matrix(c(1,1,1,2,2,2,2,1,1,1),ncol=2, byrow=TRUE)
hole2 = matrix(c(5,5,5,6,6,6,6,5,5,5),ncol=2, byrow=TRUE)
p <- POLYGON(list(outer, hole1, hole2))

pol1 = list(outer, hole1, hole2)
pol2 = list(outer + 12, hole1 + 12)
pol3 = list(outer + 24)
mp = MULTIPOLYGON(list(pol1,pol2,pol3))

unlist_matrix <- function(x) {
  bind_rows(lapply(x, as_tibble))
}

is_2recursive <- function(x) {
  is.recursive(x) & is.recursive(x[[1L]])
}

tidysf <- function(x) {
  classes <- class(x)
  x <- unclass(x)
  if (is_2recursive(x)) {
    return(bind_rows(lapply(x, unlist_matrix)))
  } 
  if (is.recursive(x)) {
    return(unlist_matrix(x))
  } 
  ## setNames based on classes
  if (is.matrix(x)) return(as_tibble(x))
  as_tibble(matrix(x, nrow = 1L))
}


tidysf(pt)
tidysf(mln)
tidysf(mp)
tidysf(ln)
```