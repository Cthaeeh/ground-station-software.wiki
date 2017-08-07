# Quick Start Guide

## Starting the Application
1. Download the folder here: [jar](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/Cthaeeh/ground-station-software/tree/master/exported)

2. Unzip your download.

3. Double click the application. You should see something like this:![picture](https://github.com/Cthaeeh/ground-station-software/blob/master/pics/example_gss_1.jpg)

## Arduino Demo 
Now for demonstration purposes lets say that you have an Arduino that sends every 3 seconds the following TM-Frame:
>     [-1][3]           Start-Bytes
>     [1]               Message-Id
>     [x1][x2][x3][x4]  4-Byte Integer 
>     [-1][4]           Stop-Bytes
The Arduino Code could look like this:

>     void loop()
>     {
>       byte packet[9];
>       delay(3000);
>       packet[0] = -1; //start bytes
>       packet[1] = 3;
>       packet[2] = 1; // Id
>       packet[3] = 1; // some values
>       packet[4] = 1; 
>       packet[5] = 1;
>       packet[6] = 1;
>   
>       packet[7] = -1; //stop bytes
>       packet[8] = 4;
>   
>       Serial.write(packet, 9);
>     }
 
Now to see this in the ground station software we need to edit a configuration file that can be found "interpretationFiles"- Folder next to the app. Right now the only way to edit is to change this exact file there with some external program like VIM or the Windows Editor. 
To make it work with the Arduino we change it to this:

>     {
> 	  "simpleSensors": [{
> 		"name": "Simple Sensor 1",
> 		"description": "a description",
> 		"unit": "yolo",
> 		"offset": 0.0,
> 		"proportionalFactor": 1.0,
> 		"messageId": [1],
> 		"startOfValue": 1,
> 		"lengthOfValue": 4
> 	  }],
> 	  "startBytes": [-1, 3],
> 	  "stopBytes": [-1, 4],
> 	  "idPosition": 0,
> 	  "idLength": 1,
> 	  "messageLength": 5,
> 	  "maxMessageLength": 5,
> 	  "isUsingCRC16": false,
> 	  "crc16positionTC": -1,
> 	  "crc16positionTM": -1,
> 	  "timePosition": -1,
> 	  "timeLength": 0,
> 	  "byteEndianity": "BIG_ENDIAN",
> 	  "readMode": "FIXED_MSG_LENGTH"
>      }

Now restart the ground station to reload the config file. 
To connect to the Arduino click [COM], select a Com-Port, Baud Rate and click "Connect". If the Connection is successful it should look like this:
![pic](https://github.com/Cthaeeh/ground-station-software/blob/master/pics/gss_example_COM.jpg)

Now click "Show data". The TM/TC-Thread should now we "Smooth" And from time to time you should see the byte rate going up.

Now to see some data we need to add a "dataSource" and how it should be displayed. To do so click "Select data sources"
Choose the only available one and choose "As:" "Textual" below (How it should be displayed). 
![image](https://github.com/Cthaeeh/ground-station-software/blob/master/pics/gss_data_source_selection.jpg)

Click "Okay"



