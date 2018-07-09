init() {
let center = UNUserNotificationCenter.current()
        center.requestAuthorization(options:[.alert, .sound]) { (granted, error) in }
}

func generateLocalNotification(min: NSNumber) {
        debugPrint("\(#function)")
        let content = UNMutableNotificationContent()
        content.title = "enter \(min)"
        content.body = "entering you?"
        content.sound = UNNotificationSound(named: "menu_bottom_script.mp3")
        content.setValue(true, forKey: "shouldAlwaysAlertWhileAppIsForeground")

        
        let request = UNNotificationRequest(identifier: "E280/BYOD", content: content, trigger: nil)
        UNUserNotificationCenter.current().add(request, withCompletionHandler: nil)

//        self.ap.playNow(name: "menu_bottom_script")
    }