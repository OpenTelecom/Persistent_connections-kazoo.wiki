# Webhooks

```kazoo_webhooks```

For webhooks, we use the `Flask` web microframework to allow up to spin up a server and get a URL kazoo webhooks can use to send data. 

The payload from kazoo comes in `application/x-www-form-urlencoded` format and not JSON. Hence the `request.form` command that parses the data for specified keys. `x-www-form-urlencoded` is a `dict` type but the only difference is that it is immutable.

All the code is doing in this file, is routing all data for kazoo to, `@app.route('/kazoo', methods=['POST'])` and lsitening for any `POST` from kazoo, which is then printed to the screen `print(request.form)`

```with app.test_request_context('/kazoo', method='POST'):
        """
        now you can do something with the request until the
        end of the with block, such as basic assertions:
        TEMPLATE
        """

        assert request.path == '/kazoo'
        assert request.method == 'POST'```

This is just running some assertions t check ensure the data being sent is what was subscribed to.