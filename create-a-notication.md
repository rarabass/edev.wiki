
//creator
let userTagInfo : [String: Any] = ["tag":tag]
NotificationCenter.default.post(name: NSNotification.Name(rawValue: "remove_chip"), object: nil, userInfo: userTagInfo)


//receiver

NotificationCenter.default.addObserver(self, selector: #selector(FindAssetViewController.handleChipRemoved), name: NSNotification.Name(rawValue: "remove_chip"), object: nil)


func handleChipRemoved(_ notification: NSNotification){
    print("NOTIFICATION: CHIP REMOVED")

    if let searchKey = notification.userInfo?["searchkey"] as? String {
        if let index = array.index(of: searchKey) {
            array.remove(at: index)
        }
    }
}
