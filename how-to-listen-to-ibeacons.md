`import UIKit`
`import CoreBluetooth`
`import CoreLocation`
`import UserNotifications`

`@UIApplicationMain`
`class AppDelegate: UIResponder, UIApplicationDelegate {`

    `var window: UIWindow?`
    `var ap : AudioPlayer!`
    `var centralManager: CBCentralManager!`
    `let locationManager = CLLocationManager()`
    `var lastMinValue: NSNumber = 0`

    `func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {`
        `// Override point for customization after application launch.`
        `centralManager = CBCentralManager(delegate: self, queue: nil)`
        `centralManager.delegate = self`
        `locationManager.delegate = self`
        `locationManager.requestAlwaysAuthorization()`
        
        `ap = AudioPlayer()`
        
        `let center = UNUserNotificationCenter.current()`
        `center.requestAuthorization(options:[.alert, .sound]) { (granted, error) in }`

        `return true`
    `}`

    `func applicationWillResignActive(_ application: UIApplication) {`
        `// Sent when the application is about to move from active to inactive state. This can occur for certain types of temporary interruptions (such as an incoming phone call or SMS message) or when the user quits the application and it begins the transition to the background state.`
        `// Use this method to pause ongoing tasks, disable timers, and invalidate graphics rendering callbacks. Games should use this method to pause the game.`
    `}`

    `func applicationDidEnterBackground(_ application: UIApplication) {`
        `// Use this method to release shared resources, save user data, invalidate timers, and store enough application state information to restore your application to its current state in case it is terminated later.`
        `// If your application supports background execution, this method is called instead of applicationWillTerminate: when the user quits.`
        
        `debugPrint("\(#function)")`
        `ap = AudioPlayer()`
        `// Do any additional setup after loading the view, typically from a nib.`
        `DispatchQueue.main.asyncAfter(deadline: .now() + 5) { // change 2 to desired number of seconds`
            `// Your code with delay`
`//            self.ap.playNow(name: "insufficient_number_of_digits")`
        `}`
        
        `Timer.scheduledTimer(withTimeInterval: 4, repeats: true) { (t) in`
            
            `print("time")`
        `}`

    `}`

    `func applicationWillEnterForeground(_ application: UIApplication) {`
        `// Called as part of the transition from the background to the active state; here you can undo many of the changes made on entering the background.`
    `}`

    `func applicationDidBecomeActive(_ application: UIApplication) {`
        `// Restart any tasks that were paused (or not yet started) while the application was inactive. If the application was previously in the background, optionally refresh the user interface.`
    `}`

    `func applicationWillTerminate(_ application: UIApplication) {`
        `// Called when the application is about to terminate. Save data if appropriate. See also applicationDidEnterBackground:.`
    `}`

    `func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {`
        `debugPrint("\(#function)")`
    `}`
`}`
`extension AppDelegate: CBCentralManagerDelegate {`
    `func centralManagerDidUpdateState(_ central: CBCentralManager) {`
        `switch central.state {`
        `case .unknown:`
            `print("central.state is .unknown")`
        `case .resetting:`
            `print("central.state is .resetting")`
        `case .unsupported:`
            `print("central.state is .unsupported")`
        `case .unauthorized:`
            `print("central.state is .unauthorized")`
        `case .poweredOff:`
            `print("central.state is .poweredOff")`
        `case .poweredOn:`
            `print("central.state is .poweredOn")`
`//            let heartRateServiceCBUUID = CBUUID(string: "0x1111D")`
            `let localBeaconUUID = "5A4BCFCE-174E-4BAC-A814-092E77F6B7E5"`
`//            let localBeaconMajor: CLBeaconMajorValue = 123`
`//            let localBeaconMinor: CLBeaconMinorValue = 456`
            
            `let bb = CLBeaconRegion(proximityUUID: UUID(uuidString: localBeaconUUID)!, identifier: "E280")`
`//            let uuuid = UUID(uuidString: localBeaconUUID)`
            `centralManager.scanForPeripherals(withServices: nil, options: [CBCentralManagerScanOptionAllowDuplicatesKey : true])`
`//            let r = CLBeaconRegion(proximityUUID: uuuid!,`
`//                                   major: localBeaconMajor,`
`//                                   minor: localBeaconMinor,`
`//                                   identifier: "E280")`
            `locationManager.startMonitoring(for: bb)`
            `locationManager.startRangingBeacons(in: bb)`


        `}`

    `}`
    `func centralManager(_ central: CBCentralManager, didDiscover peripheral: CBPeripheral, advertisementData: [String : Any], rssi RSSI: NSNumber) {`
        `//debugPrint("\(#function) \(peripheral)")`
    `}`
`}`
`extension AppDelegate: CLLocationManagerDelegate {`
`//    func asBeaconRegion() -> CLBeaconRegion {`
`//        return CLBeaconRegion(proximityUUID: uuid,`
`//                              major: majorValue,`
`//                              minor: minorValue,`
`//                              identifier: name)`
`//    }`
    `func locationManager(_ manager: CLLocationManager, didEnterRegion region: CLRegion) {`
        `debugPrint("\(#function) \(region.identifier)")`
        `guard region is CLBeaconRegion else { return }`
        
        `generateLocalNotification(min: 0)`
    `}`
    `func locationManager(_ manager: CLLocationManager, didExitRegion region: CLRegion) {`
        `debugPrint("\(#function) \(region.identifier)")`
        `guard region is CLBeaconRegion else { return }`

        `generateLocalNotification(min: 0)`

    `}`
    `func locationManager(_ manager: CLLocationManager, didStartMonitoringFor region: CLRegion) {`
        `debugPrint("\(#function) \(region.identifier)")`
    `}`
    
    `func locationManager(_ manager: CLLocationManager, didRangeBeacons beacons: [CLBeacon], in region: CLBeaconRegion) {`
        `for beacon in beacons {`
            `if self.lastMinValue != beacon.minor {`
                `debugPrint("\(#function) \(beacon.proximityUUID) \(beacon.major) \(beacon.minor)")`
                `generateLocalNotification(min: beacon.minor)`
`//                self.ap.playNow(name: "menu_bottom_script")`
                `self.lastMinValue = beacon.minor`
            `}`
        `}`
    `}`
    `func locationManager(_ manager: CLLocationManager, monitoringDidFailFor region: CLRegion?, withError error: Error) {`
        `print("Failed monitoring region: \(error.localizedDescription)")`
    `}`
    
    `func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {`
        `print("Location manager failed: \(error.localizedDescription)")`
    `}`

    `func generateLocalNotification(min: NSNumber) {`
        `debugPrint("\(#function)")`
        `let content = UNMutableNotificationContent()`
        `content.title = "enter \(min)"`
        `content.body = "entering you?"`
        `content.sound = UNNotificationSound(named: "menu_bottom_script.mp3")`
        `content.setValue(true, forKey: "shouldAlwaysAlertWhileAppIsForeground")`

        
        `let request = UNNotificationRequest(identifier: "E280/BYOD", content: content, trigger: nil)`
        `UNUserNotificationCenter.current().add(request, withCompletionHandler: nil)`

`//        self.ap.playNow(name: "menu_bottom_script")`
    `}`
`}`
