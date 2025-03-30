
<h1> Welcome to the Mist iOS Location SDK Integration Guide! </h1>

## Table of Contents:     
1. [Introduction](#Introduction)   
2. [System requirements](#system-requirements)   
3. [Installation](#installation)
    - [Installation using Cocoa-pods](#installation-using-cocoa-pods)  
    - [Installation using Swift Package Manager](#installation-using-swift-package-manager)
    - [Installation - Manually using framework](#installation---manually-using-framework)
4. [Concepts](#concepts)
    1. [App Permissions](#app-permissions)
    1. [Mobile SDK Token](#access-token)
    1. [Floor Plan](#floor-plan)
    1. [Position Access Points](#positioning-ap)
    1. [WayFinding Paths](#the-path-towards-the-floor-plan---for-wayfinding-use-case)
    1. [Virtual Beacon](#virtual-beacon)
    1. [Zones](#zones)
    1. [App Wakeup](#app-wakeup)                 
5. [Integration steps](#integration-steps)    
7. [Methods Available in IndoorLocationManager (For SDK 3.x.x onwards)](#methods-available-in-indoorlocationmanager-for-sdk-3xx-onwards)
7. [Methods Available in IndoorLocationManager (For older SDK)](#methods-available-in-indoorlocationmanager-for-older-sdk)
8. [FAQs](https://github.com/mistsys/mist-vble-ios-sdk/wiki/FAQs)    
      
   

# Introduction

The Indoor Location Service and Outdoor Location Service differ significantly. This is because most Outdoor Location Services rely on GPS and other Global Navigation Satellite Systems (GNSS), which are obstructed by buildings' roofs and walls. Consequently, GPS is not a suitable solution for our case study in terms of accuracy.
To attain indoor location services, we utilize MistSDK, which employs BLE technology for indoor positioning, wayfinding systems, proximity notification, and other features.

<u><b>MistSDKDR - Mist Software Development Kit Dead Reckoning.</u></b>
> By leveraging Mist's 16 vBLE antenna array Access point, Mist SDK facilitates an indoor blue dot experience. With this SDK, you will have the ability to determine the user's location and deliver proximity-based notifications utilizing Mist's patented vBeacon technology.<br><br>__Why the word Dead Reckoning?__ <br>
MistSDK employs a dead reckoning technique to compute the user's current location. It does so by using their previous location and extrapolating it based on known and estimated speeds over elapsed time. This implies that DR is devised to make use of all available location data that a user had when connected and continues to function as though the client is connected, even when facing disconnections or interruptions in the connection.

<br>
<u>Important features offered by our Mist SDK: </u>

- Indoor Location,
    - Providing the coordinates in the map for your app to draw the blue dot location of the device.
- Virtual Beacon Notification.
    - A beacon, which is not physically present, but a virtual one. A virtual beacon that is added on the web portal and known by your app through the SDK. It provides notifications when the device is near the location of the virtual beacon.
- Virtual Zone notification.
    - Zones are defined on the Mist portal as areas within a map. The SDK provides notifications on going into a zone. 
- Wayfinding Path Information
    - Wayfinding paths are defined on the Mist portal. The SDK provides the coordinate information from the current blue dot to the nearest point in the paths, through the shortest path to a given coordinate in the same map. This information can be used by the app to draw the shortest route a user can take to a destination.


## System requirements  

1. Hardware Requirements:
    <ol type="a">
    <li> <a href=https://www.juniper.net/us/en/products/access-points.html?filters=ble-antenna:vble-array>Mist Access Point with vBLE support (AP)</a> - very important</li>
    - Mist uses an AP with 16 vBLE Antennas to get the position of device in the floor.
    <li><b>iOS Mobile Device</b>: Since the iOS Simulator doesn’t have Bluetooth support, it will not work properly. We need a physical device with BLE support for application testing and development with the SDK.</li>
    </ol>
 
2. Software Requirements:
    <ol type="a">
    <li> Xcode: 12 or later. </li>
    <li> iOS deployment Target: 14.0 or later. </li>
    <li> Access to <a href="https://manage.mist.com/signin.html#!signIn">Mist Account </a>
    <li> Mobile SDK secret</li>
    </ol>


# Installation 
## Installation using Cocoa-pods         
Follow the steps to integrate Cocoa-Pod in the Xcode project or [[Refer CocoaPods Getting Started guide]](https://cocoapods.org/):         
1. Open the terminal and change directory to your project folder, and create and initialize Podfile using the commands below.  

    ```bash
    $ cd ./project_folder_path
    ```
    - If pod not installed, run the below command
        ```bash
        $ sudo gem install cocoapods
        ```
2. Initilize project 
    ```bash
    $pod init
    ```
    - this will create a folder and required files in the project directory

2. Open the Podfile created and add the package to the target section in the pod file.

    ```pod
    source 'https://github.com/CocoaPods/Specs.git'
    source 'https://github.com/mistsys/mist-vble-ios-sdk.git'

    platform :ios, '14.0'

    target 'MyApp' do
    #Pods for MyApp
        pod 'MistSDK', '4.0.0'
    end
    ```

3. Go back to the terminal and Run the command in your project directory to complete the SDK installation with Cocoapods.
    ```bash
    $pod install
    ```
4. Open <<<em><b>projectname</b></em>>>.___xcworkspace___ and build. This way, you can get the benefit of the pod and its installed packages.        

5. Add __import MistSDK__ in swift OR __#import <MistSDK/MistSDK.h>__ in Objective c to get started.


> Note: Incase Mist SDK DR version is not compliant with bitcode. You need to set BitCode -> Enable = No in the build setting of your XCode Project.  

##  Installation using Swift Package Manager

Once you have your Swift package set up, adding MistSDK as a dependency is as easy as adding it to the dependencies value of your Package.swift.

dependencies: [ .package(url: "https://github.com/mistsys/mist-vble-ios-sdk.git", from: "4.0.0") ]

##  Installation - Manually using the framework

* For the latest SDK version, download the [MistSDK.framework](https://github.com/mistsys/mist-vble-ios-sdk/releases)           
* Drag and drop the MistSDK.framework in the project file. 
* In your Xcode project file add MistSDK.framework to Targets > General > Framework, Libraries and Embedded contents > select Embed and Sign.          
* Add `__import MistSDK__ in swift OR __#import <MistSDK/MistSDK.h>__ in Objective c . 


# Concepts 
#### Things needed to make SDK ready to work.
There are some of the important steps to be configured initially to get started with an SDK
1. App Permissions.    
2. Mobile SDK token.
3. Floor Plan - (MistMap)
4. Position Access Points (APs) in the floor plan

And the following are necessary on the need basis,
1. Way-finding Paths
2. Virtual Beacons
3. Zones
4. App Wakeup

## App Permissions
To proceed, our SDK gathers certain sensitive information, which is deemed necessary. For instance, the SDK leverages Bluetooth to scan for BLE devices and use motion sensor data. Therefore, it is crucial to provide sufficient permissions to begin. These permissions include:

1. Bluetooth Permission:
    1. Privacy - Bluetooth Always Usage Description.
        - Bluetooth access required to scan Mist AP Beacon.
2. Motion Sensor Permission:
    1. Privacy - Motion Usage Description
        - Motion sensor data is used to provide a more accurate indoor location estimate.

To provide those permissions open ___info.plist___ in a source code mode and add the following snippet.
```
<key>NSBluetoothAlwaysUsageDescription</key>
<string> Bluetooth access required to scan Mist AP Beacon. </string>

<key>NSMotionUsageDescription</key>
<string> Motion sensor data is used to provide a more accurate indoor location estimate. </string>
```


### For older versions

1. Location Permission: 
    1. Privacy - Location When in Use Usage Authorization.
        - To listen for iBeacon and other location services in foreground.
    2. Privacy - Location Always Usage Authorization.
        - To listen for iBeacon and other location services even in background.
2. Bluetooth Permission:
    1. Privacy - Bluetooth Peripheral Usage Description.
        - Bluetooth access required to scan Mist AP Beacon.
3. Motion Sensor Permission: 
   1. Privacy - Motion Usage Description.
        - Motion sensor data is used to provide a more accurate indoor location estimate.
    
To provide those permissions open ___info.plist___ in a source code mode and add the following snippet.
```
<key>NSLocationWhenInUseUsageDescription</key>
<string> Mist wants to access the Location services </string> 
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string> Mist wants to access the Location services in background </string> 
<key>NSBluetoothAlwaysUsageDescription</key>
<string> Bluetooth access required to scan Mist AP Beacon. </string>
<key> NSMotionUsageDescription </key>
<string> Motion sensor data is used to provide a more accurate indoor location estimate. </string> 
```
Now we are done with adding permissions. The next step is to create a Mobile SDK token to enroll the device in the Mist Cloud.


## How to run 'MistSDK' in Background

In-order to run the MistSDK in background, you have to enable below capabilities in the project under 'Signing & Capabilities'

1. Background Modes

   1. Uses Bluetooth LE accessory
   2. Background processing

<img width="1140" alt="Screenshot 2024-06-04 at 5 24 30 PM" src="https://github.com/mistsys/mist-vble-ios-sdk/assets/117802355/9db025a9-0273-42ee-a985-4e6832394540">



## Mobile SDK Token

Mobile SDK token is the secret key which can be created from the [Mist portal](https://manage.mist.com/signin.html#!signIn). This key authenticates an SDK instance and identifies that it belongs to a specific organization in the Mist cloud.

<u>Why is this Mobile SDK token for?</u>: <br>
    Mist provides the solution for indoor location services. With the Mobile SDK token we ensure that SDK instances are only used for specific organizations in the Mist cloud.
    <br>
    <u> Token Creation Steps:</u>
- To create a Mobile SDK token, you should have registered with the [Mist portal](https://manage.mist.com/signin.html#!signIn) 
- Go to Organization --> Mobile SDK as,        

<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232499-aaa34657-c2e0-4a86-ba3c-75faa2b15c40.png">

- Create a new invitation. It will ask for the organization name and once you give the name and hit save, you will get your token, Refer the image for better understanding.
        
<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232538-4dcb2445-b54c-47ec-b8b1-8f2bbaddf16a.png">



## Floor plan - (MistMap)

- Our goal is to provide indoor location services. This requires a map, specifically a floor plan.
- In the Mist portal, we can upload the floor plans. We call these the MistMaps.

<u>Maps Supported</u>
- Mist Map: Map Type (jpeg, png, gif)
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
    
## Positioning Access Points

Positioning the AP in the Mist Portal exactly as it is in the real world is crucial. Failing to do so will result in an inaccurate Mist Point.

<u>How to position APs in the floor plan in the <b>Mist Portal</b></u>

Go to __Location -> Live View -> Setup Floorplan__, from here you can see the list of APs that are claimed to that site and move them around to whereever you want. 

This is one of the examples of floor plan with AP installed.

<img width="601" alt="Screenshot 2023-04-15 at 8 26 46 PM" src="https://user-images.githubusercontent.com/122332297/232232592-96ab55a3-d677-4585-8a27-bdc85eb06344.png">


## Wayfinding Paths

Wayfinding paths can be created to help the location estimate gravitate towards the paths drawn out. The wayfinding paths can also be used by your app to draw the shortest route for wayfinding. To generate the path, we can use the Mist portal and define the route directly on the map. For that

- Go to Location -> Live View -> Choose the floor plan
- Click the __Wayfinding paths__ button
<img width="477" alt="Screenshot 2023-04-15 at 8 26 50 PM" src="https://user-images.githubusercontent.com/122332297/232232602-4307212f-6ede-48dc-b529-7e3fddd932db.png">

- You will see the Following options
<img width="265" alt="Screenshot 2023-04-15 at 8 26 54 PM" src="https://user-images.githubusercontent.com/122332297/232232612-16ebbbc8-3fb5-49ee-9fa3-e43119b56c0c.png">

- Draw paths in areas where there will be people walking and moving through; be sure to draw paths in every area where you intend to utilize the SDK clients. Make sure that all path segments are connected to each other.
<img width="310" alt="Screenshot 2023-04-15 at 8 26 59 PM" src="https://user-images.githubusercontent.com/122332297/232232619-f0b3a1b5-9b9a-45bd-8b50-2547c6395116.png">

for more [https://www.mist.com/documentation/adding-wayfinding-paths/]

## Virtual Beacons

vBeacons are a Mist-patented technology that enables the provision of proximity-related information. The advantage of vBeacons is that they can be placed anywhere on the floor plan without concerns about battery life or relocation issues. Similar to real beacons, ranging APIs can be used for vBeacons. It’s important to note that these do not act as stand-ins for real beacons and are only for proximity-related notification information. Meaning that placing these vBeacons on your floorplan will not help increase accuracy.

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

App wakeup refers to the act of bringing the app back to an active state when it enters the range of a registered beacon. This feature is primarily related to the app itself and not the Mist SDK. However, you can initiate the SDK in the background when you receive the callback in the killed state and utilize it for analytics purposes instead of navigation or location.

For wakeup we are using the [Apple CLBeaconRegion API using iBeacon](https://developer.apple.com/documentation/corelocation/determining_the_proximity_to_an_ibeacon) in iOS.
Apple had a method didEnterRegion and didExitRegion delegate methods in Core Location
package to handle such a scenario better.
For Android we are using ALTBeacon to achieve AppWakeup.


<br> 

# Integration Steps:       

1. Import MistSDK

    _Swift_:
    ```swift 
    import MistSDK
    ```

2. Create and initialize the SDK with the Mobile SDK token that you get through the token creation process.

    _Swift_:
    ```swift 
    let sdkConfig = Mist.Configuration(orgId: orgId ,sdkToken: <Mobile SDK Token>, logLevel: .verbose, enableLog: true)
    let mistManager = IndoorLocationManager.shared
    ```
    To disable debug log:
    ```swift
    let sdkConfig = Mist.Configuration.default((orgId: orgId, sdkToken: <Mobile SDK Token>)
    ```
    Why is orgId necessary?  
    
    We are offering a precheck for the SDK, where the device will not be enrolled until it is within a specific proximity level. Since enrollment is unnecessary if the device is not connected or near a particular BLE region, this feature has been included in version 4.0.0. For older versions, the orgId is not required.

3. Start the location SDK.

4. Assign an IndoorLocationDelegate.
    
    _Swift_:
    ```swift 
    mistManager.start(with: sdkConfig, delegate: self)
    ```

5. Once we have done all the steps, we will be able to get all the required parameters in the respective delegate methods.

    <br>

    ### MistIndoorLocationDelegate
    <u> ```didReceive()``` method needs to be overridden to handle all MistSDK callbacks using events with ```case``` </u>



    ```swift
    func didReceive(event: Mist.Event) {
            switch event {
                case .callbackName():
                    // handle callbacks here
    ```

    The following are the callbacks in detail:

    1.  To get client information when enrolment sucessfull or  client name has been updated.
        ```swift
        case onReceivedClientInfo(MistSDK.Mist.Client)
        ```

        ><center> Mist.Client </center>
        | Property | Datatype | Description |
        |----------|----------|-------------|
        | name     | String?  | The name of the client. |
        | orgId    | String?  | The organization ID associated with the client. |
        | orgName  | String?  | The organization name associated with the client. |
        | deviceId | String?  | The device ID of the client. |

    2.  To receive all sites maps
        ```swift
        case onReceivedAllMaps([MistSDK.Mist.Map])
        ```
        ><center> Mist.Map </center>
        | Property             | Datatype               | Description                                                                 |
        |----------------------|------------------------|-----------------------------------------------------------------------------|
        | id                   | String?                | The ID of the map.                                                          |
        | name                 | String?                | The name of the map.                                                        |
        | siteId               | String?                | The site ID associated with the map.                                        |
        | orgId                | String?                | The organization ID associated with the map.                                 |
        | type                 | String?                | The type of the map.                                                        |
        | locked               | Bool?                  | Indicates whether the map is locked.                                        |
        | originX              | Double?                | The x-coordinate origin of the map.                                          |
        | originY              | Double?                | The y-coordinate origin of the map.                                          |
        | width                | Double?                | The width of the map.                                                       |
        | height               | Double?                | The height of the map.                                                      |
        | ppm                  | Double?                | The pixels per meter ratio of the map.                                      |
        | widthM               | Double?                | The width of the map in meters.                                             |
        | heightM              | Double?                | The height of the map in meters.                                            |
        | createdTime          | Int64?                 | The timestamp of when the map was created.                                  |
        | modifiedTime         | Int64?                 | The timestamp of when the map was last modified.                            |
        | url                  | String?                | The URL of the map.                                                         |
        | thumbnailUrl         | String?                | The URL of the map thumbnail.                                               |
        | wayFindingPath       | MistSDK.Mist.Path?     | The path data for wayfinding on the map.                                    |
        | wallPath             | MistSDK.Mist.Path?     | The path data for walls on the map.                                         |
        | siteSurveyPath       | [MistSDK.Mist.Path]?  | The path data for site survey on the map.                                   |
        | wayfinding           | MistSDK.Mist.Wayfinding? | Information about wayfinding on the map.                                   |
        | latlngBr             | MistSDK.Mist.LatlngBr? | The bottom-right latitude and longitude coordinates of the map.           |
        | latlngTl             | MistSDK.Mist.LatlngTl? | The top-left latitude and longitude coordinates of the map.               |
        | drInternal           | MistSDK.Mist.DRInternal? | Internal data related to DR                      |
        | geoRefParamsv2       | MistSDK.Mist.GeoRefParamsV2? | Georeferencing parameters for the map.                                 |
        | orientation          | Int?                   | The orientation of the map.                                                 |
        | occupancyLimit       | Int64?                 | The occupancy limit of the map.                                             |
        | intendedCoverageAreas| [[String : String]]?   | The intended coverage areas of the map.                                     |

    
    3.  To get current map data
        ```swift
        case onMapUpdate(MistSDK.Mist.Map)
        ```  

    4.  To get all  Virtual Beacons for the current map
        ```swift
        case onUpdateVirtualBeaconList([MistSDK.Mist.VirtualBeacon])
        ```

        ><center> Mist.VirtualBeacon </center>
        | Property        | Datatype                    | Description                                                                  |
        |-----------------|-----------------------------|------------------------------------------------------------------------------|
        | orgId           | String?                     | The organization ID associated with the virtual beacon.                      |
        | siteId          | String?                     | The site ID associated with the virtual beacon.                              |
        | mapId           | String?                     | The map ID associated with the virtual beacon.                               |
        | vbId            | String?                     | The ID of the virtual beacon.                                               |
        | vbUUID          | String?                     | The UUID of the virtual beacon.                                             |
        | vbMajor         | Int?                        | The major value of the virtual beacon.                                      |
        | vbMinor         | Int?                        | The minor value of the virtual beacon.                                      |
        | power           | Int?                        | The power of the virtual beacon.                                            |
        | powerMode       | String?                     | The power mode of the virtual beacon.                                       |
        | message         | String?                     | A message associated with the virtual beacon.                               |
        | createdTime     | Int64?                      | The timestamp of when the virtual beacon was created.                       |
        | modifiedTime    | Int64?                      | The timestamp of when the virtual beacon was last modified.                  |
        | tagId           | String?                     | The tag ID associated with the virtual beacon.                              |
        | name            | String?                     | The name of the virtual beacon.                                             |
        | url             | String?                     | The URL associated with the virtual beacon.                                 |
        | position        | MistSDK.VBeaconPosition?    | The position information of the virtual beacon.                             |
        | additionalInfo  | MistSDK.Mist.AdditionalInfo?| Additional information about the virtual beacon.                            |

    
    5.  To get current mist point
        ```swift
        case onRelativeLocationUpdate(MistSDK.Mist.Point)
        ```

        ><center> Mist.Point </center>
        | Property   | Datatype  | Description                                       |
        |------------|-----------|---------------------------------------------------|
        | map        | MistSDK.Mist.Map | The map associated with the point.     |
        | x          | Double    | The x-coordinate of the point.                   |
        | y          | Double    | The y-coordinate of the point.                   |
        | lat        | Double    | The latitude of the point.                       |
        | lon        | Double    | The longitude of the point.                      |
        | latency    | Int64     | The latency associated with the point.           |
        | heading    | Double    | The heading (direction) of the point.            |
        | speed      | Double    | The speed associated with the point.             |
        | hasMotion  | Bool      | Indicates whether the point has motion.          |

    
    6.  To receive zone notification onEnter
        ```swift
        case onEnterZone(MistSDK.Mist.Zone)
        ```

    7. To receive zone notification onExit
        ```swift
        case onExitZone(MistSDK.Mist.Zone)
        ```
        ><center> Mist.Zone </center>
        | Property       | Datatype              | Description                                                   |
        |----------------|-----------------------|---------------------------------------------------------------|
        | name           | String?               | The name of the zone.                                         |
        | timestamp      | String?               | The timestamp associated with the zone.                       |
        | origin         | String?               | The origin of the zone.                                       |
        | level          | Int?                  | The level of the zone.                                        |
        | recipient      | String?               | The recipient of the zone.                                    |
        | recipientId    | String?               | The ID of the recipient of the zone.                           |
        | userId         | String?               | The ID of the user associated with the zone.                  |
        | zoneId         | String?               | The ID of the zone.                                           |
        | mapId          | String?               | The ID of the map associated with the zone.                   |
        | siteId         | String?               | The site ID associated with the zone.                         |
        | orgId          | String?               | The organization ID associated with the zone.                 |
        | clientType     | String?               | The type of client associated with the zone.                  |
        | isRandom       | Bool?                 | Indicates if the zone is random.                              |
        | zonePosition   | MistSDK.ZonePosition? | The position information of the zone.                         |
        | trigger        | MistSDK.Mist.ZoneTrigger? | The trigger associated with the zone.                      |
        | time           | String?               | The time associated with the zone.                             |
        | sinceTime      | String?               | The since time associated with the zone.                      |
        | timeEpoch      | Int64?                | The epoch time associated with the zone.                      |
        | sinceTimeEpoch | Int64?                | The epoch time since associated with the zone.                |
        | sessionId      | String?               | The session ID associated with the zone.                      |
        | duration       | Int64?                | The duration associated with the zone.                        |

    8.  To know when the client  is in the range of  a VirtualBeacon
        ```swift
        case onRangeVirtualBeacon(MistSDK.Mist.VirtualBeacon)
        ```

7. And finally we call the stop method to stop the sdk:

    _Swift_:
    ```swift 
    mistManager.stop()
    ```

## Methods Available in IndoorLocationManager


1. start(with:delegate:)
2. stop()
3. getWayfindingPath(to:)
4. saveClient(name:)
5. getClientInformation()
6. clientUUID

## 1 - start

<ol type="a">
    <li> This method will start the MistSDK.</li>
    <li>Usage:</li>
</ol>

- Swift:
    ```swift
    mistManager.start(with: sdkConfig, delegate: self)
    ```
## 2 - stop

<ol type="a">
    <li>This method will stop MistSDK.</li>
    <li> It doesn’t take any arguments and won’t return anything. </li> 
    <li>Usage:</li>
</ol>
<br> 


- Swift:
    ```swift
    mistManager.stop()
    ```    
-----
## 3 - getWayfindingPath

<ol type="a">
    <li>This method will return a list of nodes to be traversed when we want to draw the path towards the destination.</li>
    <li>This is also the instance method, so invocation should be via instance of class only.</li> 
    <li>We should pass the destination - (an object of type MistSDK.MistPosition) as an argument.</li> 
    <li>It will return a sequence of nodes to be traversed in an array format of type <b>[MistSDK.Mist.Node]</b>.</li>
    <li>Usage:</li>
</ol>

- Swift:
    ```swift
    let nodes = mistManager.getWayfindingPath(to: MistPosition.init(x: 10, y: 10))
    ```

## 4 - saveClient

<ol type="a">
    <li>This method saves the client information to the mist server - (client is the current user in the session).</li>
    <li>The user can send his name to server via this method, SDK will invoke the API update the username to server. After this process we can easily find the user in the map via this name.</li> 
    <li>It takes the username as a parameter</li> 
    <li>Usage:</li>
</ol>
<br> 


- Swift:
    ```swift
    mistManager.saveClient(name: "<username>")
    ```
## 5 - getClientInformation
<ol type="a">
    <li>It fetches the client information from the server.
    <li> To Get the Client Information subscribe to  didReceive(event: Mist.event) callback and use - case onReceivedClientInfo(let client) </li>
    <li>Usage:</li>
</ol> 

- Swift:
    ```swift
    mistManager.getClientInformation()
    ```

## 6 - clientUUID
<ol type="a">
    <li>This variable will give us the current Mist User UUID from the server.</li>
</ol> 

- Swift:
    ```swift
    let mistUUID = mistManager.clientUUID
    ```
<br>
<br>
----
