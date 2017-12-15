+//
+//  FilterCell.swift
+//  Footprint
+//
+//  Created by Sajid Khan on 10/30/17.
+//  Copyright © 2017 Enlighted Inc. All rights reserved.
+//
+
+import UIKit
+
+typealias FilterIsSelectedCallback = (_ gid:String) -> Void
+typealias FilterIsNotSelectedCallback = (_ gid:String) -> Void
+typealias FilterRemovedCallback = (_ gid:String) -> Void
+
+struct  FilterDetailData {
+    let gid:String
+    let label:String
+    let imageName:String
+    let state:FilterState
+    let cbIs:FilterIsSelectedCallback?
+    let cbIsNot:FilterIsNotSelectedCallback?
+    let cbRemoved:FilterRemovedCallback?
+}
+
+class FilterCell: UITableViewCell {
+
+    @IBOutlet weak var ivSelection: UIImageView!
+    @IBOutlet weak var lblText: UILabel!
+    @IBOutlet weak var btnIsNot: UIButton!
+    @IBOutlet weak var btnIs: UIButton!
+
+    var detailData:FilterDetailData? = nil
+
+    override func awakeFromNib() {
+        super.awakeFromNib()
+
+        btnIs.layer.borderWidth = 1
+        btnIsNot.layer.borderWidth = 1
+
+        btnIs.layer.borderColor = UIColor.ENLDefault.PrimaryBlue.cgColor
+        btnIsNot.layer.borderColor = UIColor.ENLDefault.PrimaryBlue.cgColor
+        ivSelection.isUserInteractionEnabled = true
+        let gesture = UITapGestureRecognizer(target: self, action: #selector(FilterCell.handleDeleteTap(_:)))
+        ivSelection.addGestureRecognizer(gesture)
+        ivSelection.image = UIImage(named: "ic_sub")
+    }
+
+
+    override func setSelected(_ selected: Bool, animated: Bool) {
+        super.setSelected(selected, animated: animated)
+    }
+
+    @IBAction func btnIsTapped(_ sender: Any) {
+        if let dd = detailData, let cb = detailData?.cbIs {
+            cb(dd.gid)
+        }
+    }
+
+
+    @IBAction func btnIsNotTapped(_ sender: Any) {
+        if let dd = detailData, let cb = detailData?.cbIsNot {
+            cb(dd.gid)
+        }
+    }
+
+    func handleDeleteTap(_ sender: UIGestureRecognizer) {
+
+        if let dd = detailData, let cb = detailData?.cbRemoved {
+            cb(dd.gid)
+        }
+    }
+
+    func configure(_ data:FilterDetailData) -> Void {
+
+        detailData = data
+
+        if let dd = detailData {
+            lblText.text = dd.label
+            //ivSelection =
+
+            switch dd.state {
+            case .Is:
+                setButtonActive(btnIs)
+                setButtonInActive(btnIsNot)
+
+            case .IsNot:
+                setButtonActive(btnIsNot)
+                setButtonInActive(btnIs)
+
+            case .None:
+                setButtonInActive(btnIsNot)
+                setButtonInActive(btnIs)
+            }
+        }
+    }
+
+
+    func setButtonActive(_ btn:UIButton) {
+        btn.backgroundColor = UIColor.ENLDefault.PrimaryBlue
+        btn.setTitleColor(UIColor.white, for: .normal)
+    }
+
+
+    func setButtonInActive(_ btn:UIButton) {
+        btn.backgroundColor = UIColor.white
+        btn.setTitleColor(UIColor.ENLDefault.PrimaryBlue, for: .normal)
+    }
+
Add a comment to this line
+}
