<h1>GDS-StreamSed App</h1>
<p>Each app uses OSM map tiles OSM (Open Street Map) with the programmed sampling points on it. Each collection point is converted into a marker that, when clicked, pops-up a menu particular to each app type. The menu will allow a particular form to be displayed and the data can be loaded internally into the tablet database (offline). The coordinates and elevation data are collected automatically with the tablet GPS and can be edited or adjusted if necessary. After returning from the field all the collected data can be uploaded to the main database located on a remote server using the available internet connection. The app also stores all the data internally using CSV file format as a backup. The system works exclusively using Latitude-Longitude on WGS-84 datum and all conversions is handled automatically by the app during the upload process adjusting them to the defined database datum (database SRID).</p>
<p>After installing the App from the Google Play Store on your tablet and loading the basemaps and AOI start it by clicking on the app icon.</p>
<p>The database connection dialog will appear asking to fill the connection parameters. Fill all information if you are going to upload any internal data already stored in the tablet. Otherwise just select the right UTM zone, type an username and press Enter.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 00 42" src="https://github.com/Lanjal/GDataSystems/assets/18151972/449bb90f-e6ec-4558-ac96-398426e1cc18"><br><br>
<p>The following map screen will appear showing your current location as a yellow person or a white triangle.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 02 04" src="https://github.com/Lanjal/GDataSystems/assets/18151972/215bec85-e18f-4d02-8983-08575b6e5f37"><br><br>
<p>The app menu is displayed by sliding your finger towards the screen centre at the tablet left border.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 04 04" src="https://github.com/Lanjal/GDataSystems/assets/18151972/1614007c-f531-41be-9adb-5c24909ba9ef"><br><br>
<p>Selecting New sampling point will bring the following form to be completed accordingly. The latitude, longitude and elevation values are extracted from the tablet GPS at the location when the menu item is pressed.</p>
<p>Fields in pink are mandatory to have a value where sample and point must be unique and depth grater than 0. The fields in salmon are optional and fields in beige are multiple choice drop boxes.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 03 04" src="https://github.com/Lanjal/GDataSystems/assets/18151972/adccb461-86a7-43a9-829e-43393a0dc558"><br><br>
<p>After filling the fields press insert sample and a brief “Success” message will appear. For each new sampling point entered, a new marker will appear on the map screen.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 05 27" src="https://github.com/Lanjal/GDataSystems/assets/18151972/503fed5b-2ae6-4b8b-8c1d-b8c4b3e0bf02"><br><br>
<p>Now, touch the point presented as a green marker to get the following dialog:</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 07 01" src="https://github.com/Lanjal/GDataSystems/assets/18151972/85f036a5-dbf1-4958-a10b-88f598e961f1"><br><br>
<p>Press OK.The following form with the data that was already entered in this point will appear for editing or deletion.</p>
<p>Right after editing the map screen with the "Success" notification will be displayed. If you perform the deletion of the point the related marker and its data will disappear.</p>
<p>The background map can be changed to the previously loaded map using Select base map menu item.Choose a map from the options presented accordingly with your needs.</p><p>The maps can be zoomed in during the sampling process to better locate your position and to match with more precision the planned location already included on the base maps.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 14 48 15" src="https://github.com/Lanjal/GDataSystems/assets/18151972/953f4454-3dee-4415-ab2a-54b0b38e5bc8"><br><br>
<p>Base map</p>
<img width="1183" alt="Captura de Tela 2023-08-16 às 14 49 39" src="https://github.com/Lanjal/GDataSystems/assets/18151972/6ee864c2-5866-47bd-a1d2-9b0778e047dc"><br><br>
<p>Satellite Image map</p>
<img width="1187" alt="Captura de Tela 2023-08-16 às 14 51 32" src="https://github.com/Lanjal/GDataSystems/assets/18151972/bc625752-1ac2-421a-b2e6-f35a6640e2cc"><br><br>
<p>Topographic map</p>
<img width="1184" alt="Captura de Tela 2023-08-16 às 14 54 23" src="https://github.com/Lanjal/GDataSystems/assets/18151972/75cabb2f-7579-467c-888a-97bc1d7c6f09"><br><br>
<p>Targeting map</p>
<img width="1182" alt="Captura de Tela 2023-08-16 às 14 56 18" src="https://github.com/Lanjal/GDataSystems/assets/18151972/a51267bf-79d4-4388-8ba3-d3da95c336fa"><br><br>
<p>Geological map</p>
<img width="1185" alt="Captura de Tela 2023-08-16 às 14 57 10" src="https://github.com/Lanjal/GDataSystems/assets/18151972/10fb7534-661c-4e91-93b4-c14d56f1be60"><br><br>
<p>Geophysical map</p>
<img width="1183" alt="Captura de Tela 2023-08-16 às 14 58 16" src="https://github.com/Lanjal/GDataSystems/assets/18151972/37519924-cb20-4a31-906a-e19ac4c5ea68"><br><br>
<p>The data collected is uploaded to the server using the menu item Upload internal points to server. Prior to upload the data make sure that you have entered the correct credentials when you started the App (username, password, host, database name and SRID).</p>
<p>The following screen message is displayed and note that automatically a CSV file is saved internally with the data collected.</p>
<img width="1185" alt="Captura de Tela 2023-08-16 às 20 11 01" src="https://github.com/Lanjal/GDataSystems/assets/18151972/649840ab-890e-49b4-b809-56f19008cb36"><br><br>
<p>If you entered wrong credentials the following message (Connection Error) will be displayed:</p>
<img width="1185" alt="Captura de Tela 2023-08-16 às 20 12 22" src="https://github.com/Lanjal/GDataSystems/assets/18151972/3bbc0e51-b601-43ff-99a0-5a6a2e4549d0"><br><br>
<p>If a duplicate or problem occur during the upload you will get the following message (Error Uploading Data):</p>
<p> But, if everything goes OK, the following message will be displayed (Data Uploaded):</p>
<img width="1185" alt="Captura de Tela 2023-08-16 às 20 13 24" src="https://github.com/Lanjal/GDataSystems/assets/18151972/17b1f6c8-1f71-494a-abb3-d528f975e446"><br><br>
<p>To clean the internal database data select Erase internal data from the menu.</p>
<img width="1183" alt="Captura de Tela 2023-08-16 às 20 14 11" src="https://github.com/Lanjal/GDataSystems/assets/18151972/0cfb58b4-8608-426e-84c5-a352b8708335"><br><br>

<p>After confirming using YES, the data will be backed-up as an internal app file and the collected data erased from the tablet.</p>

