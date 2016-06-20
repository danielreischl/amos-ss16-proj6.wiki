The Frontend (Client) can communicate with the django by an API. This can be divided into three different types of communications:

* [Request Values](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#request-values)
* [Request CSV Files](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#request-csv-files)
* [Take Actions](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#take-actions)

# Request Values

The Frontend (Client) can retrieve values from django and the database by an API. Therefor the following URL can be used:

`django/dataInterface/values.request?session=X&carrier=Y&iteration=Z&value=requestedValue`

* X = Requested Session
* Y = Requested Carrier
* Z = Requested Iteration

Requestable Values (requestedValue):

* **amountOfCarriers** (amount of carriers -> X has to be set with proper value but Y, Z have to be set without proper values)
* **lastIteration** (last Iteration of a carrier in a specific session -> Iteration has to be set but value doesn't matter)
* **energyConsumptionAverage** (average energy consumption of a carrier in a specific session and iteration)
* **speedAverage** (averagespeed of a carrier in a specific session and iteration)
* **energyConsumptionTotal** (total energy consumption of a carrier in a specific session and iteration)
* **accelerationAverage** (average acceleration of a carrier in a specific session and iteration)
* **currentSession** (current session -> Iteration, Carrier and Session have to be set but values don't matter)

# Request CSV Files

The Frontend (Client) can retrieve csv-files from django and the database by an API:

* [Raw Data](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#raw-data)
* [Average Energy Consumption Chart Data](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#average-energy-consumption-chart-data)
* [Percentages for Circle View and BarChart](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#percentages-for-circle-view-and-barchart)
* [Absolute Time Data](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#absolute-time-data)

## Raw Data

Raw data can be extracted with the follwoing url:

`/django/dataInterface/rawData.csv?table=tablename`

tablename:

* **iteration:** Extracts the table iterationdata
* **timestamp:** Extracts the table timestampdata

To see which values are extracted, have a look at the [Database Schema](https://github.com/AMOSus/amos-ss16-proj6/wiki/Database-Schema)

## Average Energy Consumption Chart Data

The Average Energy Consumption Chart Data is structured like in the table below. Depending on the paramaters the csv file data changes.

|Iteration|Carrier 1|Carrier 2|Carrier X|
|---|---|---|---|
|1| 50124 | 34591 | 12342 |
|2| 34032 | 44555 | 12441 |

The url to request the csv file is:

`django/dataInterface/averageEnergyConsumption.csv?session=X&carriers=Y&dimension=Z&type=A`

* X = Requested Session
* Y = Requested Carriers (Multiple Carriers have to be divided by ',')
* Z = Requested Dimension
* A = Requested Type

The requested Dimension can be:

* **energyConsumptionTotal:** Total Energy Consumption of carrier in a specific iteration
* **speedAverage:** Average Speed of a carrier in a specific iteration
* **accelerationAverage:** Average Acceleration of a carrier in a specific iteration
* **energyConsumptionAverage:** Average Energy Consumption of a carrier in a specific iteration

The requested Type can be:

* **all:** Returns data for all iterations
* **last10:** Returns data for the last 10 iterations

## Percentages for Circle View and BarChart

To get the percentages which are shown in the CircleView and Barchart the following url has to be used:

`django/dataInterface/percentages.csv?session=X`

X = Requested Session

The output CSV-File looks like this:

|Carrier 1| Carrier 2| Carrier 3|
|---|---|---|
|0.98|0.34|0.56|

These values are calculated by the Total Energy Consumption of the last iteration divided by the Total Energy Consumption of the first iteration

## Absolute Time Data

The Absolute Time Data is structured like in the table below. Depending on the paramaters the csv file data changes.

|Absolute Time Stamp (in ms)|Carrier 1|Carrier 2|Carrier X|
|---|---|---|---|
|1| 50124 | 34591 | 12342 |
|2| 34032 | 44555 | 12441 |

The url to request the csv file is:

`djhttps://osr-amos.cs.fau.de/ss16/proj6-test/django/dataInterface/continuousDataAbsoluteTime.csv?carriers=Y&iterations=A&dimension=Z&session=X`

* X = Requested Session
* Y = Requested Carriers (Multiple Carriers have to be divided by ',')
* Z = Requested Dimension
* A = Requested Iterations

The requested Dimension can be:

* ** positionAbsolute:** The absolute position (relative to the beginning of the first drive, in mm) that the carrier is at
* ** speed:** The speed that the carrier has at that timeStamp (derived from the positionAbsolute and the timeStamps)
* ** acceleration:** The acceleration that the carrier has at that timeStamp (derived from the positionAbsolute and the timeStamps)
* ** energyConsumption:** The total amount of energy consumed by the carrier since the last timeStamp (in W)

# Take Actions

By calling specific urls you can also take the following actions:

* [Clear Database](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#clear-database)
* [Start Scripts (not yet implemented)](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#start-scripts)
* [Extract Logfiles](https://github.com/AMOSus/amos-ss16-proj6/wiki/Connection-of-AngularJS-(Frontend)-to-Django-(Middleware)#extract-log-files)

## Clear Database

By calling the following url, all values of the database can be removed. This is useful especially for testing but might also be needed to simulate the data processing.

`/django/dataInterface/deleteTables.request?table=tablename` 

tablename:

* **iteration:** Deletes all values of the table iterationdata
* **timestamp:** Deletes all values of the table timestampdata
* **sessiondata:** Deletes all values of the table sessiondata
* **all:** Deletes all values of the tables sessiondata, iterationdata and timestampdata

## Start Scripts

By calling the following url, the data processing scripts are started and another csv file is loaded:

`/django/dataInterface/simulation.start?amountOfCarriers=X&` 

## Extract Log Files

By calling the following url, logfiles can be extracted as txt-file:

`/django/dataInterface/log.txt?type=X` 

X = type of Logfile

Type of Logfile:

* **DataProcessing**: Extracts the dataProcessing log file


# How to test it locally without building the whole project

Theoretically this instruction isn't necessary but it is an easy way to build django locally and test the received values. Might be helpful for testing.


#### 1. Open Command line and initialize Database

`python manage.py makemigrations helloWorld`

`python manage.py migrate --noinput`

`python manage.py runserver`

#### 2. Change path of database in DataProcesing/setConstants.py to your local path
#### 3. Create Folders in DataProcessing

`mkdir InitialData CarrierData CarrierDataArchive`

#### 4. Download Data from our local drive and save it in InitialData

#### 5. Run DataProcessing Scripts to load data into the Database

`python compressInitialData.py`

`python writeCarrierDataToDataBase.py`

#### 6. Open Browser with the following url: 

`http://localhost:8000/django/dataInterface/values.request?session=X&carrier=Y&iteration=Z&value=requestedValue`