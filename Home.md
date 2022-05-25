## What error should be sent in case for invalid HTTP client request.

If an HTTP client sends incomplete (e.g. invalid) HTTP request what response should be sent to the requester, for instance to create a profile on server for POST method user needs to send mandatory attribute in body content, but client send HTTP request with insufficient data. In this case what error code should be sent out to the user. 

1. Http Response code 200, with message saying invalid input, needs to send mandatory fields.
4. Http Response code 400, with error message saying invalid input, needs to send mandatory fields.
2. Http Response code 409, with error message saying invalid input, needs to send mandatory fields.
3. Http Response code 500, with error message saying invalid input, needs to send mandatory fields.


please refer more details.
https://stackoverflow.com/questions/7939137/what-http-status-code-should-be-used-for-wrong-input