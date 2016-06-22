# Database Tables

## Database Table 1: Timestamp Data
**This table stores all the relevant data for every data point recorded by the sensors**

| Name | Data Type | Description |
| --- | --- | ---| 
| id | AutoField | ID (It is not necessary to explicitly declare a primary key when using django models)|
|session | Integer | Integer of the current session in which a carrier is in the system|
|carrier | Integer | Integer that identifies the carrier|
|iteration | Integer | Integer of the current Iteration in which a carrier is in the system|
|timeStamp | Integer | The time (in ms) from the **beginning of the current Iteration** for the particular carrier (starts at 0 every time the carrier enters the production line) |
|timeAbsolute | Integer | The time (in ms) from the **start of the Recording** that the data is recorded |
|drive | Integer | The drive that the carrier was on when this timeStamp was recorded|
|positionAbsolute | Float | The absolute position (relative to the beginning of the first drive, in mm) that the carrier is at|
|speed | Float | The speed that the carrier has at that timeStamp (derived from the positionAbsolute and the timeStamps)|
|acceleration | Float | The acceleration that the carrier has at that timeStamp (derived from the positionAbsolute and the timeStamps)|
|energyConsumption | Float | The total amount of energy consumed by the carrier since the last timeStamp (in W)|

## Database Table 2: Iteration Data
**This table stores all the data that is calculated over the course of one iteration (sums and averages)**

|Name | Data Type | Description|
| --- | --- | --- |
|id | AutoField | ID (It is not necessary to explicitly declare a primary key when using django models)|
|session | Integer | Integer of the current session in which a carrier is in the system|
|carrier | Integer | Integer that identifies the carrier|
|iteration | Integer | Integer of the current Iteration in which a carrier is in the system|
|speedAverage | Float | The average speed of a carrier in one iteration|
|accelerationAverage | Float | The average acceleration of a carrier in one iteration|
|energyConsumptionTotal | Float | The total energy Consumption of a carrier in one iteration|
|energyConsumptionAverage | Float | The average energy Consumption of a carrier in one iteration|

## Database Table 2: SessionData
**This table stores all the data that is relevant for a session**

|Name | Data Type | Description|
| --- | --- | --- |
|id | AutoField | ID (It is not necessary to explicitly declare a primary key when using django models)|
|session | Integer | the session|
|fileName| string| name of the file the session is loaded from|
|amountOfCarriers| Integer |Amount of Carriers |
|stats|boolean |true if processd |