//convert assigned id string to a bite array
//        let assignedIdHexArray = assignedIdHexStr.hexa2Bytes
//        print("Bluedot: \(String(describing: assignedIdHexArray))")

//         let maj_bytes: [UInt8] = [0x00, 0x02]
//         let min_bytes: [UInt8] = [0x02, 0x41]

//        let maj_bytes: [UInt8] = [UInt8(Constants.ENL_IBEACON_MAJOR_UPPER_BITE_HEX)!, assignedIdHexArray![0]]
//        let min_bytes: [UInt8] = [assignedIdHexArray![1], assignedIdHexArray![2]]
//
//        let major = UnsafePointer(maj_bytes).withMemoryRebound(to: UInt16.self, capacity: 1) {
//            $0.pointee
//        }
//        let minor = UnsafePointer(min_bytes).withMemoryRebound(to: UInt16.self, capacity: 1) {
//            $0.pointee
//        }
