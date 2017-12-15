// Configure the cell...
let cell: UITableViewCell = {
    guard let cell = tableView.dequeueReusableCell(withIdentifier: "RecentCell") else {
        // Never fails:
        return UITableViewCell(style: UITableViewCellStyle.default, reuseIdentifier: "RecentCell")
    }
    return cell
}()
