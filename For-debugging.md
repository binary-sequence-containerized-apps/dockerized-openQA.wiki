When something is failing on the containers, you will need to know what is happening within the containers. Here are some tips about debugging these containers.

#### webui

```bash
# Start the container with a bash shell and start the webui manually
user@pc:~$ docker run --rm -it --name openqa_webui -p 80:80 -p 873:873 binarysequence/openqa-webui bash
# then
root@container:~# /root/run_openqa.sh
```

#### worker

```bash
# Start the container with a bash shell and start the worker manually
docker run --privileged --rm -it --name openqa_worker --link openqa_webui:openqa-webui openqa-worker-x86_64 bash
# then
root@container:~# /usr/share/openqa/script/worker --verbose --instance 1
```

###### known pitfalls:
- [using-docker-volumes](https://github.com/binary-sequence-dockerized-apps/dockerized-openQA/wiki/Pitfalls#using-docker-volumes)