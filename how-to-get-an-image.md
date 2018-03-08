 DispatchQueue.main.async {
            
            do {
                let data = try Data.init(contentsOf: imageURL)
                self.ivAsset.image = UIImage(data: data)
            }
            catch {
                // log error
            }
        }
