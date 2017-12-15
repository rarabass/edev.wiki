func fetchTasks() {
        output.text = "Getting task lists..."

        let query = GTLRTasksQuery_TasklistsList.query()
        query.maxResults = 10
        service.executeQuery(query,
                             delegate: self,
                             didFinish: #selector(displayResultWithTicket(ticket:finishedWithObject:error:))
        )
    }


    // Process the response and display output
    func displayResultWithTicket(ticket: GTLRServiceTicket,
                                 finishedWithObject response : GTLRTasks_TaskLists,
                                 error : NSError?) {

        if let error = error {
            showAlert(title: "Error", message: error.localizedDescription)
            return
        }

        var outputText = ""

        if let taskLists = response.items, !taskLists.isEmpty {
            for taskList in taskLists {
                // The API field "id" is renamed "identifier" in this library.
                outputText += "\(taskList.title ?? "") (\(taskList.identifier!))\n"
            }
        } else {
            outputText = "No task lists found."
        }

        output.text = outputText
    }
