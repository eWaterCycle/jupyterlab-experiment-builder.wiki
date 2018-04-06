Trail of https://github.com/jupyterhub/jupyterhub-deploy-docker

# Install

```bash
git clone git@github.com:jupyterhub/jupyterhub-deploy-docker.git .
```

## HTTPS

The local server will not be on internet so we can not use certbot.
Use self signed cert

```bash
mkdir -p secrets
cd secrets
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout jupyterhub.key -out jupyterhub.crt
Common Name (e.g. server FQDN or YOUR name) []:localhost
```

## Build

Setup `secrets/oauth.env` file use https://localhost/hub/oauth_callback as auth callback url.

Fill `userlist` file with people from https://github.com/orgs/eWaterCycle/people.

```bash
make build
```
## Notebook image

Skip build, will use [ewatercycle/experiment-builder](https://github.com/eWaterCycle/jupyterlab-experiment-builder) image later.

## Run

```bash
export DOCKER_NOTEBOOK_IMAGE=ewatercycle/experiment-builder
docker-compose up -d
```

Open https:/localhost and accept self-signed certificate.

# Test

1. Login
2. Open work directory
3. Open terminal 
4. Run `conda install -y -c conda-forge iris-sample-data`
5. Open Python3 notebook

```python
import iris
import iris.plot as iplt
fname = iris.sample_data_path('air_temp.pp')
temperature = iris.load_cube(fname)
temperature_1d = temperature[5, :]
iplt.plot(temperature_1d)
```

# Call API

```python
import requests
token = '<token generated at https://localhost/hub/token>'
api_url = 'https://localhost/hub/api'
s = requests.Session()
s.headers = {'Authorization': 'token %s' % token}
s.verify='secrets/jupyterhub.crt'

# List users
s.get(api_url + '/users').json()

# Start a server
r = s.post(api_url + '/users/sverhoeven/server')
```

# Conclusion

Works, but jupyterhub_config.py in Docker image can only be altered by some env vars.
For actual deployment more control is required.
