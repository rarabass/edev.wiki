http://stackoverflow.com/questions/24164523/can-we-start-ibeacon-transmitter-in-background


Core ble data structure
https://developer.apple.com/library/content/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothOverview/CoreBluetoothOverview.html

Map tile example:
https://github.com/riklowe/MKTileOverlay-Test/tree/master/OpenStreetMap

RTLS ideas

- Marco Polo where it shows hot/cold
- Treasure hunt - show everything once and then hide them
- Set attributes whence tag meats another tag - event
- Associate tag with phone assuming people carry their tag and the phone (my tag)
    - Scan the tag QR
Unit testing

https://stackoverflow.com/questions/42998977/how-to-unit-test-uitableview
https://www.natashatherobot.com/unit-testing-swift-dependency-injection/
https://www.youtube.com/watch?v=rqh6MLzKonY
https://www.youtube.com/watch?v=NrHSZgbQ7_k

Tags
https://dev2-api.enlightedinc.co/where/organization/AAxvcmdhbml6YXRpb24ABmdsb2JhbLaImADYPBHkgICAgICAgIA/tags?filter=tag/floor/gid%20eq%20AAVmbG9vcgACdXO2iJgA2DwR5ICAgICAgICALipYAPIrEeSAgICAgICAgA&preload=categories,tagpositions,tagstatus,floors

Categories
https://dev2-api.enlightedinc.co/where/organization/AAxvcmdhbml6YXRpb24ABmdsb2JhbLaImADYPBHkgICAgICAgIA/categories

Bookmark
https://dev2-api.enlightedinc.co/where/organization/AAxvcmdhbml6YXRpb24ABmdsb2JhbLaImADYPBHkgICAgICAgIA/userpreference?preload=bookmarks,categories,tags,floors,facilities

Tiles not loading
https://stackoverflow.com/questions/46332856/apple-maps-raster-overlays-above-labels-failed-to-decode

How to count people in a room
https://www.researchgate.net/publication/308007740_Predicting_room_occupancy_with_a_single_passive_infrared_PIR_sensor_through_behavior_extraction

Motion:

In order to let your app run in the background, you have to declare it as a background task. The problem is that there are only a few UIBackgroundModes ... and motion isn't one of it.


You can not only use accelerometer for fatching data from background,
And as you say your App registers for location updates , start location manager in forground.
Implementing Long-Running Background Tasks For tasks that require more execution time to implement, you must request specific permissions to run them in the background without their being suspended. In iOS, only specific app types are allowed to run in the background:
* Apps that play audible content to the user while in the background, such as a music player app
* Apps that record audio content while in the background.
* Apps that keep users informed of their location at all times, such as a navigation app
* Apps that support Voice over Internet Protocol (VoIP)
* Apps that need to download and process new content regularly
* Apps that receive regular updates from external accessories


<startDate,2017-08-17 01:23:24 +0000,confidence,0,unknown,0,stationary,1,walking,0,running,0,automotive,0,cycling,0>

Apps that implement these services must declare the services they support and use system frameworks to implement the relevant aspects of those services. Declaring the services lets the system know which services you use, but in some cases it is the system frameworks that actually prevent your application from being suspended.


Fetching Small Amounts of Content Opportunistically
Apps that need to check for new content periodically can ask the system to wake them up so that they can initiate a fetch operation for that content. To support this mode, enable the Background fetch option from the Background modes section of the Capabilities tab in your Xcode project. (You can also enable this support by including the UIBackgroundModes key with the fetch value in your app’s Info.plist file.) Enabling this mode is not a guarantee that the system will give your app any time to perform background fetches. The system must balance your app’s need to fetch content with the needs of other apps and the system itself. After assessing that information, the system gives time to apps when there are good opportunities to do so.
When a good opportunity arises, the system wakes or launches your app into the background and calls the app delegate’s application:performFetchWithCompletionHandler: method. Use that method to check for new content and initiate a download operation if content is available. As soon as you finish downloading the new content, you must execute the provided completion handler block, passing a result that indicates whether content was available. Executing this block tells the system that it can move your app back to the suspended state and evaluate its power usage. Apps that download small amounts of content quickly, and accurately reflect when they had content available to download, are more likely to receive execution time in the future than apps that take a long time to download their content or that claim content was available but then do not download anything.
When downloading any content, it is recommended that you use the NSURLSession class to initiate and manage your downloads. For information about how to use this class to manage upload and download tasks, see URL Session Programming Guide.


https://medium.com/@piyush.dez/downloading-in-background-using-swift-3-0-f770531db619

PRIVATE APIS
https://developer.zendesk.com/blog/accessing-project-and-private-headers-in-a-swift-and-objective-c-framework

UIApplication.sharedApplication().setMinimumBackgroundFetchInterval(UIApplicationBackgroundFetchIntervalMinimum)
Sprit kit

http://www.sprite-kit.com/tutorials/
Tiles: https://www.raywenderlich.com/137216/whats-new-spritekit-ios-10-look-tile-maps

https://www.raywenderlich.com/145318/spritekit-swift-3-tutorial-beginners

Vector physics:
http://www.mathsisfun.com/algebra/vectors.html

Some tile sdk
http://tilemapkit.com/class-reference/html/docs/include/2.5.%20Working%20with%20Tile%20Animations.html

NEXT:
https://www.raywenderlich.com/137216/whats-new-spritekit-ios-10-look-tile-maps



swift Doc:
https://developer.apple.com/reference/spritekit

* Untextured or textured rectangles (sprites)
* Text
* Arbitrary CGPath-based shapes
* Video


A Node Tree Defines What Appears in a Scene

scene object acting as the root node for a tree of node objects

The SKNode class does not draw anything, but it applies its properties to its descendants.


Each kind of drawable content is represented by a distinct subclass in SpriteKit

you can use an SKEffectNode object to apply a Core Image filter to an entire subtree in the scene.

Textures are shared images used to render sprites. Always use textures whenever you need to apply the same image to multiple sprite. 

Usually you create textures by loading image files stored in your app bundle

A texture atlas is a group of related textures that are used together in your game. For example, you might use a texture atlas to store all of the textures needed to animate a character or all of the tiles needed to render the background of a gameplay level. SpriteKit uses texture atlases to improve rendering performance.


simulating gravity and other forces. To do this, you create physics bodies (SKPhysicsBody) and attach them to nodes in your scene.

Each physics body is defined by shape, size, mass, and other physical characteristics

SpriteKit content is rendered by the SKView class. The content that an SKView object renders is called a scene, which is an SKScene object.

READ:
Time of flight camera:
http://www.baslerweb.com/en/products/cameras/3d-cameras/time-of-flight-camera?gclid=CKuK56qUwNECFYGHfgodJdcFtg

Network connection: http://stackoverflow.com/questions/24176362/nsurlconnection-using-ios-swift

Jibe stream
Destination area has room type and keywords to find it

Web macater
mbGLdraw - sdk to edit stuff on the Mac and save to geojson
Geojson has to have lat/long coord
geojson-vt - cport native

Style editor creates a json, and can use it to draw

BLE
821	0x0335	Enlighted Inc
https://www.bluetooth.org/en-us/specification/assigned-numbers/company-identifiers

GENERATE ICONS AND LAUNCH IMAGES
http://apetools.webprofusion.com/tools/imagegorilla


 let anchor1 = GeoAnchor(latitudeLongitudeCoordinate: CLLocationCoordinate2DMake(37.394410,-122.037849), pdfPoint: CGPoint(x: 0, y: 0))
        
        let anchor2 = GeoAnchor(latitudeLongitudeCoordinate: CLLocationCoordinate2DMake(37.394204,-122.038484), pdfPoint: CGPoint(x: 4799, y:3600 ))

mapbox://styles/ravijayasinghe/ciynq8j1z004q2rphmvn7bltx


Pinhole
Earth-is-flat

125 sensors/gw


    //    private let url = URL(string: "ws://10.8.1.46/ws") //hallway
//    private let url = URL(string: "ws://10.8.1.46/events") //visal
    //    let url = URL(string: "http://10.8.1.65/events/519/3dbothgg/websocket") //qa
    //    let url = URL(string: "http://where.hospital.enlightedinc.com/events/707/2cltrrts/websocket")
    

messeging:
https://www.ejabberd.im

beaconing:

- When CMMotionActivity
- Need consistent states
significant motion 
Shut ap down don’t 


todo. List out low powered sensors
SMD - significant motion  detection

Read: https://developer.apple.com/library/content/documentation/Performance/Conceptual/EnergyGuide-iOS/MotionBestPractices.html#//apple_ref/doc/uid/TP40015243-CH38-SW1

https://www.punchkick.com/blog/2014/11/17/using-healthkit-core-motion-optimize-ios-step-counters

Silent push
http://stackoverflow.com/questions/26959472/silent-push-notifications-only-delivered-if-device-is-charging-and-or-app-is-for

https://stackoverflow.com/questions/24001702/ibeacons-how-to-get-broadcasted-beacon-power-txpower


LOOK AT FIFO queue where sensors can write data to and processor only wake up every 3 secs to update
In core motion - what is it called in android

To preserve battery life, do not range for beacons all the time. The recommended practice is to use the region monitoring service to detect the presence of beacons first and to start ranging only after you detect one or more beacons. And, of course, you should stop ranging as soon as you have the information you need or when you move out of range of your beacons.

If my app starts monitoring beacon regions, how will that affect battery performance? A: iOS devices that support iBeacon can efficiently monitor iBeacon regions in the background 
with marginal power drain. Monitoring iBeacon regions is significantly less power demanding than running normal location updates constantly in the background. 


SAYS CB scanforperipharalwithservice might take longer that iBeacon to detect
https://stackoverflow.com/questions/28255475/detecting-beacons-via-ibeacon-monitoring-ranging-vs-corebluetooth-scanforperip

DEVICE COMPATIBILITY
http://blog.manbolo.com/2012/10/30/uirequireddevicecapabilities-and-device-compatibility-matrix

￼

Estimate guys speach
https://www.youtube.com/watch?v=-fb4bIkniq8&feature=youtu.be&t=10m23s

Can you use corebluetooth to get beacon info (NOPE):
https://stackoverflow.com/questions/20387327/using-corebluetooth-with-ibeacons
http://developer.radiusnetworks.com/2013/10/21/corebluetooth-doesnt-let-you-see-ibeacons.html

https://stackoverflow.com/questions/26956957/accessing-raw-advertisement-data-for-custom-ble-device-on-ios-8-using-core-bluet

Clvisit not accurate
Core Location in iOS 8 - NSHipster


Apple energy guide
https://developer.apple.com/library/content/documentation/Performance/Conceptual/EnergyGuide-iOS/LocationBestPractices.html

1. Cellular
2. Wifi
3. BT
4. GPS - most accurate most cost
5. Motion 
every 10 mins get a location based on gps,
Then use motion to track rest


IDEAS

- Pin a note at a location - FB AR
- Under the bed sensor PIR
- What is the barcode scanning use case?
Mapbox supports the popular Web Mercator projection, and currently does not support any other projections as output. Web Mercator is a nearly conformal projection that is adopted by the vast majority of web maps and its use allows you to combine Mapbox’s maps with other layers in the same projection.


https://www.facebook.com/sanjaya.lasz.1?ref=br_rs
https://www.facebook.com/sanjayalasz.lasz?ref=br_rs
https://www.facebook.com/profile.php?id=100008906503925

Google map tile 0-0-0
http://mt0.google.com/vt/x=0&y=0&z=0

Time to first fix

Video explaining indoor navigation and beacon positioning 
https://developer.apple.com/videos/play/enterprise/708/

Image tiles
https://www.raywenderlich.com/90488/calayer-in-ios-with-swift-10-examples

Apple objc example
https://developer.apple.com/library/content/samplecode/PhotoScroller/Introduction/Intro.html#//apple_ref/doc/uid/DTS40010080-Intro-DontLinkElementID_2

Competitors:
acuity nlight: https://www.youtube.com/watch?v=BzcVuh1vW2U
vive : https://www.youtube.com/watch?v=NhGQ3ZvU8c4

https://github.com/sockjs
https://stomp.github.io
http://docs.ansible.com/ansible/shell_module.html

USING BEACON REGIONS

1. Use:
    1. Open app, put it in bg
    2. If there is only ONE region:
        1. Max 3 mins of region
        2. Use has to go out of the region to start recording
    3. If there is only MANY regions:
        1. Max 3 mins of region
        2. Restart when cross a region boundary 
2. Beacons broadcasting (uuid, major, rssi)
3. Receiving app
    1. when in background mode
        1. Detect if moving
        2. Detect entering beacon region
        3. Write to service (what to write?)
    2. When in foreground:
        1. show moving
        2. Entering beacon region
        3. Show all the beacons and rssi
        4. 
    3. Measure:
        1. Battery usage
