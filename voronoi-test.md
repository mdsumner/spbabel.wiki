```R
library(deldir)

set.seed(10)
pt <- matrix(rnorm(20), ncol = 2)
dd <- deldir(pt[,1], pt[,2], dpl=list(ndx=2,ndy=2))
library(spbabel)
d <- data_frame(x_ = c(dd$dirsgs$x1, dd$dirsgs$x2), y_ = c(dd$dirsgs$y1, dd$dirsgs$y2), 
                segment_ =  rep(seq(nrow(dd$dirsgs)), 2)) %>% arrange(segment_)

d$vertex_ <- as.integer(factor(paste(d$x_, d$y_, sep = "--")))
## we need distinct vertices so we can find cycles

v <- distinct(d, vertex_) %>% select(-segment_)
seg <- select(d, segment_, vertex_)

S <- matrix(d$vertex_, ncol = 2, byrow = TRUE)
## find edges and pull out all segments that trace a border
edges1 <- logical(nrow(S))
m1 <- t(apply(rbind(gt$T[,1:2], gt$T[,2:3], gt$T[,c(1, 3)]) , 1, sort))

for (i in seq(nrow(gt$S))) {edges1[i] <- sum(rowSums(abs(m1 - matrix(sort(gt$S[i,]), ncol = 2, nrow = nrow(gt$T) * 3, byrow = TRUE))) == 0) == 1}
```