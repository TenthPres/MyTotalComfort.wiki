Tenth\MyTotalComfort\Location
===============

Class Location

Locations appear through the Total Comfort Control interface at https://mytotalcomfortcontrol.com/portal/Locations

These typically refer to physical addresses, but could be used to distinguish between buildings in larger campuses.
Locations generally have distinct street addresses.


* Class name: Location
* Namespace: Tenth\MyTotalComfort





Properties
----------


### $context

    protected mixed $context





* Visibility: **protected**


### $id

    protected mixed $id





* Visibility: **protected**


### $name

    protected mixed $name





* Visibility: **protected**


Methods
-------


### __construct

    mixed Tenth\MyTotalComfort\Location::__construct(\Tenth\MyTotalComfort $tccObject, integer $id, array $data)

Location constructor.



* Visibility: **public**


#### Arguments
* $tccObject **[Tenth\MyTotalComfort](Tenth-MyTotalComfort.md)** - &lt;p&gt;Provide the user context through which this information is gleaned.&lt;/p&gt;
* $id **integer** - &lt;p&gt;The location ID number&lt;/p&gt;
* $data **array** - &lt;p&gt;Data to be inserted into the Location at construction.&lt;/p&gt;



### __toString

    string Tenth\MyTotalComfort\Location::__toString()

Gets the name of the location.



* Visibility: **public**




### getId

    integer Tenth\MyTotalComfort\Location::getId()

Gets the ID number of the location.



* Visibility: **public**




### getZones

    array<mixed,\Tenth\MyTotalComfort\Zone> Tenth\MyTotalComfort\Location::getZones()

Get the Zones in this Location.



* Visibility: **public**



