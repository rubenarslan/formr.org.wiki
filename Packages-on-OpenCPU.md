## For researchers
Your R code runs on the OpenCPU server of the formr instance you use, so which packages you can use depends on that instance. The formr R package is always there, with the packages it needs, such as dplyr, ggplot2 and lubridate. Which others there are is up to the people who run the instance, so check before you build on one. Make a new study with only a Stop point, put this in its text and open the study with *Test Run*:

```
`r requireNamespace("ggdist", quietly = TRUE)`
```

If it shows `TRUE`, the package works there. If it shows `FALSE`, ask the people who run your formr instance to install it. Tell them its name and, if it isn't on CRAN, where it comes from.

## For maintainers
Here's some information for people who maintain the OpenCPU server of a formr instance. Researchers don't need it.

### Docker installs
If you run formr with [formr-docker](https://github.com/rubenarslan/formr-docker), the default package set is the list in [`opencpu/custom_packages_default.R`](https://github.com/rubenarslan/formr-docker/blob/main/opencpu/custom_packages_default.R). It's built into the OpenCPU image, together with the formr R package. After installing it, the image removes igraph, igraphdata, ggraph, tidygraph, sf, terra, raster and RMySQL again (see `opencpu/Dockerfile`), so these aren't available there.

To add packages of your own, list them in `opencpu/custom_packages.R` (`setup.sh` makes it from `custom_packages.R.example`) and run `docker compose restart opencpu`. The image also removes duplicates of OpenCPU's own packages for you (`opencpu/clean_up_duplicate_packages.R`, see below for why).

### Dependencies

Some of the default packages have apt-dependencies. formr-docker's `opencpu/Dockerfile` installs the following on top of the `opencpu/base` image to build them:

```
apt-get install build-essential gfortran libboost-all-dev \
 libcairo2-dev libfontconfig1-dev \
 libgsl-dev libjpeg-dev liblapack-dev libmariadb-dev libpng-dev \
 libproj-dev libsodium-dev libssl-dev libudunits2-dev libxml2-dev mesa-common-dev \
 libglu1-mesa-dev pandoc libcurl4-openssl-dev libbz2-dev liblzma-dev \
 apparmor apparmor-profiles apparmor-utils libapparmor-dev
```

### List of Packages

On a manual install, start from the same list: run `install.packages()` on the `install_these` vector in `custom_packages_default.R`, then install the formr R package:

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
