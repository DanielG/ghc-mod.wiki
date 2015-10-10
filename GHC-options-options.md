At the moment ghc-mod merges all the options from the various targets into one, which is then cached against each target.

Something to consider is that the ModSummary produced by GHC `depanal` contains the `DynFlags` used to load that module, which are then used when it is loaded.

So if `depanal` can be run, all that needs to be stored is the `ModSummary` info. Maybe.