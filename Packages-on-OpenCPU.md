## For researchers
Your R code runs on the OpenCPU server of the formr instance you use, so which packages you can use depends on that instance. The formr R package is always there, with the packages it needs, such as dplyr, ggplot2 and lubridate. Which others there are is up to the people who run the instance, so check before you build on one. Make a new study with only a Stop point, put this in its text and open the study with *Test Run*:

```
`r requireNamespace("ggdist", quietly = TRUE)`
```

If it shows `TRUE`, the package works there. If it shows `FALSE`, ask the people who run your formr instance to install it. Tell them its name and, if it isn't on CRAN, where it comes from.

## For maintainers
Here's some information for people who maintain the OpenCPU server of a formr instance. Researchers don't need it.

### Which packages to install
Install the packages the researchers on your instance need, and the formr R package, which formr's R code relies on. If your instance runs on formr's Docker deployment, it comes with a default set of packages, and you can add your own to that deployment's package list.

### Dependencies

Some common packages need system libraries to build. On top of the `opencpu/base` image, these cover the usual ones:

```
apt-get install build-essential gfortran libboost-all-dev \
 libcairo2-dev libfontconfig1-dev \
 libgsl-dev libjpeg-dev liblapack-dev libmariadb-dev libpng-dev \
 libproj-dev libsodium-dev libssl-dev libudunits2-dev libxml2-dev mesa-common-dev \
 libglu1-mesa-dev pandoc libcurl4-openssl-dev libbz2-dev liblzma-dev \
 apparmor apparmor-profiles apparmor-utils libapparmor-dev
```

### Installing them

Install the packages with `install.packages()`, then the formr R package:

```r
remotes::install_github("rubenarslan/formr")
```


There is a [bug in OpenCPU](https://github.com/opencpu/opencpu/issues/291) where we can get an "unloading error"
when updating packages that are part of the core OpenCPU set.
Therefore, we should always run the following to remove dupes.

## An old package could hide in any library

```r
.libPaths(c( "/usr/local/lib/opencpu/site-library", 
						 "/usr/local/lib/R/site-library",
						 "/usr/lib/R/site-library",
						 "/usr/lib/R/library",   
						"/usr/lib/opencpu/library"  ))
```

## Get a list of duplicated packages

```r
library(tidyverse)
pkgs <- installed.packages()
pkgs <- as.data.frame(pkgs)

dupes <- pkgs %>% select(Package, Version, LibPath) %>% 
	group_by(Package) %>% 
	filter(n_distinct(Version, na.rm = TRUE) > 1) 
```

## Check which version is installed in which library

```r
dupes %>% 
	spread(LibPath, Version) %>% 
	knitr::kable()
```


## Remove any duplicates which older versions
```r
dupes %>% 
	group_by(Package) %>% 
	arrange(desc(Version)) %>% 
	filter(Version != first(Version)) %>% 
	purrr::pmap(~ remove.packages(..1, ..3))
```
