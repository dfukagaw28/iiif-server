# iiif-server

Simple IIIF Image server

## How to use

Clone the repository:

```
$ sudo mkdir -p /home/docker/compose

$ sudo cd /home/docker/compose

$ sudo git clone https://github.com/dfukagaw28/iiif-server.git

$ cd iiif-server
```

Setup the config file:

```
$ sudo cp docker-compose.sample.yml docker-compose.yml

$ sudo vi docker-compose.yml
```

Create and start containers (in detached mode):

```
$ sudo docker-compose pull

$ sudo docker-compose build

$ sudo docker-compose up -d
```

Access via HTTP:

```
$ curl -si http://iiif.tiramis2.doshisha.ac.jp/hyaku2017A/manifest.json

$ curl -si http://iiif.tiramis2.doshisha.ac.jp/v3/image/hyaku2017/002.tif/info.json

$ curl -Oi https://iiif.tiramis2.doshisha.ac.jp/v3/image/hyaku2017/002.tif/full/max/0/default.jpg
$ du -h default.jpg
492K    default.jpg
```

## How to update

Updates are not deployed automatically. Run the following on the server:

```
$ cd /home/docker/compose/iiif-server

$ sudo git pull

$ sudo docker-compose pull

$ sudo docker-compose build --pull

$ sudo docker-compose up -d
```

`build --pull` also refreshes the Python base image. `up -d` recreates only the
containers whose image has changed, so expect a few seconds of downtime.

`docker-compose.yml` is not tracked by git and is left untouched by `git pull`.
When `docker-compose.sample.yml` changes (e.g. a new iipsrv version), apply the
change to `docker-compose.yml` by hand:

```
$ sudo git diff ORIG_HEAD -- docker-compose.sample.yml
```

Then check that the server responds (see "Access via HTTP" above).

## Maintenance

GitHub Actions runs the tests on every push (`.github/workflows/test.yml`), both
with uv and inside the Docker image. Dependabot opens pull requests each month
for Python packages, the Python base image and GitHub Actions
(`.github/dependabot.yml`). Python itself stays on 3.13; upgrade it by hand
(`Dockerfile` and the workflow).

## For developers

### Update dependencies

Dependencies are managed with [uv](https://docs.astral.sh/uv/) (`pyproject.toml` and `uv.lock`).

```
$ uv lock --upgrade-package tornado
```

To add a new package:

```
$ uv add <package>
```

### Run tests

```
$ uv run pytest
```
