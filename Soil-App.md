<h1>GDS-Soil App</h1>
<p>Each app uses OSM map tiles OSM (Open Street Map) with the programmed sampling points on it. Each collection point is converted into a marker that, when clicked, pops-up a menu particular to each app type. The menu will allow a particular form to be displayed and the data can be loaded internally into the tablet database (offline). The coordinates and elevation data are collected automatically with the tablet GPS and can be edited or adjusted if necessary. After returning from the field all the collected data can be uploaded to the main database located on a remote server using the available internet connection. The app also stores all the data internally using CSV file format as a backup. The system works exclusively using Latitude-Longitude on WGS-84 datum and all conversions is handled automatically by the app during the upload process adjusting them to the defined database datum (database SRID).</p>
<p>After installing the App from the Google Play Store on your tablet and loading the basemaps and AOI start it by clicking on the app icon.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 04 40" src="https://github.com/Lanjal/GDataSystems/assets/18151972/af472a3d-13ef-4c13-93e3-b1918a6b02a3"><br><br>
<p>The database connection dialog will appear asking to fill the connection parameters. Fill all information if you are going to upload any internal data already stored in the tablet. Otherwise just select the right UTM zone, type an username and press Enter.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 07 52" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b77c3a84-2c12-4b55-9277-296cfe6dab7f"><br><br>
<p>The following map screen will appear showing your current location as a yellow person or a white triangle.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 09 49" src="https://github.com/Lanjal/GDataSystems/assets/18151972/25e67425-3ca4-42e3-b68d-974a37a69c17"><br><br>
<p>The app menu is displayed by sliding your finger towards the screen centre at the tablet left border.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 11 39" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b1ee825d-28ff-4178-9b83-6516cf1cbdb8"><br><br>
<p>Selecting New sampling point will bring the following form to be completed accordingly. The latitude, longitude and elevation values are extracted from the tablet GPS at the location when the menu item is pressed.</p>
<p>Fields in pink are mandatory to have a value where sample and point must be unique and depth grater than 0. The fields in salmon are optional and fields in beige are multiple choice drop boxes.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 17 33" src="https://github.com/Lanjal/GDataSystems/assets/18151972/d0d75a83-e020-4853-ac92-4f90c2e73dcf"><br><br>
<p>After filling the fields press insert sample and a brief “Success” message will appear. For each new sampling point entered, a new marker will appear on the map screen.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 20 17" src="https://github.com/Lanjal/GDataSystems/assets/18151972/be4eb2ec-f1a4-4c2a-88b7-4a8f5ac5c62f"><br><br>
<p>Now, touch the point presented as a green marker to get the following dialog:</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 24 08" src="https://github.com/Lanjal/GDataSystems/assets/18151972/61ca499a-467a-455a-aa98-a54a19161225"><br><br>
<p>Press OK.The following form with the data that was already entered in this point will appear for editing or deletion.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 25 20" src="https://github.com/Lanjal/GDataSystems/assets/18151972/8821c537-4151-4e8f-95d9-435fa523d5f3"><br><br>
<p>Right after editing the map screen with the "Success" notification will be displayed. If you perform the deletion of the point the related marker and its data will disappear.</p>
<p>The background map can be changed to the previously loaded map using Select base map menu item.Choose a map from the options presented accordingly with your needs.</p><p>The maps can be zoomed in during the sampling process to better locate your position and to match with more precision the planned location already included on the base maps.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 35 55" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b5107974-c755-4322-8a30-d2e32403b56e"><br><br>
<p>Base map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 40 57" src="https://github.com/Lanjal/GDataSystems/assets/18151972/325b0615-de1b-4a0b-9a66-86ff50ce0548"><br><br>
<p>Base map zoomed in</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 46 58" src="https://github.com/Lanjal/GDataSystems/assets/18151972/ace98c43-aaac-43b9-b159-a43c08a15dcf"><br><br>
<p>Satellite Image map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 41 50" src="https://github.com/Lanjal/GDataSystems/assets/18151972/c2c9094f-c371-4a57-a8f2-c2396635c985"><br><br>
<p>Topographic map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 42 49" src="https://github.com/Lanjal/GDataSystems/assets/18151972/39fc7127-6d7e-4d8a-82be-b903615eb413"><br><br>
<p>Targeting map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 43 41" src="https://github.com/Lanjal/GDataSystems/assets/18151972/838f43bf-7ca1-46bf-ba26-bcfaa6576c47"><br><br>
<p>Geological map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 44 48" src="https://github.com/Lanjal/GDataSystems/assets/18151972/ecff61ea-026e-4016-b6b5-2e146bbfbdad"><br><br>
<p>Geophysical map</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 12 45 43" src="https://github.com/Lanjal/GDataSystems/assets/18151972/56d3e2bb-6f67-4b85-8498-551a7beeb9d0"><br><br>
<p>The data collected is uploaded to the server using the menu item Upload internal points to server. Prior to upload the data make sure that you have entered the correct credentials when you started the App (username, password, host, database name and SRID).</p>
<p>The following screen message is displayed and note that automatically a CSV file is saved internally with the data collected.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 13 09 03" src="https://github.com/Lanjal/GDataSystems/assets/18151972/2ad40376-dba3-4daf-9971-083c1b5e64d1"><br><br>
<p>If you entered wrong credentials the following message (Connection Error) will be displayed:</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 13 12 01" src="https://github.com/Lanjal/GDataSystems/assets/18151972/8ed1c43a-e1e5-4a0d-ad07-c5372833cf24"><br><br>
<p>If a duplicate or problem occur during the upload you will get the following message (Error Uploading Data):</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 13 19 15" src="https://github.com/Lanjal/GDataSystems/assets/18151972/7c1726a8-b0b9-4420-82ac-8adf6dc6797b"><br><br>
<p> But, if everything goes OK, the following message will be displayed (Data Uploaded):</p>
<img width="1310" alt="Captura de Tela 2023-08-16 às 13 21 31" src="https://github.com/Lanjal/GDataSystems/assets/18151972/34011279-b807-44a0-bdda-db95a62aac90"><br><br>
<p>To clean the internal database data select Erase internal data from the menu.</p>
<img width="900" alt="Captura de Tela 2023-08-16 às 13 26 48" src="https://github.com/Lanjal/GDataSystems/assets/18151972/ddc43dbc-527a-4dcf-bd24-e0f6b6dcbf8a"><br><br>
<p>After confirming using YES, the data will be backed-up as an internal app file and the collected data erased from the tablet.</p>







