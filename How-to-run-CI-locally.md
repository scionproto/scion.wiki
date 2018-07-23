Make sure you have `circleci` installed and up to date (see https://circleci.com/docs/2.0/local-cli/).

Build the docker image:
```
./docker.sh base
./docker.sh build
```

(Note that directly using the docker image referenced in `.circleci/config.yml` _does not_ work.)

Run CI:
```
tools/ci/local
```