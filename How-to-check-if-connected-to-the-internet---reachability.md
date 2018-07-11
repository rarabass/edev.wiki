`import Foundation`
`import SystemConfiguration`

`public class Reachability {`
    
    `class func isConnectedToNetwork() -> Bool {`
        
        `var zeroAddress = sockaddr_in()`
        `zeroAddress.sin_len = UInt8(MemoryLayout.size(ofValue: zeroAddress))`
        `zeroAddress.sin_family = sa_family_t(AF_INET)`
        
        `let defaultRouteReachability = withUnsafePointer(to: &zeroAddress) {`
            `.withMemoryRebound(to: sockaddr.self, capacity: 1) {zeroSockAddress in`
                `SCNetworkReachabilityCreateWithAddress(nil, zeroSockAddress)`
            `}`
        `}`
        
        `var flags = SCNetworkReachabilityFlags()`
        `if !SCNetworkReachabilityGetFlags(defaultRouteReachability!, &flags) {`
            `return false`
        `}`
        `let isReachable = (flags.rawValue & UInt32(kSCNetworkFlagsReachable)) != 0`
        `let needsConnection = (flags.rawValue & UInt32(kSCNetworkFlagsConnectionRequired)) != 0`
        `return (isReachable && !needsConnection)`
        
    `}`
`}`

`//call`
`if Reachability.isConnectedToNetwork() == true {`
            `debugPrint("Internet connection OK")`
        `} else {`
            `debugPrint("Internet connection FAILED")`
            `NotificationUtils.generateCriticalErrorNotification(title: "No Internet Acceess", message: "Please connect your device to the internet.")`
        `}`