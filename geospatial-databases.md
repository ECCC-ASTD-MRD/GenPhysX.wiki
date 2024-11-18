Geospatial databases are an essential part of meteorological modeling and used for various other analysis and products generation at the CMC.


== What are geospatial databases? ==

Geospatial databases are any data that has a location in a spatial referential, such as being located on planet Earth. Spatial databases are frequently used at the [[CMC]] considering most scientific data we deal with is georeferenced. Meteorological data is intrinsically geospatial but in this case 'Geospatial databases' rather deals with all geospatial databases used at the CMC other than the meteorological ones.

All geospatial data require these two [[metadata]] elements: (1) a geographic projection (e.g. lat-long, UTM, LCC) and (2) a datum (e.g. WGS84, NAD83, NAD27). Without information on both the projection and the datum, geospatial cannot be used appropriately.


== Geospatial databases at the CMC ==

List of non-meteorological geospatial databases grouped by theme

* [[Digital Elevation Models]] (topography)
> * [[CDED1]] 50k & 250k
> * [[CDEM]]
> * [[ASTER GDEM]] (Global DEM)
> * [[SRTM-DEM]]
> * USGS's [[GTOPO30]]
> *  [[NED]]

* Vegetation and [[land use land cover]]
> * [[USGS-GLCC]]
> * [[GlobCover]] LC v2.1
> * [[CCRS LC 2005]]
> * [[EOSD]]
> * [[NLCD]]
> * [[BELD3]]
> * [[CORINE]]
> * [[Land Cover, circa 2000-Vector]]
** Urban:
> * [[UrbanX]]
> * [[CUrLUS]]

* Soil (these are not the real dataset names, but rather how there are designated at the CMC)
> * [[USDA]]
> * [[AGRC]]
> * [[FAO]]

* Other
> * Canada-wide 1:50k vector layers: [[CanVec]]
> * Canada-wide 1:50k basemaps: [[Toporama]], [[CanTopo]] and [[CanMatrix]]
> * [3D buildings]] of Canadian cities
> * [[Land-Water Mask]]
> * [[OpenStreetMap]] world-wide LULC up to the urban scale
> * [[Frontières politiques|World political borders]]
> * [[Codes postaux|Postal codes]] for Canada
> * [[StatCan Census]]
> * The [http://www.naturalearthdata.com/ Natural Earth] public domain basemaps (not currently in use at CMC)

* Air quality observations
> * All observations are stored in a [[PostGIS]] database as points with attributes.
> * Validated observations from NAPS
> * Canada
> * 2006 on-line, older data available if need be
> * O<sub>3</sub>
> * NO<sub>2</sub>
> * PM<sub>2.5</sub>
> * PM<sub>10</sub>
> * A few other chemical species are available
> * Real-time observations
> * Canada
> * Since June 2007
> * O<sub>3</sub>
> * <sub>2</sub>
> * PM<sub>2.5</sub>
> * PM<sub>10</sub>
> * United-States of America
> * Since June 2007
> * <sub>3</sub>
> * PM<sub>2.5</sub>
> *  PM<sub>10</sub>

