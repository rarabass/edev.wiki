1. initinalize a variable:

lazy var refreshControl: UIRefreshControl = {
    let refreshControl = UIRefreshControl()
    refreshControl.addTarget(self, action: #selector(TagListViewController.handleRefresh(refreshControl:)), for: UIControlEvents.valueChanged)

    return refreshControl
}()

2. add it to tablevew
self.tableView.addSubview(self.refreshControl)


3. handler
func handleRefresh(refreshControl: UIRefreshControl) {
    print("handleRefresh \(refreshControl)")
    // Do some reloading of data and update the table view's data source
    // Fetch more objects from a web service, for example...
    self.refreshTagPositions()
    // Simply adding an object to the data source for this example

    self.tableView.reloadData()
    refreshControl.endRefreshing()
}
