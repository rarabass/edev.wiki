let button = UIButton()
button.frame = CGRect(x: 0, y: 0, width: 44, height: 44)
button.setImage(UIImage(named: "IC_All_Categories"), for: .normal)
button.addTarget(self, action: #selector(handleShowAllCategories), for: .touchUpInside)

let barButton = UIBarButtonItem()
barButton.customView = button
