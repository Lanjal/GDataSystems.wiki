<h1>Installing the plugins</h1>
<p>The plugins can be used to create sampling points associated with the Apps base maps. Here we are going to show two of them. One creates regularly spaced points inside polygons e the other creates sampling points at drainage intersections (stream sediments)</p>
<p>These two plugins, created with <a href="https://g-sherman.github.io/Qgis-Plugin-Builder/">Plugin-Builder</a>, are located under the pluginsQGIS folder . Copy them inside the folder:</p> 
<h4>Using windows OS</h4>
<pre>C:\Users\<b>username</b>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\</pre>
<h4>Using Linux OS</h4>
<pre>/home/<b>username</b>/.local/share/QGIS/QGIS3/profiles/default/python/plugins</pre>
<h4>Using OSX OS</h4>
<pre>/Users/<b>username</b>/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins</pre>
<p>The following python libraries need to be installed on your system to run the stream sediment plugin:</p>
<li>numpy     <li>pysheds      <li>osgeo     <li>shapely     <li>fiona     <li>itertools     <li>pandas     <li>geopandas 
<p>1 - Execute asw4 shell as administrator (usually located at C:\Program Files\QGIS 3.22.4)
<img width="663" alt="Captura de Tela 2023-08-15 às 14 58 45" src="https://github.com/Lanjal/GDataSystems/assets/18151972/516ead2f-11d0-4b80-a76f-ee2b1736735b">
<br><br>
<img width="694" alt="Captura de Tela 2023-08-15 às 14 59 50" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b6df1c68-1b31-4bd0-a94e-ee369a0cf2c7">
<br><br>
<p>2 – Check which library is already installed using <b>pip list</b></p>
<img width="742" alt="Captura de Tela 2023-08-15 às 15 02 07" src="https://github.com/Lanjal/GDataSystems/assets/18151972/e9da6d5b-7fdc-4950-b70c-ff2f25bbc27f">
<br><br>
<p>3 – If some or all libraries are not present in the list, install them using:</p>
<p><b>python -m pip install libraryName</b></p>
<p>After installing the libraries needed, close the terminal, start QGIS and load the grid_builder and stream_builder plugins using the menu <b>Plugins->Manage and Install Plugins</b>. 


