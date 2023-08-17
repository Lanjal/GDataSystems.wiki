<h1>GDS-Auger App</h1>
<p>Each app uses OSM map tiles OSM (Open Street Map) with the programmed sampling points on it. Each collection point is converted into a marker that, when clicked, pops-up a menu particular to each app type. The menu will allow a particular form to be displayed and the data can be loaded internally into the tablet database (offline). The coordinates and elevation data are collected automatically with the tablet GPS and can be edited or adjusted if necessary. After returning from the field all the collected data can be uploaded to the main database located on a remote server using the available internet connection. The app also stores all the data internally using CSV file format as a backup. The system works exclusively using Latitude-Longitude on WGS-84 datum and all conversions is handled automatically by the app during the upload process adjusting them to the defined database datum (database SRID).</p>
<p>After installing the App from the Google Play Store on your tablet and loading the basemaps and AOI start it by clicking on the app icon.</p>
<p>The database connection dialog will appear asking to fill the connection parameters. Fill all information if you are going to upload any internal data already stored in the tablet. Otherwise just select the right UTM zone, type an username and press Enter.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 16 09" src="https://github.com/Lanjal/GDataSystems/assets/18151972/4df481ce-6169-472a-8d6d-e26478574f76"><br><br>
<p>The following map screen will appear showing your current location as a yellow person or a white triangle.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 17 39" src="https://github.com/Lanjal/GDataSystems/assets/18151972/87ff0f2d-0d58-48c8-a9dc-973141e896a7"><br><br>
<p>The app menu is displayed by sliding your finger towards the screen centre at the tablet left border.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 18 22" src="https://github.com/Lanjal/GDataSystems/assets/18151972/abadb844-227c-40e3-9c22-8bf1145f2498"><br><br>
<p>Selecting New auger hole will bring the following form to be completed accordingly. The latitude, longitude and elevation values are extracted from the tablet GPS at the location when the menu item is pressed.</p>
<p>Fields in pink are mandatory to have a value where hole must be unique. The fields in salmon are optional.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 20 15" src="https://github.com/Lanjal/GDataSystems/assets/18151972/cfa92228-2716-49af-8bd2-8df189893e2f"><br><br>
<p>After filling the fields press insert sample and a brief “Success” message will appear. For each new auger hole point entered, a new marker will appear on the map screen.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 22 38" src="https://github.com/Lanjal/GDataSystems/assets/18151972/11e195f4-a0ad-44e5-a9f2-768ea3864acc"><br><br>
<p>Now, touch the point presented as a green marker to get the following dialog:</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 25 45" src="https://github.com/Lanjal/GDataSystems/assets/18151972/03554259-cc0a-4db2-aa3c-ccb274b62ec6"><br><br>
<p>Select Execute Drillhole Interval and Press OK. The following form will appear:</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 30 53" src="https://github.com/Lanjal/GDataSystems/assets/18151972/338ed873-bac3-412c-a3f5-4416b0b1ff0d"><br><br>
<p>After inserting an interval the Success message will appear and the interval will update to the next meter to be described.</p>
<p>Select Edit Header and Press OK.The following form with the data that was already entered in this location will appear for editing.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 34 39" src="https://github.com/Lanjal/GDataSystems/assets/18151972/31194f9d-4eda-468b-abea-45d29f43b7f9"><br><br>
<p>Right after editing the map screen with the "Success" notification will be displayed. If you perform the deletion of the point the related marker and its data will disappear.</p>
<p> The interval can also be edited by selecting the Edit Intervals option. Navigate using the arrows and edit the values pressing EDIT</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 37 20" src="https://github.com/Lanjal/GDataSystems/assets/18151972/2da63ca0-6cf2-4f87-bb83-1b16613cd855"><br><br>
<p>The background map can be changed to the previously loaded map using Select base map menu item.Choose a map from the options presented accordingly with your needs.</p><p>The maps can be zoomed in during the sampling process to better locate your position and to match with more precision the planned location already included on the base maps.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 41 35" src="https://github.com/Lanjal/GDataSystems/assets/18151972/8806b1c0-d513-4632-a66e-f077d1e157e3"><br><br>
<p>Base map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 42 16" src="https://github.com/Lanjal/GDataSystems/assets/18151972/629e790d-115b-40af-9402-6a3f11608033"><br><br>
<p>Satellite Image map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 43 22" src="https://github.com/Lanjal/GDataSystems/assets/18151972/5bb75bf4-f0cd-4df8-9398-b60cb0004b5e"><br><br>
<p>Topographic map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 44 08" src="https://github.com/Lanjal/GDataSystems/assets/18151972/b849d9fe-776a-4ea7-8cb1-47155a2f3456"><br><br>
<p>Targeting map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 44 41" src="https://github.com/Lanjal/GDataSystems/assets/18151972/31dd8eaa-a331-4bcd-b822-ba15adf86075"><br><br>
<p>Geological map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 45 23" src="https://github.com/Lanjal/GDataSystems/assets/18151972/1c302c6c-ad4d-4778-9852-1d9d0b09e286"><br><br>
<p>Geophysical map</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 46 04" src="https://github.com/Lanjal/GDataSystems/assets/18151972/805d48be-64ae-4d7a-8b8d-eae2ec39d516"><br><br>
<p>The data collected is uploaded to the server using the menu item Upload internal points to server. Prior to upload the data make sure that you have entered the correct credentials when you started the App (username, password, host, database name and SRID).</p>
<p>The following screen message is displayed and note that automatically two CSV files are saved internally with the data collected (header and intervals).</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 49 24" src="https://github.com/Lanjal/GDataSystems/assets/18151972/a312ed01-503e-45b8-b685-bc6d80eb0a09"><br><br>
<p>If you entered wrong credentials the following message (Connection Error) will be displayed:</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 50 12" src="https://github.com/Lanjal/GDataSystems/assets/18151972/57bd648e-e876-43fd-8d27-029fceac5105"><br><br>
<p>If a duplicate or problem occur during the upload you will get the following message (Error Uploading Data):</p>
<p> But, if everything goes OK, the following message will be displayed (Data Uploaded):</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 51 05" src="https://github.com/Lanjal/GDataSystems/assets/18151972/d65623e0-62c7-49ff-bff1-eae174d06f1b"><br><br>
<p>To clean the internal database data select Erase internal data from the menu.</p>
<img width="900" alt="Captura de Tela 2023-08-17 às 05 51 54" src="https://github.com/Lanjal/GDataSystems/assets/18151972/88a4ae19-24f6-4b5f-b96a-9a222053e763"><br><br>
<p>After confirming using YES, the data will be backed-up as an internal app file and the collected data erased from the tablet.</p>

