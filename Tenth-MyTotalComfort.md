Tenth\MyTotalComfort
===============

Class MyTotalComfort

The Scope of one object of this class is defined as the bounds of what can be seen by a single user using the TCC
web interface.


* Class name: MyTotalComfort
* Namespace: Tenth





Properties
----------


### $cookieJar

    protected \GuzzleHttp\Cookie\CookieJarInterface $cookieJar = null





* Visibility: **protected**


### $client

    protected \GuzzleHttp\Client $client = null





* Visibility: **protected**


### $defaultLocationId

    protected integer $defaultLocationId = null





* Visibility: **protected**


### $locations

    protected array<mixed,\Tenth\MyTotalComfort\Location> $locations = array()





* Visibility: **protected**


### $zones

    protected array<mixed,\Tenth\MyTotalComfort\Zone> $zones = array()





* Visibility: **protected**


### $email

    private string $email





* Visibility: **private**


### $password

    private string $password





* Visibility: **private**


Methods
-------


### __construct

    mixed Tenth\MyTotalComfort::__construct(string $email, string $password, \GuzzleHttp\Cookie\CookieJarInterface $cookieJar, array|object $cache)

MyTotalComfort constructor.  Pass login arguments.



* Visibility: **public**


#### Arguments
* $email **string** - &lt;p&gt;Login email address.&lt;/p&gt;
* $password **string** - &lt;p&gt;Login password.&lt;/p&gt;
* $cookieJar **GuzzleHttp\Cookie\CookieJarInterface** - &lt;p&gt;Optional. Cookie jar to be used if desired.  Useful
for allowing TCC logins to persist between script runs.  If not provided, one will be created.&lt;/p&gt;
* $cache **array|object** - &lt;p&gt;Entity used for caching system state and configuration info.  Can help reduce server calls.&lt;/p&gt;



### request

    mixed|\Psr\Http\Message\ResponseInterface Tenth\MyTotalComfort::request(string $method, string $uri, array $options)

Wrapper for the Guzzle request method.  Detects when the client is not logged in, and executes the login.



* Visibility: **public**


#### Arguments
* $method **string** - &lt;p&gt;&#039;POST&#039;, &#039;GET&#039;, etc.&lt;/p&gt;
* $uri **string** - &lt;p&gt;The URI to which the request is to be sent.&lt;/p&gt;
* $options **array** - &lt;p&gt;Guzzle Client options.&lt;/p&gt;



### getLocations

    array<mixed,\Tenth\MyTotalComfort\Location> Tenth\MyTotalComfort::getLocations(boolean $reload)

Gets the list of locations available in the current context.



* Visibility: **public**


#### Arguments
* $reload **boolean** - &lt;p&gt;When true, sends a request (or multiple requests) to the server.  Otherwise, simply
returns the list stored in the cache.&lt;/p&gt;



### getLocation

    \Tenth\MyTotalComfort\Location Tenth\MyTotalComfort::getLocation(integer|null $id, array<mixed,mixed> $dataFromCaller)

Gets a particular location within the user context.



* Visibility: **public**


#### Arguments
* $id **integer|null** - &lt;p&gt;The ID number of the location desired, or null for the default location.&lt;/p&gt;
* $dataFromCaller **array&lt;mixed,mixed&gt;** - &lt;p&gt;Data to be included in the Location gleaned from the caller.&lt;/p&gt;



### getZone

    \Tenth\MyTotalComfort\Zone Tenth\MyTotalComfort::getZone(integer|null $id, array<mixed,mixed> $dataFromCaller)

Gets a particular zone within the user context.



* Visibility: **public**


#### Arguments
* $id **integer|null** - &lt;p&gt;The ID number of the zone desired.  Required.&lt;/p&gt;
* $dataFromCaller **array&lt;mixed,mixed&gt;** - &lt;p&gt;Data to be included in the Zone gleaned from the caller.&lt;/p&gt;



### getZonesByLocation

    array<mixed,\Tenth\MyTotalComfort\Zone> Tenth\MyTotalComfort::getZonesByLocation(integer|\Tenth\MyTotalComfort\Location $location, boolean $reload)

Gets all of the zones in a single location.



* Visibility: **public**


#### Arguments
* $location **integer|[integer](Tenth-MyTotalComfort-Location.md)** - &lt;p&gt;A Location object or the id of a location.&lt;/p&gt;
* $reload **boolean** - &lt;p&gt;When true, the list is loaded fresh from the server.&lt;/p&gt;



### login

    boolean Tenth\MyTotalComfort::login()

The login function.  Wraps the web client's request to https://www.mytotalconnectcomfort.com/portal/?timeout=True



* Visibility: **protected**




### loadZonesInLocation

    array<mixed,\Tenth\MyTotalComfort\Zone> Tenth\MyTotalComfort::loadZonesInLocation(integer $locationId)





* Visibility: **protected**


#### Arguments
* $locationId **integer**



### addZonesFromHtml

    array<mixed,\Tenth\MyTotalComfort\Zone> Tenth\MyTotalComfort::addZonesFromHtml(string $html, integer $pageNumber, integer $locationId)





* Visibility: **protected**


#### Arguments
* $html **string**
* $pageNumber **integer**
* $locationId **integer**


