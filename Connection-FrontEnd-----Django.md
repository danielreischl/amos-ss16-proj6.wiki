`django/helloWorld/values?session=X&carrier=Y&iteration=Z&value=requestedValue`

X = Requested Session
Y = The requested Carrier
Z = The Requested Iteration


Requestable Values:

* amountOfCarriers (Amount of Carriers -> X,Y,Z have to be set but values don't matter)
* lastIteration (last Iteration of a carrier at a specific session -> Iteration has to be set but value doesn't matter)
* energyConsumptionAverage (average energy consumption of a carrier at a specific session and iteration)
* speedAverage (averagespeed of a carrier at a specific session and iteration)
* energyConsumptionTotal (total energy consumption of a carrier at a specific session and iteration)
* accelerationAverage (average acceleration of a carrier at a specific session and iteration)
* currentSession (current session -> Iteration,Carrier and Session has to be set but values don't matter)

### How to test it locally