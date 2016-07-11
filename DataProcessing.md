## 1. Files
#### compressInitialData.py
This script simulates all sensors in the drives of the production system, that are pushing their data for each timestamp to the processing unit. Since it receives the energy consumption and position for every drive, but not for every carrier, the first step is to map the position of the drive to the different carriers. Once a carrier has passed through the production line, its data is compressed for size reduction and is exported as cvs file. Details on the data mapping can be found in 2. and on the compression can be found in 3.

Input: CSV file with the following structure (ms; energy1;...;energyX; pos1;...;posX) (It also needs Amount of Drives and KEEP_EVERY_X_ROW, as well as the file name to be processed as compression constant set in the config files)

Output: CSV file for each carrier in each iteration with the following structure (time; posAbsolute; energy; drive) and the following name Session_X_Carrier_X_Iteration_X.csv

#### writeCarrierDataToDataBase.py
Takes the output from compressInitialData.py and writes the data after processing into the database. Further information in "3. Write Data To Database".

#### initDataProcessingSimulation.sh
Enables to run writeCarrierDataToDataBase.py & compressInitialData.py simultaneously

#### setConstants.py
File that contains variables that are used in both files. Is currently a dummy file until the settings can be set through the frontend.

## 2. Mapping Drive Data to Carrier Data

The first step of the data processing is to map the sensor data of the drives to the carriers. Therefore a three dimensional float array is carrierData[carrier][dimension][i] is being used. First dimension carrier hold as many carriers as there are according to the config file. Secondly, the dimension has 5 attributes: TS, relative position, energy consumption, drive, absolute position. The third dimension "i" holds all the different timestamps. To map the data to the carriers the function processData is called for every Timestamp and Carrier of the original data wit the input parameters: TS, position and energy. For mapping, the array driveXHasCarrier[] with length according to the amount of drives stores which carrier (value returned from the array) is on which drive (space in the array). When no carrier is on the drive in the beginning, the first carrier gets pulled and the array looks like this for 3 drive [1, 0, 0]. When in this setting the function processData is called for drive 1 all input gets written to the carrierData[1][dimension][i]. When processData gets called for a drive that doesn't have a carrier, the TS gets deleted. When processData is called with position 0 with a drive that contains a carrier and which last position was not zero (at the i-1th timestamp), this means that the carrier has left the drive and gets put to the next free spot on the driveXHasCarrier[] array. When the drive was the first drive and the maximum amount of carriers hasn't been reached, a new carrier gets pulled and for the example the driveXHasCarrier[] array then looks like this: [2, 1, 0]. When a carrier leaves the last drive, the carrierData array for that carrier gets compressed and exported which will be explained soon.

#Mapping problems and missing TS
There are two problems that lead to missing time stamps during the mapping process.

1. When a carrier leaves a drive and tries to move to the next one it sometimes happens that according to the data there is still another carrier on that drive. The algorithm then "queues" the carrier as waiting carrier for that particular drive. As a result, the timestamps where the carrier will be in this waiting state will be lost, as he is on "no" drive during that time. As soon as the carrier of the next drive leaves, the carrier gets put on the drive.
2. Another problem in the data is that there occur "waiting times" in the data, where after moving from one drive to another there may be some time until the position sensor of the drive has recognized the carrier. During that time all the transmitted TS of the sensor are zero. In order to not have the position of the carrier drop to zero at any given time, all TS where the position is zero also get deleted. This also causes missing TS in the final carrierData.

These missing time stamps have to interpolated in order to ensure consistent graphs visualization and data export. When having different missing values for certain TS there are visualization errors when drawing the graphs and missing values in the exported data tables. The interpolation is done in the compression phase.

## 2. Compress Data
The data is compressed directly after mapping it to the carriers. After a carrier has "left" the last drive, the 2d data array consisting of carrierData[carrier][dimension][TS] gets compressed. The compression follows these steps:

1. The first step is to roll up the data to the first TS where the position and energy consumption is not equal to zero. This ensures that the first TS of the array is the TS where the carrier started its run through the conveyor belt. 

2. In this step the last 200 TS get deleted from the carrierData array get deleted, as the energy consumption spikes up (to 150% - 300% of the average) in the last 0,2 seconds of the iteration, when the carrier accelerates to quickly leave the conveyor belt. This timeframe is deleted in order to reduce bias when identifying carrier contamination.

3. The 3rd step is the main compression process.

After mapping to the carrier the data for every  time stamp has the following structure. This is a short example how the data could look like for a carrier X:

| time in ms | Position Absolute in mm | Energy consumption in W | Drive | Time Absolute |
| --- | --- | --- | --- | --- |
| 0 | 10.213 | 42.111 | 1 | 0 |
| 1 | 11.234 | 40.111 | 1 | 1 |
| 2 | 12.214 | 44.111 | 2 | 2 |
| 3 | 13.012 | 39.111 | 2 | 3 |
| 4 | 13.932 | 49.111 | 2 | 4 |

After the compression from all the rows, every X-th row is kept and the data is aggregated accordingly (X being a variable). The time, position, drive and the time absolute are kept for the X-th row. In the other rows, the data is deleted. The energy consumption is cumulated over the other timestamps and therefore not deleted. 
In the example for X=2 the data would look like this after the compression. The values for timestamp, position and drive are only kept at each 2nd row, the other rows are deleted, while the energy consumption is cumulated over the next timestamps that will be deleted.

| time in ms | Position Absolute in mm | Energy consumption in W | Drive | time absolute |
| --- | --- | --- | --- | --- |
| 0 | 10.213 | 82.111 | 1 | 0 |
| 2 | 12.214 | 83.111 | 2 | 2 |
| 4 | 13.932 | 49.111 | 2 | 4 |

For better visualization, the original table is displayed once more with the values highlighted accordingly: ***These values are neither deleted nor modified***; _These values are deleted and information is lost_; `These values are cumulated to a single value`.

| time in ms | Position Absolute in mm | Energy consumption in W | Drive | time absolute in ms |
| --- | --- | --- | --- | --- |
| ***0*** | ***10.213*** | `42.111` | ***1*** | ***0*** |
| _1_ | _11.234_ | `40.111` | _1_ | _1_ |
| ***2*** | ***12.214*** | `44.111` | ***2*** | ***2*** |
| _3_ | _13.012_ | `39.111` | _2_ | _3_ |
| ***4*** | ***13.932*** | `49.111` | ***2*** | ***4*** |

## 3. Write Data to Database

After the compression of the data, every csv is read into the database. Therefore it firstly reads out the filename the following values:

* Session
* Carrier
* Iteration

Additional the data from the csv will also be read in:

* Time (in ms)
* Position Absolute (in mm)
* Energy consumption (in W)
* Drive
* Time absolute (in ms)

In a third step the additional values are calculated:

* Speed (in mm/ms): (Position Absoulte 2 - Position Absoulte 1) / (Time 2 - Time 1)
* Acceleration (in mm/ms²): (Speed2 - Speed1) / (time2 - time1)

All of these information are getting stored in the database afterwards. For more Information on the database structure: [Database Schema (Table 1)](https://github.com/AMOSus/amos-ss16-proj6/wiki/Database-Schema)

Afterwards the iteration values are calculated:

* Average Speed
* Average Acceleration
* Total Energy Consumption
* Average Energy Consumption

These measuers in additon to session, carrier, iteration are also stored in the database. For more Information on the database structure: [Database Schema (Table 2)](https://github.com/AMOSus/amos-ss16-proj6/wiki/Database-Schema)

## 4. Terminating writeCarrierDataToDataBase.py

In reality this script should run the whole time. But to save ressources in this project, a simple termination option was implemented. On Startup compressInitialData.py creates Running.txt and deletes it after the data simulation is terminated. This enables to terminate writeCarrierDataToDataBase.py. As soon as compressInitialData.py is terminated, Running.txt is deleted and as soon as writeCarrierDataToDataBase.py doesn't find Running.txt anymore it terminates. 


## 5. Logging

Both scripts compressInitialData.py and writeCarrierDataToDataBase.py are writing simultaneously logs into the file "DataProcessing.log". This file should later be read in by the frontend to visualize the progress of the scripts.