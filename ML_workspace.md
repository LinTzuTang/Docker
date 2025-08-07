# ML workspace

[https://github.com/ml-tooling/ml-workspace](https://github.com/ml-tooling/ml-workspace)

```bash
docker run -d \
    -p 8080:8080 \
    --name "ml-workspace" \
    -v "${PWD}:/workspace" \
    --env AUTHENTICATE_VIA_JUPYTER="tzutang" \
    --shm-size 512m \
    --restart always \
    mltooling/ml-workspace:0.13.2
```

**GPU version**

```bash
docker run -d \
    -p 8880:8080 \
		--gpus all \
    --name "ml-workspace" \
    -v "${PWD}:/workspace" \
    --env AUTHENTICATE_VIA_JUPYTER="tzutang" \
		--env WORKSPACE_SSL_ENABLED="true" \
    --shm-size 512m \
    --restart always \
    mltooling/ml-workspace-gpu:0.13.2
```

[Docker](https://hub.docker.com/r/cschranz/gpu-jupyter)

```bash
docker run --gpus all -d -it -p 8888:8888 -v $(pwd):/home/jovyan/work \
	-e GRANT_SUDO=yes -e JUPYTER_ENABLE_LAB=yes \
	--user root \
	cschranz/gpu-jupyter:v1.4_cuda-11.2_ubuntu-20.04 bash
```

```bash
nvcc -V
```

```bash
jupyter notebook --ip 0.0.0.0 --allow-root --port 8888 --no-browser
```

[Docker - Anaconda documentation](https://docs.anaconda.com/anaconda/user-guide/tasks/docker/)

```bash
sudo docker run -i -t -v "${PWD}:/home" -p 8888:8888 --name "rtdl" tzutang/rtdl
```