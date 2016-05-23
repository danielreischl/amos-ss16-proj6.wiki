The Frontend (Client) can retreive data from django and the database by REST. Therefor the following URL can be used.

`django/helloWorld/values?session=X&carrier=Y&iteration=Z&value=requestedValue`

_Currently just the following values can be received. In the future, requesting csv export will be added._

X = Requested Session
Y = The requested Carrier
Z = The Requested Iteration

Requestable Values:

* **amountOfCarriers** (Amount of Carriers -> X,Y,Z have to be set but values don't matter)
* **lastIteration** (last Iteration of a carrier at a specific session -> Iteration has to be set but value doesn't matter)
* **energyConsumptionAverage** (average energy consumption of a carrier at a specific session and iteration)
* **speedAverage** (averagespeed of a carrier at a specific session and iteration)
* **energyConsumptionTotal** (total energy consumption of a carrier at a specific session and iteration)
* **accelerationAverage** (average acceleration of a carrier at a specific session and iteration)
* **currentSession** (current session -> Iteration,Carrier and Session has to be set but values don't matter)

### How to test it locally without building the whole project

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

`http://localhost:8000/django/helloWorld/values?session=X&carrier=Y&iteration=Z&value=requestedValue`