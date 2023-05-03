<h1> Welcome to the Mist vBLE Android SDK Manual! </h1>

## Table of Contents:     
1. [Introduction](#Introduction)   
2. [System requirements](#system-requirements)   
3. [Installation](#installation)
    - [Installation using Maven Central](#installation-using-maven-central)  
    - [Installation - Manually using framework](#installation-using-maven-central)
4. [Concepts](#concepts)
    1. [App Permissions](#app-permissions)
    1. [Access Token](#access-token)
    1. [Floor Plan](#floor-plan---mistmap)
    1. [Positioning AP](#positioning-of-ap)
    1. [Path towards floor plan](#path-towards-the-floor-plan---for-wayfinding-use-case)
    1. [Virtual Beacon](#virtual-beacons)
    1. [Zones](#zones)
    1. [App Wakeup](#app-wakeup)                 
5. [Integration steps](#integration-steps)    
6. [Methods Available in IndoorLocationManager](#methods-available-in-indoorlocationmanager)
7. [FAQs](https://github.com/mistsys/mist-vble-ios-sdk/wiki/FAQs)    
      
   

# Introduction

The Indoor Location Service and Outdoor Location Service differ significantly. This is because most Outdoor Location Services rely on GPS and other Global Navigation Satellite Systems (GNSS), which are obstructed by buildings' roofs and walls. Consequently, GPS is not a suitable solution for our case study in terms of accuracy.
To attain Indoor Location Services, we utilize MistSDK, which employs BLE technology for indoor positioning, wayfinding systems, proximity notification, and other functions.

<u><b>MistSDKDR - Mist Software Development Kit Dead Reckoning.</u></b>
> By leveraging Mist's 16 vBLE antenna array Access point, Mist SDK facilitates an indoor blue dot experience. With this SDK, you will have the ability to determine the user's location and deliver proximity-based notifications utilizing Mist's patented vBeacon technology.<br><br>__Why the word Dead Reckoning?__ <br>
MistSDK employs a dead reckoning technique to compute the user's current location. It does so by using their previous location and extrapolating it based on known and estimated speeds over elapsed time. This implies that DR is devised to make use of all available location data that a user had when connected and continues to function as though the client is connected, even when facing disconnections or interruptions in the connection.

<br>
<u>Important services offered by our Mist SDK: </u>

- Indoor positioning system,
    - Marking and chasing the blue dot in Mist Map.
- Virtual beacon.
    - A Beacon, which is not actually present, but we are making an illusion of the beacon’s availability - (It can be done in mist portal, and we can create and place the beacon anywhere we want)
- Virtual Proximity notification.
    - Pushing a Notification to the nearest device when there is a need. (Ex: SOS) 
- Wayfinding
    - To provide directions to the point of interest.


## System requirements  

1. Hardware Requirements:
    <ol type="a">
    <li> <a href=https://www.juniper.net/us/en/products/access-points.html?filters=ble-antenna:vble-array>Mist Access Point with vBLE support (AP)</a> - very important</li>
    - Mist uses an AP with 16 vBLE Antennas to get the position of device in the floor.
    <li><b>Android Mobile</b> - since Android emulator doesn’t have Bluetooth support, we need physical device with BLE support to test the SDK.</li>
    </ol>
 
2. Software Requirements:
    <ol type="a">
    <li> Android Studio: 4.0 or later. </li>
    <li> Minimum Android SDK: API 26. </li>
    <li> Target Android SDK: API 29. </li>
    <li> Access to <a href="https://manage.mist.com/signin.html#!signIn">Mist Account </a>
    <li> Mobile SDK secret</li>
    </ol>


# Installation 
## Installation using Maven Central        
To get started with maven central go to settings.gradle and in plugin management, update
  
```groovy
pluginManagement { 
   repositories { 
      --- 
     maven { url "https://mvnrepository.com/artifact/com.mist/core-sdk-beta" } 
   } 
} 
```
and, Add the following to your app module build.gradle, this will take care of both Mist Core SDK and DR SDK.

```groovy
implementation 'com.mist:core-sdk-beta:3.0.1'
```
Add `import com.mist.android.*;` to get started.


## Installation - Manually using the framework
While manually setting up SDK, include both 'Mist Core SDK' and 'DR SDK' in your application project.
* Download 'mist-framework.aar' and 'mist-mobile.aar' from [SDK Releases](https://github.com/mistsys/mist-vble-android-sdk/tree/master/Library)
* Add following to app/build.gradle in dependencies

   ```groovy
   implementation(name:'mist-framework', ext:'aar')
   implementation(name:'mist-mobile', ext:'aar')
   implementation fileTree(include: ['*.jar'], dir: 'libs')
   ```
* In project/build.gradle, add following in repositories, 

   ```groovy
   flatDir { dirs 'libs'}
   ```
* Add `import com.mist.android.*;` to get started.
          
# Concepts 
#### Things needed to make SDK ready to work.
There are some of the important steps to be configured initially to get started with an SDK
1. App Permissions.    
2. Access token.
3. Floor plan - (MistMap)
4. The positioning of Access point (AP) in floor plan.

And the following are necessary on the need basis,
1. Path towards the floor plan.
2. The Virtual beacons as per our needs.
3. Region/ Zones.
4. App wakeup.

## App Permissions

Mist SDK will require Bluetooth and location services to function on your device. Declare the following permission(s) in your application manifest file. For example:

   ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
   ```
**ACCESS_BACKGROUND_LOCATION** and **FOREGROUND_SERVICE** permission is required when running the SDK  in background.

Now we are done with adding permissions.The Next step is to create an access token to enroll the device to Mist Cloud.

## Access Token

Access token is the secret key which can be created from the [Mist portal](https://manage.mist.com/signin.html#!signIn) to authenticate the identity of an organization to Mist SDK.

<u>Why is this Access token for?</u>: <br>
    Mist is the platform that provides a solution to Indoor location Service. So, we must ensure that our potential clients (A Business which wants to use the SDK) should be registered as an organization to our Mist portal.
    <br>
    <u> Token Creation Steps:</u>
- To create an access token, we should have registered to [Mist portal](https://manage.mist.com/signin.html#!signIn) 
- Go to Organization --> Mobile SDK as,        

<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232499-aaa34657-c2e0-4a86-ba3c-75faa2b15c40.png">

- Create a new invitation. It will ask for the organization name and once you give the name and hit save, you will get your token, Refer the image for better understanding.
        
<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232538-4dcb2445-b54c-47ec-b8b1-8f2bbaddf16a.png">



## Floor plan - (MistMap)

- Our goal is to provide Indoor Location service, which entails navigating within buildings. Therefore, we require a map, specifically a floor plan of the building.
- With the help of mist portal, we can be able to upload the Floor plans and that will act as the Map. We term that as __MistMap__

<u>Maps Supported</u>
- Mist map: Map Type (jpeg, png, gif)
- Micello
- Jibestream

Conversion from Mist Coordinates to other maps __Jibestream__:<br>
jibestreamX = (mistX*1000)/mmpp
jibestreamY = (mistY*1000)/mmpp

Where mmpp is MilliMeterPerPixel which is specific to map and will be provided by jibestream itself

<u>How to add the Floor Plan in Mist Portal:</u>

- Go to __Location--> Live View__ – here it will show all of the existing floorplans, if there are none then it will tell you to add the floorplan with a button.
<img width="731" alt="Screenshot 2023-04-15 at 8 26 32 PM" src="https://user-images.githubusercontent.com/122332297/232232555-c68cd442-fd37-4d93-8a4f-0399a120972d.png">


- To add a floor plan, click on the __"Add FloorPlan"__ or __"Import FloorPlan"__ button based on your requirements. You will be prompted to provide a name for the floor. Once you have entered the name, press __"Enter"__, and you will be asked to upload the floor plan image. Simply drag and drop the image into the designated area and click on the __"Upload"__ button.
<img width="540" alt="Screenshot 2023-04-15 at 8 26 39 PM" src="https://user-images.githubusercontent.com/122332297/232232572-84a5fe71-919d-437b-8881-5ec656be39fa.png">


- The final step in configuring the floor plan is to add the PPM (Pixels per meter) value. This indicates the distance in meters that each pixel on the floor plan represents.
    
## Positioning of AP

Positioning the AP in Mist Portal exactly as it is in the real world is crucial. Failing to do so will result in an inconsistent Mist Point, rendering it useless due to its lack of accuracy.

<u>How to position the AP in the floor plan in <b>Mist Portal</b></u>

Go to __Location -> Live View -> Setup Floorplan__, from here you can see the list of APs that are claimed to that site and move them around to whereever you want. 

This is one of the examples of floor plan with AP installed.

<img width="601" alt="Screenshot 2023-04-15 at 8 26 46 PM" src="https://user-images.githubusercontent.com/122332297/232232592-96ab55a3-d677-4585-8a27-bdc85eb06344.png">


## Path towards the floor plan. - (For Wayfinding use case)

Wayfinding paths can be created to help the location estimate gravitate towards the paths drawn out. To generate the path, we can use the Mist portal and define the route directly on the map. For that

- Go to Location -> Live View -> Choose the floor plan
- Click the __Wayfinding paths__ button
<img width="477" alt="Screenshot 2023-04-15 at 8 26 50 PM" src="https://user-images.githubusercontent.com/122332297/232232602-4307212f-6ede-48dc-b529-7e3fddd932db.png">

- You will see the Following options
<img width="265" alt="Screenshot 2023-04-15 at 8 26 54 PM" src="https://user-images.githubusercontent.com/122332297/232232612-16ebbbc8-3fb5-49ee-9fa3-e43119b56c0c.png">

- Draw paths in areas where there will be people walking and moving through, be sure to draw paths in every area where you intended to utilize the SDK clients.
<img width="310" alt="Screenshot 2023-04-15 at 8 26 59 PM" src="https://user-images.githubusercontent.com/122332297/232232619-f0b3a1b5-9b9a-45bd-8b50-2547c6395116.png">

for more [https://www.mist.com/documentation/adding-wayfinding-paths/]

## Virtual Beacons

vBeacons are a Mist-patented technology that enables the provision of proximity-related information. The advantage of vBeacons is that they can be placed anywhere on the floorplan without concerns about battery life or relocation issues. Similar to real beacons, ranging APIs can be used for vBeacons. It’s important to note that these do not act as a stand in for real beacons and are only for proximity-related information. Meaning that placing these vBeacons on your floorplan will not help increase accuracy.

__To add the vBeacons,__
- Go to __Location->Live View->__ select the floor plan->click the __Beacons and Zones__
<img width="512" alt="Screenshot 2023-04-15 at 8 30 28 PM" src="https://user-images.githubusercontent.com/122332297/232232669-7b02012f-0cbc-4774-9fa5-08f1109508cc.png">

- Now the user can create and move the vBeacon wherever he wants. All the Green circles are vBeacons
<img width="334" alt="Screenshot 2023-04-15 at 8 27 05 PM" src="https://user-images.githubusercontent.com/122332297/232232694-1e353cfa-7e93-4bea-b953-15e40cad7a46.png">


- Furthermore, we have the flexibility to customize the beacon according to your requirements. If you wish to remove a beacon, you can choose the "__Remove__" option, or if you want to make any modifications to the beacon, you can select the "__Edit__" option.
<img width="330" alt="Screenshot 2023-04-15 at 8 27 09 PM" src="https://user-images.githubusercontent.com/122332297/232232706-fa801797-5392-4e7d-bd4c-6ee8c0058bf4.png">


- If you intend to edit a beacon, you should fill the necessary details in the edit popup and save the changes. On the other hand, if you wish to delete a beacon, simply click the "__Delete__" button.
<img width="508" alt="Screenshot 2023-04-15 at 8 27 13 PM" src="https://user-images.githubusercontent.com/122332297/232232711-5f4103b5-d0e6-4829-a782-0f80942be72d.png">



## Zones

- A zone is a customized area defined on the Mist map that enables notifications to be sent to provide location-specific information to customers. We can send notifications when a user enters the specified zone in the Mist portal.
- To add zones, Go to Location->Live View-> select the floor plan->click the Beacons and Zones.
- And click add location Zone and drag the area on the floor plan to create the zone.
- Refer the highlighted area in the image for the zone.
<img width="282" alt="Screenshot 2023-04-15 at 8 27 18 PM" src="https://user-images.githubusercontent.com/122332297/232232716-94a229c9-3229-4747-ac6e-afe83d879977.png">
    
As same as virtual beacons, we have options to edit and delete the zones.

## App Wakeup

App wakeup refers to the act of bringing the app back to an active state when it enters the range of a registered beacon. This feature is primarily related to the app itself and not the SDK. However, you can initiate the SDK in the background when you receive the callback in the killed state and utilize it for analytics purposes instead of navigation or location.

In Android, we are using ALTBeacon to achieve AppWakeup.

<br> 

# Integration Steps:       

1. Import MistSDK

    _Java_:
    ```java 
    import com.mist.android.*; 
    ```
    _Kotlin_:
    ```kotlin
    import com.mist.android.*
    ```
    We can also import the specific classes when needed. 

    ```java 
    import com.mist.android.IndoorLocationManager 
    import com.mist.android.IndoorLocationCallback 
    import com.mist.android.MapsListCallback 
    import com.mist.android.ZoneCallback 
    import com.mist.android.VirtualBeaconCallback 
    import com.mist.android.ClientInformationCallback 
    ```
    
2. Create and Initialize the SDK with the access token that we get through token creation process.

    _Java_:
    ```java 
    private IndoorLocationManager indoorLocationManager; 
    //in between statements 
    indoorLocationManager = IndoorLocationManager.getInstance(this, "Access Token>"); 
    ```
    _Kotlin_:
    ```kotlin
    private var indoorLocationManager : IndoorLocationManager = IndoorLocationManager.getInstance(this,"<Access Token>") 
    ```
3. Implement the current class with the  IndoorLocationCallback interface. 
   
    _Java_:
    ```java 
    public class MistSdkManager implements IndoorLocationCallback{
       // stmts
    }  
    ```
    _Kotlin_:
    ```kotlin
    public class MistSdkManager: IndoorLocationCallback{
      //stmts
    } 
    ```
4. And override all the required methods as stated in the IndoorLocationCallback so that the app will compile without any issues. 
5. Start Listening to the beacons which are relevant to organization along with the IndoorLocationCallback. 
    
    _Java_:
    ```java 
    indoorLocationManager.start(this);  
    ```
    _Kotlin_:
    ```kotlin
    indoorLocationManager.start(this) 
    ```

6. Once we have taken all the above steps, we will be able to get all the required information in the respective Callbacks. 

7. There are roughly around five callbacks available, and they are  
    <ol type ="a">
        <li>IndoorLocationCallback.</li>
        <li>ZoneCallback.</li>
        <li>MapsListCallback.</li>
        <li>VirtualBeaconCallback.</li>
        <li>ClientInformationCallback.</li>
    </ol>
    
8. Let's go through all of the callbacks in detail.
<br><br>
#### IndoorLocationCallback
<u> Required methods to be overridden. </u>
      
      void onRelativeLocationUpdated(MistPoint relativeLocation) 
      void onMapUpdated(MistMap map)
      void onError(ErrorType errorType, String errorMessage)
  
<u>Optional method</u>
      
       default void onReceivedOrgInfo(String tokenName, String orgID)  

<u>onRelativeLocationUpdated</u>

This method is a part of  _IndoorLocationCallback_ and it is mandatory to be overridden. 
The main purpose of this method is to provide _relativeLocation_ of type _MistPoint_, which provides the detailed information about the current location of the device. 

><center> MistPoint </center>

| Attribute    | Data Type    | Description                                          |
| ------------ | ------------ | ---------------------------------------------------- |
| x            | double       | X-coordinate of the MistPoint in the MistMap.        |
| y            | double       | Y-coordinate of the MistPoint in the MistMap.        |
| hasMotion    | boolean      | Indicates if the MistPoint has motion.               |
| speed        | double       | Speed of the MistPoint.                              |
| mstPointType | MSTPointType | Type of the MistPoint (Cloud, Device, or LastKnown). |
| latency      | double       | Latency of the MistPoint.                            |
| heading      | double       | Heading of the MistPoint.                            |
| map          | MistMap      | The MistMap that the MistPoint belongs to.           |
| lat          | double       | Latitude of the MistPoint in the real-world.         |
| lon          | double       | Longitude of the MistPoint in the real-world.        |

<u>Example:</u>

_Java_:
```java 
@Override 
public void onRelativeLocationUpdated(MistPoint relativeLocation) { 
   Log.d("", "relativeLocation" + relativeLocation.toString()); 
} 
```
_Kotlin_:
```kotlin
 override fun onRelativeLocationUpdated(relativeLocation: MistPoint?) { 
   Log.d("", "relative location" + relativeLocation.toString()) 
} 
```

<u>onMapUpdated.</u>

   <ul> 
       <li>It will be triggered in the following situations.</li>
       <ul>
           <li>initially when the mobile receives relativeLocation</li>
           <li>And the current floor plan has been changes - (If user moves from one floor to another)</li>
       </ul>
       <li>It is also the required method and should be overridden without fail.</li>
  </ul>

><center> MistMap </center>
| Name                  | Data Type           | Description                                                       |
| --------------------- | ------------------- | ----------------------------------------------------------------- |
| name                  | String              | The name of the map.                                              |
| type                  | String              | The type of the map.                                              |
| width                 | Integer             | The width of the map.                                             |
| height                | Integer             | The height of the map.                                            |
| widthM                | Double              | The width of the map in meters.                                   |
| heightM               | Double              | The height of the map in meters.                                  |
| ppm                   | Double              | The number of pixels per meter.                                   |
| id                    | String              | The unique ID of the map.                                         |
| siteId                | String              | The ID of the site that the map belongs to.                       |
| orgId                 | String              | The ID of the organization that the map belongs to.               |
| createdTime           | Integer             | The timestamp of when the map was created.                        |
| modifiedTime          | Integer             | The timestamp of when the map was last modified.                  |
| url                   | String              | The URL of the map.                                               |
| thumbnailUrl          | String              | The URL of the map's thumbnail image.                             |
| orientation           | Integer             | The orientation of the map.                                       |
| wayfinding            | Wayfinding          | The wayfinding information for the map.                           |
| latLongBR             | LatLong             | The latitude and longitude of the bottom right corner of the map. |
| latLongTL             | LatLong             | The latitude and longitude of the top left corner of the map.     |
| wayfindingPath        | MistPath            | The path information for the map's wayfinding.                    |
| sitesurveyPath        | ArrayList<MistPath> | The path information for the map's site survey.                   |
| wallPath              | MistPath            | The path information for the map's wall.                          |
| occupancyLimit        | long                | The occupancy limit for the map.                                  |
| intendedCoverageAreas | List                | A list of the intended coverage areas for the map.                |
| isLocked              | boolean             | Whether or not the map is locked.                                 |

><center> MistPath </center>
| Name     | Data Type           | Description                                                                                                                                                              |
| -------- | ------------------- | ---------------|
| name     | String              | The name of the node.                                                                                                                                                    |
| position | NodePosition        | The position of the node.                                                                                                                                                |
| edges    | Map<String, String> | A map containing the edges of the node. The keys are the IDs of the nodes that are connected to this node, and the values are the IDs of the edges connecting the nodes. |
><center> Wayfinding </center>
| Name       | Data Type  | Description                            |
| ---------- | ---------- | -------------------------------------- |
| default    | String     | The default wayfinding method.         |
| jibestream | Jibestream | The Jibestream wayfinding information. |
| micello    | Micello    | The Micello wayfinding information.    |
><center> Jibestream </center>
| Name         | Data Type | Description                                                      |
| ------------ | --------- | ---------------------------------------------------------------- |
| venueId      | String    | The ID of the Jibestream venue.                                  |
| mapId        | String    | The ID of the Jibestream map.                                    |
| ppm          | String    | The number of pixels per meter for the Jibestream map.           |
| clientId     | String    | The client ID for the Jibestream API.                            |
| clientSecret | String    | The client secret for the Jibestream API.                        |
| customerId   | String    | The customer ID for the Jibestream API.                          |
| endpointUrl  | String    | The endpoint URL for the Jibestream API.                         |
| mmpp         | String    | The mmpp value of the Jibestream map                             |
| id           | String    | The unique identifier of the Jibestream wayfinding configuration |
><center> Micello </center>
| Name            | Data Type       | Description                                                            |
| --------------- | --------------- | ---------------------------------------------------------------------- |
| accountKey      | String          | The account key of the map                                             |
| mapId           | String          | The ID of the map                                                      |
| scaleRatio      | Double          | The scale ratio of the map                                             |
| drawingId       | String          | The ID of the drawing in the map                                       |
| geoId           | Object          | The ID of the geographical location in the drawing                     |
| defaultLevelId  | String          | The ID of the default level in the map                                 |
| cid             | String          | The ID of the category associated with the drawing                     |
| did             | String          | The ID of the department associated with the drawing                   |
| lid             | String          | The ID of the level associated with the drawing                        |
| imageUrl        | String          | The URL of the image associated with the drawing                       |
| zoomLevel       | Object          | The zoom level of the map                                              |
| enablePOI       | Object          | Indicates if points of interest are enabled for the map                |
| transformParams | TransformParams | The parameters used for transforming the map image to its correct size |
><center> LatLong </center>
| Name | Data Type | Description                       |
| ---- | --------- | --------------------------------- |
| lat  | Double    | The latitude value of a location  |
| lng  | Double    | The longitude value of a location |
><center> PathNode </center>
| Name       | Data Type      | Description                              |
| ---------- | -------------- | ---------------------------------------- |
| coordinate | String         | The coordinate of the MistPath.          |
| name       | String         | The name of the MistPath.                |
| nodes      | List<PathNode> | The list of nodes that make up the path. |
| pathID     | String         | The ID of the MistPath.                  |
><center> NodePosition </center>
| Name | Data Type | Description                            |
| ---- | --------- | -------------------------------------- |
| x    | double    | The X-coordinate of the node position. |
| y    | double    | The Y-coordinate of the node position. |
><center> TransformParams </center>
| Name      | Data Type    | Description                                      |
| --------- | ------------ | ------------------------------------------------ |
| lid       | Integer      | Level ID                                         |
| transform | List<Double> | List of transformation parameters                |
| did       | Integer      | Drawing ID                                       |
| mercToNat | List<Double> | List of mercator-to-native transformation values |
| cid       | Integer      | Coordinate ID                                    |

<u>Example:</u>

_Java_:
```java 
@Override 
public void onMapUpdated(MistMap map) { 
   Log.d("", "current map detail" + map.toString()); 
} 
```
_Kotlin_:
```kotlin
override fun onMapUpdated(map: MistMap?) { 
   Log.d("", "current map detail" + map.toString()) 
} 
```

<u>didErrorOccur(_ withError:,withErrorMessgage).</u>

This method will get called if the SDK faces any error rather than getting any positive response. And it will help us by giving two values
1. errorMessage of type NSString,
2. errorType of type ErrorType Enum.

><center> ErrorType </center>
| Property | What it infers| 
|----|----|
.noResponse | This will be thrown when Mist cloud cannot send a response to the device.
.responseParseError| This will be thrown, if we could not be able to parse the response from Mist server.
.noBeaconsDetected | It will be thrown when there is no beacon available to scan.
.noConnectionToCloud | It will be thrown when we cannot be able to establish a connection to our __Mist cloud__.
.noDataConnection | It will be thrown when our device has no internet connection.
.authFailure | If SDK could not authorize, we will get this issue.
.serverOverloaded | This error will be thrown if our server is already overloaded, and it cannot process our request.
.sdkNotStarted | This will be thrown when the SDK itself is not running.

<br>

<u>Example:</u>

_Java_:
```java
@Override 
public void onError(ErrorType errorType, String errorMessage) { 
  // Handle the Error cases here 
   Log.d("", "Error Type" + errorType.toString()+ "And Error message is :" + errorMessage); 
} 
```
_Kotlin_:

```kotlin
override fun onError(errorType: ErrorType?, errorMessage: String?) { 
   // Handle the Error cases here 
   Log.d("", "Error Type" + errorType.toString() + "And Error message is :" + errorMessage) 
} 
```

<u>didReceivedOrgInfo</u>

This method will get called if the SDK can successfully authenticate our organization with an access token.
It will give is the following values
1. __TokenName__ of type __String__.
2. __OrgID__ of type __String__.

<u>Example:</u>

_Java_:

```java 
@Override 
public void onReceivedOrgInfo(String tokenName, String orgID) { 
   IndoorLocationCallback.super.onReceivedOrgInfo(tokenName, orgID); 
   Log.d("", "Token Name" + tokenName + "And Org ID :" + orgID); 
} 
```
_Kotlin_:

```kotlin
override fun onReceivedOrgInfo(tokenName: String?, orgID: String?) { 
   super.onReceivedOrgInfo(tokenName, orgID) 
   Log.d("", "Token Name" + tokenName + "And Org ID :" + orgID) 
} 
```

##### <u>ZonesDelegate.</u>

As we already went through, a zone is a custom area defined on the Mist map to get the notification to provide vicinity related information to your customer. And this callback will get triggered when a device enters/exits the defined zone area in the Mist portal.  

- ```kotlin 
    void didEnterZone(MistZone mistZone);
    ```
- ```kotlin 
    void didExitZone(MistZone mistZone);
    ```

<u>didEnterZone</u>

This callback will be triggered when the app enters our monitoring region - (The area we marked as a zone in our MistMap)

<u>Example:</u>
_Java_:
```java 
@Override
public void didEnterZone(MistZone mistZone) {
   Log.d("", "region" + mistZone.toString());
}
```
_Kotlin_:
```kotlin
override fun didEnterZone(mistZone: MistZone?) {
   Log.d("", "region" + mistZone.toString())
}
```

<u>didExitZone(_ mistZone: MistZone)</u>

This callback will be triggered when the app exits from our monitoring region - (The area we marked as a zone in our MistMap)
Both above methods give us a __mistZone__ object of type __MistZone.__

<u>Example:</u>

_Java_:
```java 
@Override
public void didExitZone(MistZone mistZone) {
   Log.d("", "region" + mistZone.toString());
}
```
_Kotlin_:
```kotlin
override fun didExitZone(mistZone: MistZone?) {
   Log.d("", "region" + mistZone.toString())
}
```

> Note: Both methods are optional methods- means that no need to override if any class conforming to ZoneCallback.

<br>

><center> MistZone </center>
| Name           | Data Type    | Description                                        |
| -------------- | ------------ | -------------------------------------------------- |
| timestamp      | String       | The timestamp of the zone event                    |
| origin         | Integer      | The origin of the zone event                       |
| level          | Integer      | The level of the zone event                        |
| recipient      | String       | The recipient of the zone event                    |
| recipientID    | Object       | The ID of the recipient of the zone event          |
| name           | String       | The name of the zone event                         |
| userID         | String       | The user ID associated with the zone event         |
| orgID          | String       | The organization ID associated with the zone event |
| siteID         | String       | The site ID associated with the zone event         |
| mapID          | String       | The map ID associated with the zone event          |
| clientType     | String       | The client type associated with the zone event     |
| isRandom       | Boolean      | Whether the zone event is random or not            |
| zoneID         | String       | The zone ID associated with the zone event         |
| zonePosition   | ZonePosition | The position of the zone                           |
| trigger        | String       | The trigger associated with the zone event         |
| time           | String       | The time of the zone event                         |
| sinceTime      | String       | The time since the zone event                      |
| timeEpoch      | Integer      | The epoch time of the zone event                   |
| sinceTimeEpoch | Integer      | The epoch time since the zone event                |
| sessionID      | String       | The session ID associated with the zone event      |
| duration       | Integer      | The duration of the zone event                     |
<br>


><center> ZonePosition </center>
| Name | Data Type | Description                           |
| ---- | --------- | ------------------------------------- |
| x    | Double    | The x coordinate of the zone position |
| y    | Double    | The y coordinate of the zone position |
| z    | Double    | The z coordinate of the zone position |


<u>MapsListCallback.</u>

```kotlin
void didReceivedAllMaps(ArrayList<MistMap> mistMaps);
```
1. This callback will give us maps for all sites in the entire organization. It gives us the __array of maps__ which is supposed to be of __MistMap__ type (properties were explained in detail – onMapUpdated callback explanation.).
2. And it is a mandatory method to be overridden, if the class wants to conform __MapsListCallback__.

<u>Example:</u>

_Java_:
```java 
@Override
public void didReceivedAllMaps(ArrayList<MistMap> mistMaps) {
   this.availableMaps = mistMaps;
}

```
_Kotlin_:
```kotlin
override fun didReceivedAllMaps(mistMaps: ArrayList<MistMap>?) {
   this.availableMaps = mistMaps
}
```

<u>VirtualBeaconCallback.</u>

As we already know, vBeacon  can provide proximity related information and the good thing is you can move these vBeacon wherever we want to place them in your floorplan and never have to worry about any battery or relocation problems. And it will work as exactly same as physical beacon. 

<u>Required methods to be overridden.</u>

1. didRangeVirtualBeacon
    ```kotlin
    void didRangeVirtualBeacon (MistVirtualBeacon mistVirtualBeacon);
    ```
    Using this callback, we can get the current ranging beacon around us.

<u>Example:</u>

_Java_:
```java 
@Override
public void didRangeVirtualBeacon(MistVirtualBeacon mistVirtualBeacon) {
   Log.d("", "ranging beacon" + mistVirtualBeacon.toString());
}
```
_Kotlin_:
```kotlin
   override fun didRangeVirtualBeacon(mistVirtualBeacon: MistVirtualBeacon?) {
   Log.d("", "ranging beacon" + mistVirtualBeacon.toString())
}
```

<u>Optional method can be overridden on the need basis.</u>

1.  onVirtualBeaconListUpdated

    It will return all the available virtual beacons placed on the floorplan whenever its position and other details are changed from the Mist portal.

    ```kotlin
    void onVirtualBeaconListUpdated(MistVirtualBeacon[] virtualBeacons);
    ```


<u>Example:</u>

_Java_:
```java 
@Override
public void onVirtualBeaconListUpdated(MistVirtualBeacon[] virtualBeacons) {
   this.availablevBeacons = virtualBeacons;
}
```
_Kotlin_:
```kotlin
override fun onVirtualBeaconListUpdated(virtualBeacons: Array<out MistVirtualBeacon>?) {
   this.availblevBeacons = virtualBeacons
}
```
It returns the object/ array of Objects of the type __MistVirtualBeacon.__

<u>Properties of MistVirtualBeacon</u>

><center> MistVirtualBeacon </center>
| Name           | Data Type      | Description                                               |
| -------------- | -------------- | --------------------------------------------------------- |
| orgID          | String         | ID of the organization where the virtual beacon belongs   |
| siteID         | String         | ID of the site where the virtual beacon belongs           |
| mapID          | String         | ID of the map where the virtual beacon is located         |
| vbID           | String         | ID of the virtual beacon                                  |
| vbUUID         | String         | UUID of the virtual beacon                                |
| vbMajor        | Long           | Major value of the virtual beacon                         |
| vbMinor        | Long           | Minor value of the virtual beacon                         |
| power          | String         | Power status of the virtual beacon                        |
| power_mode     | String         | Power mode of the virtual beacon                          |
| message        | String         | Message associated with the virtual beacon                |
| created_time   | Long           | Timestamp when the virtual beacon was created             |
| modified_time  | Long           | Timestamp when the virtual beacon was last modified       |
| tag_id         | String         | Tag ID associated with the virtual beacon                 |
| name           | String         | Name of the virtual beacon                                |
| url            | String         | URL associated with the virtual beacon                    |
| position       | BeaconPosition | Position of the virtual beacon in 3D space                |
| additionalInfo | AdditionalInfo | Additional information associated with the virtual beacon |
<br>

><center> BeaconPosition </center>
| Name | Data Type | Description                                 |
| ---- | --------- | ------------------------------------------- |
| x    | Double    | X-coordinate of the virtual beacon position |
| y    | Double    | Y-coordinate of the virtual beacon position |
| z    | Double    | Z-coordinate of the virtual beacon position |
<br>

><center> AdditionalInfo </center>
| Name        | Data Type | Description                                                               |
| ----------- | --------- | ------------------------------------------------------------------------- |
| userID      | String    | ID of the user associated with the virtual beacon                         |
| clientType  | String    | Type of the client device used to detect the virtual beacon               |
| isRandom    | Boolean   | Flag indicating if the virtual beacon was detected randomly               |
| proximity   | String    | Proximity status of the virtual beacon                                    |
| distance    | Double    | Distance of the virtual beacon from the client device                     |
| rssi        | Double    | Received Signal Strength Indication of the virtual beacon                 |
| timestamp   | String    | Timestamp when the virtual beacon was detected                            |
| orientation | Long      | Orientation of the client device when the virtual beacon was detected     |
| direction   | String    | Direction of the client device when the virtual beacon was detected       |
| timeEpoch   | Long      | Epoch time when the virtual beacon was detected                           |
| timezone    | String    | Timezone of the client device when the virtual beacon was detected        |
| tzoffset    | Long      | Timezone offset of the client device when the virtual beacon was detected |
| origin      | Long      | Origin ID of the virtual beacon                                           |
| level       | Long      | Level ID of the virtual beacon                                            |
| recipient   | String    | Recipient of the virtual beacon message                                   |
| recipientID | Object    | ID of the recipient of the virtual beacon message                         |
<br>


7. And finally, we simply call the stop function in the indoor Location manager to stop the SDK.
    
    a. _Java_: `indoorLocationManager.stop();`

    b. _Kotlin_: `indoorLocationManager.stop()`
<br>
<br>


# Methods Available in IndoorLocationManager
    1. public void start(IndoorLocationCallback indoorLocationCallback);
    2. void stop();
    3. void setVirtualBeaconCallback(VirtualBeaconCallback virtualBeaconCallback);
    4. void setZoneCallback(ZoneCallback zoneCallback);
    5. void setMapsListCallback(MapsListCallback mapCallback);
    6. List<Node> getWayFindingPathTo(Position destination);
    7. static String getMistUUID(Context context);
    8. static void clearSavedUUID(Context context);
    9. void saveClientInformation(String clientName, ClientInformationCallback clientInformationCallback);
    10. void getClientInformation(ClientInformationCallback clientInformationCallback);

## 1 -  start

<ol type="a">
    <li> This method will start the MistSDK.</li>
    <li>It will take an indoorLocationCallback as a parameter.  </li> 
    <li> And it returns void.</li>
    <li>Usage:</li>
</ol>
<br> 


- Java:
    ```java
    indoorLocationManager  = IndoorLocationManager.getInstance(this,"<Access Token>");
    indoorLocationManager.start(this);
    ```
- Kotlin:
    ```kotlin
    var indoorLocationManager : IndoorLocationManager = IndoorLocationManager.getInstance(this,"<Access Token>")
    indoorLocationManager.start(this);
    ```

## 2 - Stop

<ol type="a">
    <li>This method will stop MistSDK.</li>
    <li> It doesn’t take any arguments and return void </li> 
    <li>Usage:</li>
</ol>
<br> 


- Java:
    ```Java
    indoorLocationManager.stop();
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.stop()
    ```
## 3. setVirtualBeaconCallback
* It helps us to set VirtualBeacon callback support to our class.. 
* the class using this method should implement the VirtualBeaconCallback
* Usage:
- Java:
    ```Java
    indoorLocationManager.setVirtualBeaconCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setVirtualBeaconCallback(this)
    ```

## 4. setZoneCallback
* It helps us to set Zone callback support to our class.. 
* the class using this method should implement the ZoneCallback
* Usage:

- Java:
    ```Java
    indoorLocationManager.setZoneCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setZoneCallback(this)
    ```
## 5. setMapListCallback
* It helps us to set MapListcallback support to our class.. 
* the class using this method should implement the setMapsListCallback
* Usage:

- Java:
    ```Java
    indoorLocationManager.setMapsListCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setMapsListCallback(this)

## 6 - getWayfindingPathTo.

<ol type="a">
    <li>This method will return a list of nodes to be traversed when we want to draw the path towards the destination. </li>
    <li>We should pass the destination - (an object of type Position) as an argument.</li> 
    <li>It will return a sequence of nodes to be traversed in an array format of type <b>[Node]</b>.</li>
    <li>Usage:</li>
</ol>
<br> 


- Java:
    ```java
    List<Node> nodes = indoorLocationManager.getWayFindingPathTo(new Position(10,10));
    ```
- Kotlin:
    ```kotlin
   var nodes = indoorLocationManager.getWayFindingPathTo(Position(10.0,10.0))
    ```

## 7 - GetMistUUID.

* MistUUID is the unique user id provided to the user who is in the session actively.  
* This method will give us the current Mist User UUID from the server.  
* This is a class method, so invocation should be via Name of the class. It's like invoking a static method with a reference to a class Name.  
* It doesn’t take any arguments.  
* It returns the unique identifier of type NSUUID to the caller function.
* Usage

<br> 


- Java:
    ```java
    String uniqueUserID = IndoorLocationManager.getMistUUID(this);
    ```
- Kotlin:
    ```kotlin
   var uniqueUserID = IndoorLocationManager.getMistUUID(this)
    ```

## 8 - clearMistUUID.

* If the user wants to remove the user reference id for some reason, they can use clearMistUUI() method.  
* It will clear the current session of the user from backend. And the user can call getMistUUID() again if he wishes to create and get a new id for the current user.  
* It doesn’t take any arguments.  
* Usage:  

- Java:
    ```java
    IndoorLocationManager.clearSavedUUID(this);
    ```
- Kotlin:
    ```kotlin
    IndoorLocationManager.clearSavedUUID(this)
    ```

## 9 - saveClientInformation.

* This method saves the client information to the mist server - (client is the current user in the session).   
* The user can send his name to server via this method, SDK will invoke the API update the username to the server. After this process we can easily find the user in the map via this name.   
* It takes the username and the ClientInformationCallback as a parameter. And it doesn’t return anything. Since this is an asynchronous function, we deal with delegate pattern to get a response from this method.  
* Usage: 

- Java:
    ```java
    indoorLocationManager?.saveClientInformation(" <username> ", with: self)
    ```
- Kotlin:
    ```Kotlin
    indoorLocationManager?.saveClientInformation(" <username> ", with: self)
    ```
<ol type="a" start="6">
<li> And the result will be returned in ClientInformationCallback.</li>
</ol>

## 10 - getClientInformation.

<ol type="a">
    <li>It fetches the client information from the server and returns to the application in the form of **ClientInformationCallback** </li>
    <li>Usage:</li>
</ol>
<br> 

- Java:
    ```java
    indoorLocationManager.getClientInformation(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.getClientInformation(this)
    ```

## ClientInformationDelegate.

1. -(void) onSuccess:(NSString*) clientName;
2. -(void) onError:(ErrorType )errorType andMessage:(NSString*) errorMessage;

<u>OnSuccess</u>
<br>

1. It will be triggered upon the success of the Updating process.
2. It will give us the updated clientName. 

- Java:
    ```java
    @Override
    public void onSuccess(String clientName) {
       Log.d("", "Client Name "+clientName);
    }
    ```
- Kotlin:
    ```kotlin
    override fun onSuccess(clientName: String?) {
      Log.d("", "Client Name $clientName")
    }
    ```

<u>OnError</u>
<br>

1. This will be triggered if there is a failure in the updating process.
2. and it will help us by giving two values
    - errorMessage of type __NSString__,
    - errorType of type __ErrorType__ Enum.
    - (For error type, please go through the list of errors mentioned in the table at the __onError__ section in IndoorLocationCallback.)

- Java:
   ```java
   @Override
   public void onError(ErrorType errorType, String errorMessage) {
      // Handle the Error cases here
       Log.d("", "Error Type" + errorType.toString()+ "And Error message is :" + errorMessage);
   }
   ```
- Kotlin:
    ```kotlin
    override fun onError(errorType: ErrorType?, errorMessage: String?) {
       // Handle the Error cases here
       Log.d("", "Error Type" + errorType.toString() + "And Error message is :" + errorMessage)
    }
    ```






<br> 

