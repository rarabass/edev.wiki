    class func signOutUser () {
        
        let window  = UIApplication.shared.delegate?.window
        let rootVC = window??.rootViewController
        
        rootVC?.view.removeFromSuperview()
        
        let loginSB = UIStoryboard(name: "Login", bundle: nil)
        if let loginVC = loginSB.instantiateInitialViewController() {
            
            Globals.shared.logout()
            UserDefaultsManager.resetRecentBookmarks()
            
            window??.rootViewController = loginVC
            window??.addSubview(loginVC.view)
        }
    }
