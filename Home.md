# CIF Software Development Kit for Python
The CIF  Software Development Kit (SDK) for Python contains library code and examples designed to enable developers to build applications using CIF.

# Installation
```bash
$ pip install 'cifsdk>=3.0.0rc2,<4.0'
```

# Examples
## Client
### Config
  ```yaml
  # ~/.cif.yml
  remote: https://localhost
  token: 1234
  ```
### Running out of the box
These plugins are minimal and run out of the box

  ```bash
  $ cif --token 1234 --remote 'https://localhost' -q example.com
  $ cif --token 1234 --remote 'https://localhost' -q example.com --format csv
  $ cif --token 1234 --remote 'https://localhost' -q example.com --format table
  $ cif --token 1234 --remote 'https://localhost' -q example.com --format json
  ```
   
## API
### Search
  ```python
  import logging
  from cifsdk.client.http import HTTP as Client
  from pprint import pprint

  cli = Client(token='1234',
               remote='https://localhost',
               verify_ssl=False)


  ret = cli.indicators_search('example.com')

  filters = {
    "indicator": "example.com",
    "confidence": 6,
  }

  ret = cli.indicators_search(filters=filters)
  pprint(ret)
  ```

### Create
   ```python
   import logging
   from cifsdk.client.http import HTTP as Client

   data = '{"indicator":"example4.com","tlp":"amber","confidence":"8","tags":"malware","provider":"example.com","group":"everyone"}'

   cli = Client(token='1234',
               remote='https://localhost',
               verify_ssl=False)

   ret = cli.indicators_create(data)
   print("submission id: {0}".format(ret))
   ```

### Ping
  ```python
  from cifsdk.client.http import HTTP as Client
  ...

  ret = cli.ping()
  print("roundtrip: %s ms" % ret)
  ```