func mapView(_ mapView: MKMapView, regionDidChangeAnimated animated: Bool) {

    
let zoomWidth = mapView.visibleMapRect.size.
width
    
let zoomFactor = Int(log2(zoomWidth)) - 9

    
print("...REGION DID CHANGE: ZOOM FACTOR \(zoomFactor)")
}

