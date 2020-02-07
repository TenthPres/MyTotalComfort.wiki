Tenth\MyTotalComfort\Zone
===============






* Class name: Zone
* Namespace: Tenth\MyTotalComfort



Constants
----------


### WRITABLE_ATTRIBUTES

    const WRITABLE_ATTRIBUTES = array('coolSetpoint', 'heatSetpoint', 'coolNextPeriod', 'heatNextPeriod', 'hold')





Properties
----------


### $_dirty

    protected mixed $_dirty = false





* Visibility: **protected**


### $context

    protected \Tenth\MyTotalComfort $context





* Visibility: **protected**


### $id

    protected mixed $id





* Visibility: **protected**


### $page

    protected mixed $page





* Visibility: **protected**


### $locationId

    protected mixed $locationId





* Visibility: **protected**


### $name

    protected mixed $name





* Visibility: **protected**


### $gatewayIsLost

    protected mixed $gatewayIsLost





* Visibility: **protected**


### $dispTemperatureAvailable

    protected mixed $dispTemperatureAvailable





* Visibility: **protected**


### $displayUnits

    protected mixed $displayUnits





* Visibility: **protected**


### $dispTemperature

    protected mixed $dispTemperature





* Visibility: **protected**


### $indoorHumiditySensorAvailable

    protected mixed $indoorHumiditySensorAvailable





* Visibility: **protected**


### $indoorHumiditySensorNotFault

    protected mixed $indoorHumiditySensorNotFault





* Visibility: **protected**


### $indoorHumidity

    protected mixed $indoorHumidity





* Visibility: **protected**


### $indoorHumidStatus

    protected mixed $indoorHumidStatus





* Visibility: **protected**


### $equipmentOutputStatus

    protected mixed $equipmentOutputStatus





* Visibility: **protected**


### $outdoorHumidStatus

    protected mixed $outdoorHumidStatus





* Visibility: **protected**


### $outdoorHumidity

    protected mixed $outdoorHumidity





* Visibility: **protected**


### $outdoorHumidityAvailable

    protected mixed $outdoorHumidityAvailable





* Visibility: **protected**


### $outdoorSensorNotFault

    protected mixed $outdoorSensorNotFault





* Visibility: **protected**


### $outdoorTempStatus

    protected mixed $outdoorTempStatus





* Visibility: **protected**


### $outdoorTemperature

    protected mixed $outdoorTemperature





* Visibility: **protected**


### $outdoorTemperatureAvailable

    protected mixed $outdoorTemperatureAvailable





* Visibility: **protected**


### $outdoorTemperatureSensorNotFault

    protected mixed $outdoorTemperatureSensorNotFault





* Visibility: **protected**


### $coolSetpoint

    protected mixed $coolSetpoint





* Visibility: **protected**


### $coolLowerSetptLimit

    protected mixed $coolLowerSetptLimit





* Visibility: **protected**


### $coolUpperSetptLimit

    protected mixed $coolUpperSetptLimit





* Visibility: **protected**


### $scheduleCoolSp

    protected mixed $scheduleCoolSp





* Visibility: **protected**


### $statusCool

    protected mixed $statusCool





* Visibility: **protected**


### $heatSetpoint

    protected mixed $heatSetpoint





* Visibility: **protected**


### $heatLowerSetptLimit

    protected mixed $heatLowerSetptLimit





* Visibility: **protected**


### $heatUpperSetptLimit

    protected mixed $heatUpperSetptLimit





* Visibility: **protected**


### $scheduleHeatSp

    protected mixed $scheduleHeatSp





* Visibility: **protected**


### $statusHeat

    protected mixed $statusHeat





* Visibility: **protected**


### $currentSetpointStatus

    protected mixed $currentSetpointStatus





* Visibility: **protected**


### $deadband

    protected mixed $deadband





* Visibility: **protected**


### $dualSetpointStatus

    protected mixed $dualSetpointStatus





* Visibility: **protected**


### $setpointChangeAllowed

    protected mixed $setpointChangeAllowed





* Visibility: **protected**


### $coolNextPeriod

    protected mixed $coolNextPeriod





* Visibility: **protected**


### $heatNextPeriod

    protected mixed $heatNextPeriod





* Visibility: **protected**


### $hold

    protected mixed $hold = false





* Visibility: **protected**


### $holdUntilCapable

    protected mixed $holdUntilCapable = false





* Visibility: **protected**


### $isInVacationHoldMode

    protected mixed $isInVacationHoldMode





* Visibility: **protected**


### $temporaryHoldUntilTime

    protected mixed $temporaryHoldUntilTime





* Visibility: **protected**


### $vacationHold

    protected mixed $vacationHold





* Visibility: **protected**


### $vacationHoldCancelable

    protected mixed $vacationHoldCancelable





* Visibility: **protected**


### $vacationHoldUntilTime

    protected mixed $vacationHoldUntilTime





* Visibility: **protected**


### $commercial

    protected mixed $commercial





* Visibility: **protected**


### $scheduleCapable

    protected mixed $scheduleCapable





* Visibility: **protected**


### $switchAutoAllowed

    protected mixed $switchAutoAllowed





* Visibility: **protected**


### $switchCoolAllowed

    protected mixed $switchCoolAllowed





* Visibility: **protected**


### $switchHeatAllowed

    protected mixed $switchHeatAllowed





* Visibility: **protected**


### $switchEmergencyHeatAllowed

    protected mixed $switchEmergencyHeatAllowed





* Visibility: **protected**


### $switchOffAllowed

    protected mixed $switchOffAllowed





* Visibility: **protected**


### $systemSwitchPosition

    protected mixed $systemSwitchPosition





* Visibility: **protected**


### $alerts

    protected mixed $alerts = array()





* Visibility: **protected**


### $runStatus

    protected mixed $runStatus





* Visibility: **protected**


### $fanStatus

    protected mixed $fanStatus





* Visibility: **protected**


### $loadedValues

    protected array $loadedValues = array()





* Visibility: **protected**


Methods
-------


### getLocationId

    mixed Tenth\MyTotalComfort\Zone::getLocationId()





* Visibility: **public**




### __construct

    mixed Tenth\MyTotalComfort\Zone::__construct(\Tenth\MyTotalComfort $tccObject, $id, $data)





* Visibility: **public**


#### Arguments
* $tccObject **[Tenth\MyTotalComfort](Tenth-MyTotalComfort.md)**
* $id **mixed**
* $data **mixed**



### setMultiple

    mixed Tenth\MyTotalComfort\Zone::setMultiple(array $dataArray)





* Visibility: **public**


#### Arguments
* $dataArray **array**



### validateDetailValues

    mixed Tenth\MyTotalComfort\Zone::validateDetailValues()





* Visibility: **protected**




### __get

    mixed Tenth\MyTotalComfort\Zone::__get(string $what)

Getter.



* Visibility: **public**


#### Arguments
* $what **string** - &lt;p&gt;The parameter to get&lt;/p&gt;



### submitChanges

    mixed Tenth\MyTotalComfort\Zone::submitChanges()





* Visibility: **public**




### __destruct

    mixed Tenth\MyTotalComfort\Zone::__destruct()





* Visibility: **public**




### __set

    mixed Tenth\MyTotalComfort\Zone::__set($what, $value)





* Visibility: **public**


#### Arguments
* $what **mixed**
* $value **mixed**



### loadDetails

    mixed Tenth\MyTotalComfort\Zone::loadDetails()





* Visibility: **public**



