## 1. Files
#### compressInitialData.py
This script simulates all sensors of the production system, that are pushing their data for each timestamp to the processing unit. This script also serves the purpose of being the processing unit. It maps the drive data to different carriers. Once a carrier has passed through the production line, its data is compressed for size reduction and is exported as cvs file. Details on the data compression can be found in "2. Compress Data".

Input: CSV file with the following structure (ms; energy1;...;energyX; pos1;...;posX) (x = Amount of Drives)

Output: CSV file for each carrier in each iteration with the following structure (time; posAbsolute; energy; drive) and the following name Session_X_Carrier_X_Iteration_X.csv

#### writeCarrierDataToDataBase.py
Takes the output from compressInitialData.py and writes the data after processing into the database. Further information in "3. Write Data To Database".

#### initDataProcessingSimulation.sh
Enables to run writeCarrierDataToDataBase.py & compressInitialData.py simultaneously

#### setConstants.py
File that contains variables that are used in both files. Is currently a dummy file until the settings can be set through the frontend.

## 2. Compress Data
The data is compressed directly after mapping it to the carriers and before exporting as CSV file.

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