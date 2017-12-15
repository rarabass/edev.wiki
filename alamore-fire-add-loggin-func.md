extension DataRequest {
        public func LogRequest() -> Self {
        //Your logic for logging
        return self
    }
}
When Requesting

Alamofire.request(requestUrl, method: .post, parameters: parameter, encoding: JSONEncoding.default)
            .LogRequest()
            .responseJSON { response in
            //Do your thing
            }
