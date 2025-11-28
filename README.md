# BackRush Python SDK



**This SDK is compatible with backrush server version 1.8.x. **

backrush is an open-source backend as a service server that abstract and simplify complex and repetitive development tasks behind a very simple to use REST API. backrush aims to help you develop your apps faster and in a more secure way. Use the Python SDK to integrate your app with the backrush server to easily start interacting with all of backrush backend APIs and tools.


## Installation

To install via [PyPI](https://pypi.org/):

```bash
pip install backrush
```


## Getting Started

### Init your SDK
Initialize your SDK with your backrush server API endpoint and project ID which can be found on your project settings page and your new API secret Key from project's API keys section.

```python
from backrush.client import Client
from backrush.services.users import Users

client = Client()

(client
  .set_endpoint('https://[HOSTNAME_OR_IP]/v1') # Your API Endpoint
  .set_project('5df5acd0d48c2') # Your project ID
  .set_key('919c2d18fb5d4...a2ae413da83346ad2') # Your secret API key
  .set_self_signed() # Use only on dev mode with a self-signed SSL cert
)
```

### Make Your First Request
Once your SDK object is set, create any of the backrush service objects and choose any request to send. Full documentation for any service method you would like to use can be found in your SDK documentation or in the [API References](https://backrush.io/docs) section.

```python
users = Users(client)

result = users.create(ID.unique(), email = "email@example.com", phone = "+123456789", password = "password", name = "Walter O'Brien")
```

### Full Example
```python
from backrush.client import Client
from backrush.services.users import Users
from backrush.id import ID

client = Client()

(client
  .set_endpoint('https://[HOSTNAME_OR_IP]/v1') # Your API Endpoint
  .set_project('5df5acd0d48c2') # Your project ID
  .set_key('919c2d18fb5d4...a2ae413da83346ad2') # Your secret API key
  .set_self_signed() # Use only on dev mode with a self-signed SSL cert
)

users = Users(client)

result = users.create(ID.unique(), email = "email@example.com", phone = "+123456789", password = "password", name = "Walter O'Brien")
```

### Error Handling
The backrush Python SDK raises `backrushException` object with `message`, `code` and `response` properties. You can handle any errors by catching `backrushException` and present the `message` to the user or handle it yourself based on the provided error information. Below is an example.

```python
users = Users(client)
try:
  result = users.create(ID.unique(), email = "email@example.com", phone = "+123456789", password = "password", name = "Walter O'Brien")
except backrushException as e:
  print(e.message)
```


## License

Please see the [BSD-3-Clause license](https://raw.githubusercontent.com/backrush/backrush/master/LICENSE) file for more information.
