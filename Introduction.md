## Expectations

1. As a user, I want to start the containers without needing docker volumes, or any external data, so I can test the docker images as they are.*
2. As a user, I want to run the webui container and the worker container on different machines without needing docker volumes, or any external data, so I can test the docker images as they are.*
3. As a user, I want that the containers provide hints for text files configuration, to allow me know which parameters are available to configure the services inside the container.
4. As a user, I want to be able to use volumes to keep important data outside the container on productive instances.

* For 1 and 2, the parameter --link is not considered external data, even when an external ip address is provided.


## Dockerfile versions

There are two Dockerfiles included in this project. Each Dockerfile has a version label which contains the date _last modified_. This helps to know which Dockerfile version was used to build each docker image.


## Docker images

The generated images can be found on docker hub here: https://hub.docker.com/u/binarysequence/

- docker image for _webui_: https://hub.docker.com/r/binarysequence/openqa-webui/
- docker image for _worker-x86_64_: https://hub.docker.com/r/binarysequence/openqa-worker-x86_64/


## Docker images versions

Each docker image is also tagged with a _build date_. This helps to find the Dockerfile version used. But they may not have the same date, since the same Dockerfile can be reused to build an image with a more recent openQA version and a more recent Tumbleweed snapshot.

If an image has the tag _2017-11-24_, the Dockerfile used may have version _2017-11-24_ or less (like _2017-11-22_).

The images tag can also contain the version of openQA package: eg. _2017-12-11_4.5.1511814842.53907890-1.1_


## Git tags

Git tags are used to mark the commit that contains the Dockerfile version. For example, the commit tagged with **webui_2017-11-15** contains the Dockerfile used as version _2017-11-15_.