# Build Docker images

## Dockerfile

Here are the most common types of instructions:

| **Instruction** | **Description** |
| --- | --- |
| [`FROM <image>`](https://docs.docker.com/engine/reference/builder/#from) | Defines a base for your image. |
| [`RUN <command>`](https://docs.docker.com/engine/reference/builder/#run) | Executes any commands in a new layer on top of the current image and commits the result. `RUN` also has a shell form for running commands. |
| [`WORKDIR <directory>`](https://docs.docker.com/engine/reference/builder/#workdir) | Sets the working directory for any `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions that follow it in the Dockerfile. |
| [`COPY <src> <dest>`](https://docs.docker.com/engine/reference/builder/#copy) | Copies new files or directories from `<src>` and adds them to the filesystem of the container at the path `<dest>`. |
| [`CMD <command>`](https://docs.docker.com/engine/reference/builder/#cmd) | Lets you define the default program that is run once you start the container based on this image. Each Dockerfile only has one `CMD`, and only the last `CMD` instance is respected when multiple exist. |

## 1.  Example

**hello.py**

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"
```

**Dockerfile**

```bash
# syntax=docker/dockerfile:1
FROM ubuntu:22.04

# install app dependencies
RUN apt-get update && apt-get install -y python3 python3-pip
RUN pip install flask==2.1.*

# install app
COPY hello.py /

# final configuration
ENV FLASK_APP=hello
EXPOSE 8000
CMD flask run --host 0.0.0.0 --port 8000
```

**Testing**

```bash
docker build -t test:latest .
docker run -p 8000:8000 test:latest
```