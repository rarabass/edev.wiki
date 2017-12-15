let  vc =  self.navigationController?.viewControllers.filter({$0 is ViewController}).first
self.navigationController?.popToViewController(vc!, animated: true)
