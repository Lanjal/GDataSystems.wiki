<h1>Stream_Builder Plugin</h1>
<p>Note - this plugin is not working with QGIS running on Mac-OSX due to a problem with the pyshed library.</p>
<p>To extract drainage junction points for stream sediment sampling a DEM in WGS84 Lat-Long covering the Project area will be necessary.</p>
<img width="970" alt="Captura de Tela 2023-08-15 às 15 32 26" src="https://github.com/Lanjal/GDataSystems/assets/18151972/c3f48ac7-4e61-48d5-83c2-85b3992f16f8"><br><br>
<p>This plugin will assist you in creating sampling points at any drainage junction that will assist you during the stream sediment sampling process. Start it up from the Plugin menu.</p>
<img width="906" alt="Captura de Tela 2023-08-15 às 15 33 29" src="https://github.com/Lanjal/GDataSystems/assets/18151972/2366aed0-f075-4240-927b-7db9cb10cb36"><br><br>
<p>To start the processing a final catchment point must be selected and should trace back to the entire Project area. Sometimes this catchment point is outside the Project area. Just right click the image to get the catchment point coordinates (it must be lat-long format).</p>
<img width="899" alt="Captura de Tela 2023-08-15 às 15 35 09" src="https://github.com/Lanjal/GDataSystems/assets/18151972/22036f78-1fae-43fa-8985-31b13a08d65c"><br><br>
<p>Run the plugin using the parameters necessary: catchment point coordinates and maximum value at the catchment and minimal value.</p>
<img width="679" alt="Captura de Tela 2023-08-15 às 15 35 59" src="https://github.com/Lanjal/GDataSystems/assets/18151972/770d53bc-fdd8-4a0d-8265-58c6c432a3cf"><br><br>
<p>After executing the plugin, the following message will appear:</p>
<img width="474" alt="Captura de Tela 2023-08-15 às 15 36 49" src="https://github.com/Lanjal/GDataSystems/assets/18151972/dcd7f2d0-08c7-4ce2-b187-1c8f96489639"><br><br>
<p>The result will be the drainage system interpreted by pyShed and the drainage junction points.</p>
<img width="1026" alt="Captura de Tela 2023-08-15 às 15 37 59" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7805d619-5fbb-4794-86cc-6b2a7f7cb9be"><br><br>
<p>The resulting sampling points can be clipped using the project polygon if necessary. You can do this using <b>Vector-&gt;Geoprocessing Tools-&gt;Clip…</b> menu item.</p>
<img width="1007" alt="Captura de Tela 2023-08-15 às 15 40 40" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7e857f3f-5712-4da1-926f-dc03d05ac789"><br><br>
<p>This file will be used during the creation of base maps that will integrate the apps.</p>
