<h1>GDS-GeoMap</h1>
<p>Each app uses OSM map tiles OSM (Open Street Map). Each collection point is converted into a marker that, when clicked, pops-up a menu particular to each app type. The menu will allow a particular form to be displayed and the data can be loaded internally into the tablet database (offline). The coordinates and elevation data are collected automatically with the tablet GPS and can be edited or adjusted if necessary. After returning from the field all the collected data can be uploaded to the main database located on a remote server using the available internet connection. The app also stores all the data internally using CSV file format as a backup. The system works exclusively using Latitude-Longitude on WGS-84 datum and all conversions is handled automatically by the app during the upload process adjusting them to the defined database datum (database SRID).</p>
<p>After installing the App from the Google Play Store on your tablet and loading the basemaps and AOI start it by clicking on the app icon.</p>
<p>The database connection dialog will appear asking to fill the connection parameters. Fill all information if you are going to upload any internal data already stored in the tablet. Otherwise just select the right UTM zone, type an username and press Enter.</p>
<img width="1185" alt="Captura de Tela 2023-08-26 às 04 07 20" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7b64d773-f971-4f90-9529-ad501fb34c0a"><br><br>
<p>A map screen will appear showing your current location as a yellow person or a white triangle.</p>
<p>The app menu is displayed by sliding your finger towards the screen centre at the tablet left border.</p>
<img width="1314" alt="Captura de Tela 2023-08-26 às 04 09 09" src="https://github.com/Lanjal/GDataSystems/assets/18151972/65227e55-d536-4333-9733-2e313f454327"><br><br>
<p>Selecting New geological point will bring the following form to be completed accordingly. The latitude, longitude and elevation values are extracted from the tablet GPS at the location when the menu item is pressed.</p>
<p>Fields in pink are mandatory to have a value where hole must be unique. The fields in salmon are optional. Fields in beige are selection fields.</p>
<img width="1312" alt="Captura de Tela 2023-08-26 às 04 14 27" src="https://github.com/Lanjal/GDataSystems/assets/18151972/780be7f3-3bdd-4bf7-bb85-695ba2bd202d"><br><br>
<p>After filling the fields press insert sample and a brief “Success” message will appear. For each new geological point entered, a new marker will appear on the map screen.</p>
<p>Now, touch the point presented as a green marker to get the following dialog:</p>
<img width="1311" alt="Captura de Tela 2023-08-26 às 04 17 47" src="https://github.com/Lanjal/GDataSystems/assets/18151972/c46105a3-8d6d-4928-a7cd-93edf586ee10"><br><br>
<p>Select Enter Rock Sample and Press OK. The following form will appear:</p>
<img width="1313" alt="Captura de Tela 2023-08-26 às 04 28 34" src="https://github.com/Lanjal/GDataSystems/assets/18151972/1ed9d1dc-7fc3-4d85-82d0-e9e716593a30"><br><br>
<p>Select Enter Additional Data and Press OK. The following form will appear:</p>
<img width="1313" alt="Captura de Tela 2023-08-26 às 04 29 54" src="https://github.com/Lanjal/GDataSystems/assets/18151972/e26d32c7-da9f-48d2-bb62-92ba6c6626fb"><br><br>
<p> Use Edit Rock Sample or Edit Additional Data to edit the data already entered.</p>
<p>The background map can be changed to the previously loaded map using Select base map menu item.Choose a map from the options presented accordingly with your needs.</p>
<img width="1304" alt="Captura de Tela 2023-08-26 às 04 42 03" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7a3f5316-4096-4dc4-a050-65b4361937e4"><br><br>
<p>The maps can be zoomed in during the mapping process to better locate your position and to match with more precision the planned location.</p>
<p>The data collected is uploaded to the server using the menu item Upload internal points to server. Prior to upload the data make sure that you have entered the correct credentials when you started the App (username, password, host, database name and SRID).</p>
<p>The following screen message is displayed and note that automatically three CSV files are saved internally with the data collected (geopoint, sample and additional).</p>
<img width="1313" alt="Captura de Tela 2023-08-26 às 04 34 35" src="https://github.com/Lanjal/GDataSystems/assets/18151972/e91c6691-52e0-4e14-85b3-4b81b4557675"><br><br>
<p>If you entered wrong credentials a message  will be displayed:</p>
<p><b>Connection Error</b></p>
<p>If a duplicate or problem occur during the upload you will get the following message :</p>
<p><b>Error Uploading Data</p></b>
<p> But, if everything goes OK, the following message will be displayed:</p>
<p><b>Data Uploaded</p></b>
<p>To clean the internal database data select Erase internal data from the menu.</p>
<img width="1310" alt="Captura de Tela 2023-08-26 às 04 40 25" src="https://github.com/Lanjal/GDataSystems/assets/18151972/4383b3ca-4b95-4938-af70-0b81b0e3e17e"><br><br>
<p>After confirming using YES, the data will be backed-up as an internal app file and the collected data erased from the tablet.</p>