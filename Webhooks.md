# Webhooks

```kazoo_webhooks```

For webhooks, we use the `Flask` web microframework to allow us to spin up a server and get a URL kazoo webhooks can use to send data. 

The payload from kazoo comes in `application/x-www-form-urlencoded` format and not JSON. Hence the `request.form` command that parses the data for specified keys. `x-www-form-urlencoded` is a `dict` type but the only difference is that it is immutable.

All the code is doing in this file, is routing all data for kazoo to, `@app.route('/kazoo', methods=['POST'])` and listening for any `POST` from kazoo, which is then printed to the screen `print(request.form)`

> with app.test_request_context('/kazoo', method='POST'):
        
>         assert request.path == '/kazoo'
>         assert request.method == 'POST' 

This is just running some assertions to check and ensure the data being sent is what we subscribed to.