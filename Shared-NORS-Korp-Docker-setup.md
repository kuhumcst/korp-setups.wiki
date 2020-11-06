# Roadmap

- Encodingscript ==> separate github project.
- Merge setups (agree on directory structure).
- Nice to have: Work on minimizing intervening images.


# Background

At NORS, we need three different types of Korp deployment.

- Public (CLARIN)
- Local access for semi-sensitive data (NORS employees and students)
- Private access for sensitive data (individual machines)

We aim for a simple and manageable repo.

- The backend should be maintained as a whole. (Support for controlling which corpora are cwb-encoded via a single CLI argument/envvar).
- Different configurations of the Korp frontend should be maintained separately. (Support for different configurations by choosing the right version of the `frontend/app` directory via the abovementioned CLI argument/envvar).


# Commands

## Build specific configuration of Korp backend and frontend

A specific configuration of the Korp system (backend + frontend), including custom corpus modes and fresh cwb-encoding of provided corpus .vrt files, can be built by providing the CLI argument/envvar BUILD_MODE to docker-compose. 

Linux:
```
BUILD_MODE=memotest docker-compose up -d --build
```

Windows PowerShell:
```
$env:BUILD_MODE="memotest" ; docker-compose up -d --build
```

The options are currently: `BUILD_MODE=(clarin|test|lanchart|memotest|memotest_all|all)`.

In the frontend, the BUILD_MODE parameter is used to select which copy of the `frontend/app` directory is copied to the `app` directory on the Docker image. The folders correspond to the BUILD_MODE options:

- app_clarin
- app_test
- app_lanchart
- app_memotest
- app_memotest_all
- app_all


## Run latest build

When an image has been built, run the following command to launch it without building again.

```
docker-compose up -d
```

# What happens in the build process?

Backend:

- Local directory "corpora" is copied to "corpora" in the backend directory (also mounted on the image as a volume. Path on image: "/opt/host_corpora"). The .vrt files are in "host_corpora/annotated".
- CWB-encoding of .vrt files in "corpora/annotated" at build time; cwb-encoded data placed in "corpora/data" og "corpora/registry", which are available after next `docker-compose up` because they are copied to the image.
- corpora/data og corpora/registry by default contain a small test corpus.
- The CWB encoding is only run if a relevant BUILD_MODE is specified. If no BUILD_MODE is specified, only the test corpus is encoded.
- After the image has been built, `docker-compose up -d` can be run without `--build`. This will launch Korp with the "mode" files and corpora that were copied/encoded last.

Frontend:
- The frontend/app directory corresponding to the `BUILD_MODE` parameter is copied to the image, and provides the settings for the frontend built.


# The CLARIN configuration

The Clarin configuration illustrates how the backend can be added in several different ways.

1. Current setup: Specify settings.korpBackendURL = "https://alf.hum.ku.dk/korp/backend" in frontend/app_clarin/config.js. That's it.
2. Copy cwb-encoded corpora (corpora/data og corpora/registry) to the Docker image. Set CWB_REGISTRY in backend/config.py to corpora/registry,  and set settings.korpBackendURL = localhost:1234.
3. Copy raw .vrt files to corpora/annotated, add encoding scripts for them in corpora/encodingscripts, and run cwb-encoding at build time. ==> Supports dynamically correcting errors, adding annotation etc. in the raw corpora.


