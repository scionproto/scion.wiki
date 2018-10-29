1. Login to docker hub with your credentials: `docker login`
2. Pull latest version of ubuntu 16.04 image `docker pull ubuntu:16.04`
3. Build the new base image: `DOCKER_ARGS=--no-cache ./docker.sh base`
4. Check that the image was correctly built: `docker images | grep scionproto`
This should show something like: `scionproto/scion_base   pending             b9dbb78cf80b        2 minutes ago       1.52GB`
5. Tag the new image (using the image ID) with the name of your PR: `docker tag b9dbb78cf80b scionproto/scion_base:prXXXX`
6. Push the new base image to docker hub: `docker push scionproto/scion_base:prXXXX`
7. Update `.circleci/config.yml` with the new image hash (last line of the output of step 6)
8. _(Experimental)_ Update `.buildkite/pipeline.yml` with the new image hash
9. Once the PR gets lgtm'd and just before merging, tag the image with the 'latest' label and push: `docker tag b9dbb78cf80b scionproto/scion_base:latest && docker push scionproto/scion_base:latest`
10. Cleanup the image tagged with `prXXXX` by visiting https://hub.docker.com/r/scionproto/scion_base/tags/ and delete the corresponding image.