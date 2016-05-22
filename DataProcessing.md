## 1. Compress Data


## 2. Write Data to Database


## 3. Terminating writeCarrierDataToDataBase.py

In reality this script should run the whole time. But to save ressources in this project, a simple termination option was implemented. On Startup compressInitialData.py creates Running.txt and deletes it after the data simulation is terminated. This enables to terminate writeCarrierDataToDataBase.py. As soon as compressInitialData.py is terminated, the Running.txt is deleted and as soon as writeCarrierDataToDataBase.py doesn't find Running.txt anymore it terminates. 


## Logging

Both scripts compressInitialData.py and writeCarrierDataToDataBase.py are writing simultaneously logs into the file "DataProcessing.log". This file should later be read in by the frontend to visualize the progress of the scripts.