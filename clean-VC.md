+import UIKit
+
+protocol DataChanged {
+    func updateApply(_ filters:[TagStatusFilter] ) -> Void
+}
+
+typealias FiltersSelectedCB = (_ filters:[TagStatusFilter]) -> Void
+
+class FilterContainerVC: UIViewController, DataChanged {
+
+    @IBOutlet weak var btnApply: UIButton!
+    @IBOutlet weak var containerView: UIView!
+
+    var filterStatuses:[TagStatusFilter] = [TagStatusFilter]()
+    var cbApply:FiltersSelectedCB? = nil
+
+    override func viewDidLoad() {
+        super.viewDidLoad()
+        setupENLNavBar(title: "Filter", isTranslucent: false, enableShadow: true, isModalPresentation: true)
+        updateApply(filterStatuses)
+    }
+
+    override func didReceiveMemoryWarning() {
+        super.didReceiveMemoryWarning()
+        // Dispose of any resources that can be recreated.
+    }
+
+    override func goback(sender: UIBarButtonItem) {
+        dismiss(animated: true) {
+        }
+    }
+
+    /*
+    // MARK: - Navigation
+
+    // In a storyboard-based application, you will often want to do a little preparation before navigation
+    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
+        // Get the new view controller using segue.destinationViewController.
+        // Pass the selected object to the new view controller.
+    }
+    */
+
+    @IBAction func btnApplyTapped(_ sender: Any) {
+
+        if let cb = cbApply {
+            cb(filterStatuses)
+        }
+    }
+
+    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
+        if segue.identifier == "FilterListEmbedSegue" {
+
+            if let dest = segue.destination as? FilterListVC {
+                dest.filterStatuses = filterStatuses
+                dest.applyDelegate = self
+            }
+        }
+    }
+
+}
+
+
+extension FilterContainerVC {
+
+    func updateApply(_ filters:[TagStatusFilter] ) -> Void {
+        self.filterStatuses = filters
+
+        if filters.count > 0 {
+            btnApply.isEnabled = true
+            btnApply.backgroundColor = UIColor.ENLDefault.PrimaryButtonColor
+            btnApply.setTitleColor(UIColor.white, for: .normal)
+        }
+        else {
+            btnApply.isEnabled = false
+            btnApply.backgroundColor = UIColor.gray
+            btnApply.setTitleColor(UIColor.white, for: .normal)
+        }
+    }
+}
