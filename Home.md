Welcome to the WKWebView_POST wiki!

添加分类文件后无需任何代码即可使用，
调用方式：
`    NSMutableURLRequest *request = [NSMutableURLRequest requestWithURL:url cachePolicy:NSURLRequestReloadIgnoringCacheData timeoutInterval:60.0];`
    `request.HTTPMethod = @"POST";`
    `[request setHTTPBody:[[self postParams:params] dataUsingEncoding:NSUTF8StringEncoding]];`
    `[self.webView loadRequest:request];` 

