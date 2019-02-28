###  **HTTP 500 when some API requests are called from the browsers address bar which are working in swagger or curl**
SOLUTION: The rest API evaluates the requested HTTP `content-type` (which is set to json per default in swagger-ui but usually is html if you send the request from the browser's address bar) but also has an option (the `format` parameter) which overrides the requested content type. Please use the `format` parameter in order to select the desired return type when it is not possible to properly set the `content-type` during calling the API.



