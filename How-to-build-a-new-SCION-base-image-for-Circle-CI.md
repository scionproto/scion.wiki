1. Login to docker hub with your credentials: `docker login`
2. Pull latest version of ubuntu 16.04 image `docker pull ubuntu:16.04`
3. Build the new base image: `DOCKER_ARGS=--no-cache ./docker.sh base`
4. Check that the image was correctly built: `docker images | grep ethznetsec`
This should show something like: `ethznetsec/scion_base   pending             b9dbb78cf80b        2 minutes ago       1.52GB`
5. Tag the new image (using the image ID) with the name of your PR: `docker tag b9dbb78cf80b ethznetsec/scion_base:prXXXX`
6. Push the new base image to docker hub: `docker push ethznetsec/scion_base:prXXXX`
7. Update `.circleci/config.yml` with the new image hash (last line of the output of step 6)
8. Once the PR gets merged, tag the image with the 'latest' label and push: `docker tag b9dbb78cf80b ethznetsec/scion_base:latest && docker push ethznetsec/scion_base:latest`
9. Cleanup the image tagged with `prXXXX` by visiting https://hub.docker.com/r/ethznetsec/scion_base/tags/ and delete the corresponding image.