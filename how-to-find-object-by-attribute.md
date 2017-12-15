//    func getTagForKey(key: String) -> Tag?{
//        let cindex = self.tagsForRecent.index(where: { (item) -> Bool in
//            item.tagId == key // test if this is the item you're looking for
//        })
//        if cindex != nil {
//            return self.tagsForRecent[cindex!]
//        } else {
//            return nil
//        }
//    }
//    func getCategoryForKey(key: String) -> Category?{
//        let cindex = self.catsForRecent.index(where: { (category) -> Bool in
//            category.catId == key // test if this is the item you're looking for
//        })
//        if cindex != nil {
//            return self.catsForRecent[cindex!]
//        } else {
//            return nil
//        }
//    }
