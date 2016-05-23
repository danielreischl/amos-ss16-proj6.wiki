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


## 3. Write Data to Database


## 4. Terminating writeCarrierDataToDataBase.py

In reality this script should run the whole time. But to save ressources in this project, a simple termination option was implemented. On Startup compressInitialData.py creates Running.txt and deletes it after the data simulation is terminated. This enables to terminate writeCarrierDataToDataBase.py. As soon as compressInitialData.py is terminated, the Running.txt is deleted and as soon as writeCarrierDataToDataBase.py doesn't find Running.txt anymore it terminates. 


## 5. Logging

Both scripts compressInitialData.py and writeCarrierDataToDataBase.py are writing simultaneously logs into the file "DataProcessing.log". This file should later be read in by the frontend to visualize the progress of the scripts.