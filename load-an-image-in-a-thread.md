func loadPhoto() {
    currentUser()?.getPhoto({
        image in
            dispatch_async(dispatch_get_main_queue(), {
               self.imageView.layer.masksToBounds = true
               self.imageView.contentMode = .Center
               self.imageView.image = image
            })

    })
}
