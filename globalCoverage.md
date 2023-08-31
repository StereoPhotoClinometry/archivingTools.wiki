C Global Coverage, update to coverage and designed to work like globalStat
C	Reports out how many landmarks over the surface
C  Reports (in matrix) the best GSD for that grid/box
C		Limb check was removed
C		This only displays maplets with images


== Overview ==
 * Creates a 360x180 grid.  It samples all the landmarks and identifies which grids they cover.  Outputs both number of landmarks and the best GSD for that grid.

== Setup ==
 * Standard SPC directory

== Input ==
 * Minimum and maximum GSD for the landmarks to be considered [in km]



== Output ==
 * Best GSD in ASCII matrix
 * Number of maplets for each grid element in ASCII matrix



