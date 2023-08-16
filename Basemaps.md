<h1>Base Maps</h1>
<p>GDataSystems uses base maps that are loaded into the Apps with the objective to guide the process of data acquisition (sampling and drilling). 6 base maps are used by the standard Apps, but they can be customized to add more base maps if necessary. The basic set consists of:</p>
<li>Base Map – Local cartography
<li> Image Map – Medium resolution images
<li> Topography – topographic map and elevation contour lines
<li> Targeting Map – Satellite composition or classification map
<li> Geological Map – Basic geological and structural map
<li> Geophysical Map – Geophysical data

<p>Area of Interest (AOI or Project Area or tenement or claim) shapefile is also part of the data loaded into GDataSystems.</p>

<p>The following instructions will show how to create each one of these base maps and were to load them on your tablet loaded with one or more of these Apps: GDS-Soil, GDS-StreamSed and GDS-Auger.</p>

<p>OSM uses latlong coordinate system, so we must create the AOI shapefile and the base map tiles using this coordinate system (4326).</p>

<p>All the maps created can be accessed offline since they are loaded inside the tablet.</p>

<h3>AOI</h3>

<p>The area of interest polygon can be loaded into the app, and it should be exported as polyline and converted to latlong (WGS84). This can be done by selecting the <b>Save features as…</b> tool.</p>

<img width="425" alt="Captura de Tela 2023-08-15 às 16 29 02" src="https://github.com/Lanjal/GDataSystems/assets/18151972/6bc0c69c-9d1e-459f-82f1-88aa9979ec99"><br><br>
<p>Fill the parameters as displayed bellow:</p>
<img width="425" alt="Captura de Tela 2023-08-15 às 16 30 46" src="https://github.com/Lanjal/GDataSystems/assets/18151972/9d0251ee-b8e5-4e9d-a36b-5970100e3a9b"><br><br>
<h3>Base Map</h3>
<p>This base map includes the cartographic (OSM) data, the sampling points and the interpreted drainage. The MBTiles tool can be accessed following <b>Processing Tools-&gt;Vector Tiles-&gt; Generate XYZ Tiles (MBTiles)</b>.</p> 
<img width="700" alt="Captura de Tela 2023-08-15 às 16 38 20" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b662828e-1f52-4a77-808f-7da44b7e26be"><br><br>
<p>The MBTiles tool requests a series of parameters. Usually, they are minimum zoom of 8, maximum zoom of 16, Extent using the map canvas extent (adjust the canvas), DPI of 96 and the file name to create that must be saved it somewhere using the name <b>Basemap.mbtiles</b></p>
<img width="700" alt="Captura de Tela 2023-08-15 às 16 40 42" src="https://github.com/Lanjal/GDataSystems/assets/18151972/6aaa9560-c8b1-4bc5-aecd-1da8fbf35f24"><br><br>
<p>After processing, the Map Tile is created.</p>
<h3>Image Map</h3>
<p>Repeat the procedure by turning on the image layer.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 16 44 52" src="https://github.com/Lanjal/GDataSystems/assets/18151972/161b3993-9cc8-4f86-ac09-f0b60c453d44"><br><br>
<p>Name the output file <b>Imagemap.mbtiles</b>.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 16 46 45" src="https://github.com/Lanjal/GDataSystems/assets/18151972/1d7cc33a-1df8-4f4c-8773-d060aab2dee5"><br><br>
<h3>Topography Map</h3>
<p>Repeat the procedure by turning on the DEM, hill shade and contour layers.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 16 50 33" src="https://github.com/Lanjal/GDataSystems/assets/18151972/f3e3ba6b-60e4-4736-b4bb-6e261a90f14b"><br><br>
<p>Name the output file <b>Topomap.mbtiles</b>.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 16 51 50" src="https://github.com/Lanjal/GDataSystems/assets/18151972/0e984689-9247-4592-bf18-7f857c96d82c"><br><br>
<h3>Targeting Map</h3>
<p>Repeat the procedure by turning on the targeting class and hill shade layers.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 00 13" src="https://github.com/Lanjal/GDataSystems/assets/18151972/e27d3f60-810e-4541-9053-2ad9253bfa05"><br><br>
<p>Name the output file <b>Targetingmap.mbtiles</b>.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 01 28" src="https://github.com/Lanjal/GDataSystems/assets/18151972/a571341d-9312-48ac-9e4c-d0098869f50a"><br><br>
<h3>Geological Map</h3>
<p>Repeat the procedure by turning on the geological map and hill shade layers.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 05 35" src="https://github.com/Lanjal/GDataSystems/assets/18151972/69c705ef-b70a-4c72-8da8-9758e30e8e53"><br><br>
<p>Name the output file <b>Geologymap.mbtiles</b>.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 06 45" src="https://github.com/Lanjal/GDataSystems/assets/18151972/4dbfc135-6132-4d3f-a85d-3120ebade571"><br><br>
<h3>Geophysical Map</h3>
<p>Repeat the procedure by turning on the geophysical and hill shade layers.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 22 48" src="https://github.com/Lanjal/GDataSystems/assets/18151972/3453114f-9590-4311-ab2a-b05a083607f7"><br><br>
<p>Name the output file <b>Geophysicmap.mbtiles</b>.</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 24 21" src="https://github.com/Lanjal/GDataSystems/assets/18151972/86d27889-f890-4457-8031-186c557820e8"><br><br>
<p>There is no limitation on the number of base maps created for each App, but a customization will be necessary for every demand.</p>

<p>The standard App will have the following base maps using their respective mbtiles file names:</p>
<li>Base Map 		– 	Basemap.mbtiles
<li>Image Map 		– 	Imagemap.mbtiles
<li>Topography	 	– 	Topomap.mbtiles
<li>Targeting Map	 	– 	Targetingmap.mbtiles
<li>Geological Map 	– 	Geologymap.mbtiles
<li>Geophysical Map 	– 	Geophysicmap.mbtiles


<p>The support files created above (mbtiles) and the four AOI files (<b>AOI.shp, AOI.dbf, AOI.prj and AOI.shx</b>) must be loaded into the app application folder usually located at: </p>

<p><b>yourTablet</b>\Internal Storage\Android\data\com.gdatasystems_gds_soil\files\</p>

<p>and/or</p>

<p><b>yourTablet</b>\Internal Storage\Android\data\com.gdatasystems_gds_streamsed\files\</p>
<p>and/or</p>

<p><b>yourTablet</b>\Internal Storage\Android\data\com.gdatasystems_gds_auger\files\</p>
<img width="700" alt="Captura de Tela 2023-08-15 às 17 35 04" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7a320d5f-a7f0-4c13-9242-1854a6e92f12"><br><br>



