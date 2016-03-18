**Query local catalogs by astrometry**
* _Inputs:_ List of (ra, dec) tuples and an optional source_radius. RA & Dec must be in decimal degrees. Source_radius is in arcsec.
* _Outputs:_ Pandas dataframe containing the photometry for each source and a source_id column that identifies which source each observation is of. 
* _Tasks:_ 
  * Research cross-matching algorithms
    * Build 2 test catalogs of RA & Dec that are "matched". Maybe make multiple catalogs with varying source density & search radius.
    * Write code to test the speed & accuracy of cross-matching
    * Implement different algorithms
    * Determine "best" algorithm 
* _Logic/Code Framework:_ 
  * Load/Read in local catalog
  * Get RA & Dec from local catalog
  * Define source_id for each source - make dataframe containing input RA/Dec & source_id
  * Cross-match input positions with RA & Dec from local catalog using "best" algorithm
  * Create photometric table containing all observations from all sources within source_radius
  * Return photometric table and source_id table as pandas dataframes