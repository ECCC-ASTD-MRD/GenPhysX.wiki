FABDEM (Forest And Buildings removed Copernicus DEM) is a global elevation map that removes building and tree height biases from the Copernicus GLO 30 Digital Elevation Model (DEM). The data is available at 1 arc second grid spacing (approximately 30m at the equator) for the globe.

== Description ==

Machine Learning is used to remove buildings and forests from the Copernicus Digital Elevation Model.
The Copernicus DEM is a Digital Surface Model (DSM) which represents the surface of the Earth including buildings, infrastructure and vegetation. This DSM is derived from an edited DSM named WorldDEM, where flattening of water bodies and consistent flow of rivers has been included. In addition, editing of shore- and coastlines, special features such as airports, and implausible terrain structures has also been applied.
GLO-30 is available on a free basis for the general public under the terms and conditions of the License.

The FABDEM dataset is licensed under a Creative Commons "CC BY-NC-SA 4.0" license and are freely available for non-commercial use.



== Uses at the CMC ==

FABDEM will be integrated into [[GenPhysX]] and used as a source of [[topography]].

== External link ==

* The [https://portal.opentopography.org/raster?opentopoID=OTSDEM.032021.4326.3 Copernicus GLO-30 DEM] 
* The [https://research-information.bris.ac.uk/ws/portalfiles/portal/314496213/Hawker_2022_Environ._Res._Lett._17_024016.pdf FABDEM Paper] (pdf)
* The [https://data.bris.ac.uk/data/dataset/25wfy0f9ukoge2gs7a5mqpq2j7 FABDEM dataset download website]

== Validation and limitations  ==

* Tiles from and surrounding 2 Countries (Armenia, Azerbaijan) are missing. 
* Not all buildings are removed (large and irregular shapes).  
