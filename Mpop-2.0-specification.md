# Mpop 2.0 functional specification

## Scenarios

### Scenario 1: Interactive usage for scientific prototyping
The installation of mpop 2 should be as easy as `pip install mpop2`. All the necessary dependencies should be installed, and a list of possible extensions and how to install the extensions would be nice to have (ie optional dependencies).
The scientific user explores the data and prototypes new algorithms. It needs access not only to the calibrated data, but also to the raw data and probably a majority of the metadata. The user would work with data locally, and it has to be easy to tell mpop 2 where the data is. Providing filename templates or editing config file before starting working is a pain, so it should be avoided.

To load the data should be a simple 1-step procedure. At load time, the user provides the data and metadata he/she needs, and if some items are unavailable/unaccessible, the user should be informed in a gentle but clear way (ie. no crash). The data and metadata available from the file have to be explorable, so that the user don’t need to guess what the (meta)data is called.

Loading the data should allow for loading small excerpts at the time, so that just an given area is covered.

The data container (scene) should be able to have different versions of the same band (different resolutions, calibrations, satellite/sensors).

In order to process the data, the basic array operations need to be available to the user in a non-cumbersome way (eg arithmetic operations). When combining datasets, the relevant metadata should be kept, while the irrelevant one should be removed (eg wavelength should not be present in the result of `band 0.6um + band 0.8um`).

Available composites for a given sensor/platform should be available from the command line.

Visualization of the data is important and should be an easy one-line, like eg `show(my_dataset)`. In a similar way, saving the data to disk should be simple, for example `save(dataset, filename)`, with sensible defaults provided depending on the filename extension (eg. geotiff for `.tif`, netcdf for `.nc`). Saving several datasets at once would be nice to have.

Resampling of the dataset should be easily available, with sensible defaults. The list of available resampling methods should be available from the command line.

Coastline/graticule overlay should also be easy.

Memory footprint should be as small as possible, since the user will most likely run on a desktop computer.

### Scenario 2: as a lib in P2G

### Scenario 3: as a lib in trollduction

For the installation, mpop should be automatically installable and available from a standard place, like pypi. Fresh releases should be available with new feature short after they come out.

The memory footprint of mpop have to be stable since the python process can be running for long periods of time.

Reading the data should close the files properly as soon as the data is read.

The metadata of the datasets need to be available at save time in order to be able to save files given file patterns. The resulting filename should be available for easy copy/linking to other places.

Updates to non-core parts (eg. product configs, new composites) should be doable without restarting so that operational production is not interrupted.

### Scenario 4: migration from mpop 1

Documentation/script on how to migrate custom readers to mpop 2 should be available
Documentation/script on how to migrate custom composites to mpop 2 should be available.

## Non goals
This version will *not* support the following:

 * backward compatibility for mpop 1


