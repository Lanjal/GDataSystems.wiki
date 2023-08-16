<h1>GDS-StreamSed App</h1>
<p>Each app uses OSM map tiles OSM (Open Street Map) with the programmed sampling points on it. Each collection point is converted into a marker that, when clicked, pops-up a menu particular to each app type. The menu will allow a particular form to be displayed and the data can be loaded internally into the tablet database (offline). The coordinates and elevation data are collected automatically with the tablet GPS and can be edited or adjusted if necessary. After returning from the field all the collected data can be uploaded to the main database located on a remote server using the available internet connection. The app also stores all the data internally using CSV file format as a backup. The system works exclusively using Latitude-Longitude on WGS-84 datum and all conversions is handled automatically by the app during the upload process adjusting them to the defined database datum (database SRID).</p>
<p>After installing the App from the Google Play Store on your tablet and loading the basemaps and AOI start it by clicking on the app icon.</p>
<p>The database connection dialog will appear asking to fill the connection parameters. Fill all information if you are going to upload any internal data already stored in the tablet. Otherwise just select the right UTM zone, type an username and press Enter.</p>
![Screenshot_20230816_090257_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/49a917fd-4dad-46cc-86d1-9aaaa1a161ba)
<br><br>

<p>The following map screen will appear showing your current location as a yellow person or a white triangle.</p>
![Screenshot_20230816_090304_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/22e0522f-61b7-4e62-95de-8f4ae8aa2655)
<br><br>

<p>The app menu is displayed by sliding your finger towards the screen centre at the tablet left border.</p>
![Screenshot_20230816_090312_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/61e3b199-4888-470d-8fb2-a6c71c684e9b)
<br><br>

<p>Selecting New sampling point will bring the following form to be completed accordingly. The latitude, longitude and elevation values are extracted from the tablet GPS at the location when the menu item is pressed.</p>
<p>Fields in pink are mandatory to have a value where sample and point must be unique and depth grater than 0. The fields in salmon are optional and fields in beige are multiple choice drop boxes.</p>
![Screenshot_20230816_090322_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/f1b34f91-d5a7-4332-a89a-59ecbd310096)
<br><br>

<p>After filling the fields press insert sample and a brief “Success” message will appear. For each new sampling point entered, a new marker will appear on the map screen.</p>
![Screenshot_20230816_090403_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/ff9ccaad-2249-4c26-b594-e6753503c5b3)
<br><br>

<p>Now, touch the point presented as a green marker to get the following dialog:</p>
![Screenshot_20230816_090410_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/9530399d-37a9-4d4e-b51d-26d35c7292ec)
<br><br>

<p>Press OK.The following form with the data that was already entered in this point will appear for editing or deletion.</p>

<p>Right after editing the map screen with the "Success" notification will be displayed. If you perform the deletion of the point the related marker and its data will disappear.</p>
<p>The background map can be changed to the previously loaded map using Select base map menu item.Choose a map from the options presented accordingly with your needs.</p><p>The maps can be zoomed in during the sampling process to better locate your position and to match with more precision the planned location already included on the base maps.</p>
![Screenshot_20230816_090605_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/81248db7-2f24-4aad-bf06-afd86748abb6)
<br><br>

<p>Base map</p>
![Screenshot_20230802_094733_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/69480463-d8cb-4e87-a8b5-bb1b3dc6fbaa)

<br><br>


<p>Satellite Image map</p>
![Screenshot_20230802_094741_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/395f9760-37b2-4729-94ef-168dc20ac97f)

<br><br>

<p>Topographic map</p>
![Screenshot_20230802_094751_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/e8de9ff5-949c-48d0-b0ad-b62f040b12e4)

<br><br>

<p>Targeting map</p>
![Screenshot_20230802_094800_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/4eca809f-a7be-47b2-897f-15119911a594)

><br><br>

<p>Geological map</p>
![Screenshot_20230802_094812_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/0f9cdffb-49e7-4088-8cbd-f093612142e5)

<br><br>

<p>Geophysical map</p>
![Screenshot_20230802_094821_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/fb750018-e1ea-43c7-a562-22cbeeac0f24)

<br><br>

<p>The data collected is uploaded to the server using the menu item Upload internal points to server. Prior to upload the data make sure that you have entered the correct credentials when you started the App (username, password, host, database name and SRID).</p>
<p>The following screen message is displayed and note that automatically a CSV file is saved internally with the data collected.</p>
![Screenshot_20230816_090545_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/405a76ea-5a16-4edf-88a8-4d2e0e6e8f49)

<br><br>

<p>If you entered wrong credentials the following message (Connection Error) will be displayed:</p>
![Screenshot_20230816_090553_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/ccb9a822-2f24-4363-8977-3d4e4a4f5185)

<br><br>

<p>If a duplicate or problem occur during the upload you will get the following message (Error Uploading Data):</p>


<p> But, if everything goes OK, the following message will be displayed (Data Uploaded):</p>
![Screenshot_20230816_091727_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/238c5f7a-d15f-4238-82aa-4525a306741b)

<br><br>

<p>To clean the internal database data select Erase internal data from the menu.</p>
![Screenshot_20230816_090613_GDS-StreamSed](https://github.com/Lanjal/GDataSystems/assets/18151972/94209323-9d17-4e55-a21c-f3fc78d0d5f2)

<br><br>

<p>After confirming using YES, the data will be backed-up as an internal app file and the collected data erased from the tablet.</p>

