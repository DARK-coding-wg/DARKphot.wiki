Welcome to the DARKphot wiki!




# Wiki guidelines
Guide for markdown:
* Guide: https://guides.github.com/features/mastering-markdown/
* Basics: https://help.github.com/articles/markdown-basics/
* github flavored extensions: https://help.github.com/articles/github-flavored-markdown/




# Coding guidelines

[Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)

[PEP 0008 Style Guide](https://www.python.org/dev/peps/pep-0008/#documentation-strings)

[Docstring Explanation](https://www.python.org/dev/peps/pep-0257/)

1. Commenting
1. Naming
1. Refactoring


# Product Backlog
## Prioritized List
1. Retrieve Data
    1. Retrieve photometric data - flux, wavelength, error 
        1. Retrieve online data based on source name
        1. Retrieve online data based on ra/dec
        1. Retrieve data from local catalogs
		1. Cross-match data from local catalogs 
	1. Combine results from both catalogs
	1. Ensure that queries are flexible enough for adding additional parameters
    1. Produce (deliverable) output of photometric data
        1. Produce output to be given to future modules for plotting & analysis
        1. Produce output that can be saved to disk
1. Add data to queries 
    1. Add astrometric data - position, positional errors, resolution
    1. Add redshift 
    1. Add filter information (zero point, aperture, etc.) to local queries
    1. Add literature references 
1. "Do something with Data"
    1. Plot SED of single source
    1. Plot SED of multiple sources
    1. Add plot of astrometry
1. Add functionality to plots 
    1. Link astrometry points and SED points
    1. Use cutout from image on local machine as background of astrometric plot
    1. Create filtering mechanism for astrometry, S/N
1. Advanced queries 
    1. Time domain information
    1. Spectral lines 
1. Produce easy to use interface
    1. Develop web interface 
    1. Develop special modules for specific groups/catalogs like LARS or COSMOS

## Organized List
### Retrieve data
1. Retrieve online data
    * Query based on astrometry
        - As a user I want to be able to download SED data from RA, Dec to have data for un-named sources
    * Query based on source name
        - As a user I want to find data for an object from its name
    * Example user stories:
        - As an astronomer working on large samples of objects I would like to be able to query photometry available in public tables for a large number of objects so that I can create a large multiband photometric catalog.	
1. Retrieve local data
    * Example user stories:
        - As a user I want to get local data
        - As a user I want to make module that can read different formats so I can access different catalogs
        - As a user with many catalogs I want to cross-match local catalogs and retrieve all relevant information for a set of sources. 
        - As a user with catalogs of physical parameters of galaxies like redshift, stellar mass, etc., I want to be able to cross-match and retrieve these properties from local catalogs. 
1. Combine local and online data
    * Example user stories:
        - As a user I want to be able to plot online data with local data
        - As someone ignorant of SEDs and observational techniques I want to play around with random object input and see an overview of data
        - As an astronomer creating my own photometry, I want to be able to compare this photometry to publicly available photometry in the same and other bands so that I can identify possible problems.
        - As a software developer I want to make our query as flexible as possible to accomodate the addition of future desired data. 

### Do something with data
1. Photometry (SED fits)
    * Data needed
        - Wavelength
        - Flux
        - Error
        - Redshift
        - Filter zeropoint
        - Filter aperture
    * Example user stories:
        - As a user I want to be able to fit templates to the SED data to detrmine the type of the object
        - As an SED fitter I need accurate information about zero points, apertures, etc. so that I can get meaningful information from SED fitting
        - As an astronomer exploring catalogs I want redshifts so that I can estimate absolute magnitudes
1. Astrometry
    * Data needed:
        - RA & Dec
        - Astrometric errors
        - Resolution
    * Example user stories:
        - As a user I would like to check if the astrometry is considered before defining the catalog to improve results
        - As a user I want to see the locations and resolution of sources in different catalogs so I can see how realistic the source matching is.
1. Images
    * Data needed	
        - Images from web
        - Images from local computer
    * Examples user stories:
        - As someone interested in source matching I want to see the locations of sources on top of an image from my computer so I can validate cross-matching
        - As a user I would like to have access to the image that gave rise to the fluxes so that I can check if there are problems with the data
1. Spectra
    * Data needed
        - Spectra
    * Example user stories:
        - As a user I want to be able to compare the type of object determined from SED and spectral fits
        - As a user I want to be able to get a list of spectral data for an object
        - As a user I would like to access spectra of the objects to get more information
1. Time-Domain 
    * Data needed
        - Time stamp for each observation
    * Example user stories:
        - As a user I would like to plot flux vs. time so that I can check for variability 	
        - As a user I want to be able to highlight datapoints within a certain time frame to see how they compare to the rest of the data
        - As a user I want to be able to compare SED fits for two epochs for the same object to see if it's changed.
1. Literature
    * Example user stories:
        - As a user I would like to easily see the abstract and/or paper that public observations come from	
        - As a user I would like to adjust what is shown by the mouse cursor. 
		
### User interface
1. Filter data
    * Example user stories:
        - As someone concerned with faint sources I want to be able to filter observations based on a S/N cut
        - As a user I want to interactively filter observations based on their astrometric data & locations on image
1. Link different plots
    * Example user stories:
        - As a user I want to see which fluxes on the SED correspond to the observations plotted in the astrometric plot
1. Modules for specific catalogs/groups
    * Example user stories:	
        - As a collaborator in LARS I want others to be able to use our product so they can retrieve information on LARS objects
1. Useful web interface
    * Example user stories:	
        - As a user unfamiliar with python I want to access the tool via a webtool so that I can still use the tool without learning a new language

### Additional functionality
1. Search by SED shape
    * Example user stories
        - As a theorist I would like to retrieve objects based on an input SED to compare their properties with those of my models