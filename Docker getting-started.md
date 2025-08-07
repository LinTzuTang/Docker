# Docker getting-started

[Overview](https://docs.docker.com/get-started/)

## 1.  Create a Dockerfile

```bash
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

## 2.  Build the container image

```bash
docker build -t getting-started .
```

## 3.  Run & Remove container

```bash
docker run -dp 3000:3000 getting-started
```

`d` - run the container in detached mode (in the background)

`p 3000:3000` - map port 80 of the host to port 80 in the container

```bash
docker rm -f <the-container-id>
```

# Sharing the image

## 1. **Create a Repo**

1. Go to [Docker Hub](https://hub.docker.com/) and log in if you need to.
2. Click the **Create Repository** button.
3. For the repo name, use `getting-started`. Make sure the Visibility is `Public`.
4. Click the **Create** button!

## 2. Pushing the image

1. Login to Docker Hub by clicking the "Sign In" button in Docker Desktop or using command.

```bash
docker login -u tzutang
```

1. Use the `docker tag`command to give the `getting-started`image a new name.

```bash
docker tag getting-started tzutang/getting-started:v1
```

1. Push

```bash
docker push tzutang/getting-started:v1
```

# Persist the DB

## 1.  N**amed volume**

1. Create a volume

```bash
docker volume create todo-db
```

1. Add the `-v`flag to start the todo app container

```bash
docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started
```

- Diving into our Volume

```bash
docker volume inspect todo-db
[
    {
        "CreatedAt": "2022-12-26T07:31:02Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/todo-db/_data",
        "Name": "todo-db",
        "Options": {},
        "Scope": "local"
    }
]
```

## 2.  **Bind Mounts**

1. `cd`into app source code directory

```bash
cd /path/to/getting-started/app
```

1. Run the following command

```bash
docker run -dp 3000:3000 \
    -w /app -v "$(pwd):/app" \
    node:18-alpine \
    sh -c "yarn install && yarn run dev"
```

- `dp 3000:3000` - Run in detached (background) mode and create a port mapping
- `w /app` - sets the container's present working directory where the command will run from
- `v "$(pwd):/app"` - bind mount (link) the host's present `getting-started/app` directory to the container's `/app` directory. Note: Docker requires absolute paths for binding mounts, so in this example we use `pwd` for printing the absolute path of the working directory
- `node:18-alpine` - the image to use. Note that this is the base image for our app from the Dockerfile
- `sh -c "yarn install && yarn run dev"` - the command. We're starting a shell using `sh` (alpine doesn't have `bash`) and running `yarn install` to install *all* dependencies and then running `yarn run dev`. If we look in the `package.json`, we'll see that the `dev` script is starting `nodemon`.
1. Watch the logs using `docker logs -f <container-id>`

# **Container networking**

## 1. **Start MySQL**

1. Create the network

```bash
docker network create todo-app
```

1. Start a MySQL container and attach it to the network

```bash
docker run -d \
     --network todo-app --network-alias mysql \
     -v todo-mysql-data:/var/lib/mysql \
     -e MYSQL_ROOT_PASSWORD=secret \
     -e MYSQL_DATABASE=todos \
     mysql:8.0
```

1. To confirm we have the database up and running, connect to the database and verify it connects.

```bash
docker exec -it <mysql-container-id> mysql -u root -p
```

In the MySQL shell

```sql
SHOW DATABASES;
+--------------------+
 | Database           |
 +--------------------+
 | information_schema |
 | mysql              |
 | performance_schema |
 | sys                |
 | todos              |
 +--------------------+
 5 rows in set (0.00 sec)

exit
```

## 2. **Connect to MySQL**

use the [**nicolaka/netshoot](https://github.com/nicolaka/netshoot)** container, which ships with a *lot* of tools that are useful for troubleshooting or debugging networking issues.

1. Start a new container using the nicolaka/netshoot image. Make sure to connect it to the same network.

```bash
docker run -it --network todo-app nicolaka/netshoot
```

1. Inside the container, we’re going to use the `dig`command, which is a useful DNS tool. We’re going to look up the IP address for the hostname `mysql`

```bash
dig mysql
; <<>> DiG 9.18.8 <<>> mysql
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 61206
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;mysql.                         IN      A

;; ANSWER SECTION:
mysql.                  600     IN      A       172.18.0.2

;; Query time: 10 msec
;; SERVER: 127.0.0.11#53(127.0.0.11) (UDP)
;; WHEN: Mon Dec 26 08:59:42 UTC 2022
;; MSG SIZE  rcvd: 44
```

In the “ANSWER SECTION”, you will see an `A` record for `mysql`that resolves to  172.18.0.2
While `mysql`isn’t normally a valid hostname, Docker was able to resolve it to the IP address of the container that had that network alias( `--network-alias`)

## 3. **Run your app with MySQL**

1. **Note**: for MySQL versions 8.0 and higher, make sure to include the following commands in `mysql`.
    
    ```sql
    ALTER USER 'root' IDENTIFIED WITH mysql_native_password BY 'secret';
    flush privileges;
    ```
    
2. We’ll specify each of the environment variables above, as well as connect the container to our app network.

```bash
docker run -dp 3000:3000 \
   -w /app -v "$(pwd):/app" \
   --network todo-app \
   -e MYSQL_HOST=mysql \
   -e MYSQL_USER=root \
   -e MYSQL_PASSWORD=secret \
   -e MYSQL_DB=todos \
   node:18-alpine \
   sh -c "yarn install && yarn run dev"
```

1. If we look at the logs for the container (`docker logs -f <container-id>`), we should see a message indicating it’s using the mysql database.

```bash
$ nodemon src/index.js
[nodemon] 2.0.20
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node src/index.js`
Waiting for mysql:3306.
Connected!
Connected to mysql db at host mysql
Listening on port 3000
```

1. Open the app in your browser and add a few items to your todo list
2. Connect to the mysql database and prove that the items are being written to the database. Remember, the password is **secret**

```bash
docker exec -it <mysql-container-id> mysql -p todos
```

And in the mysql shell, run the following:

```sql
mysql> select * from todo_items;
+--------------------------------------+------+-----------+
| id                                   | name | completed |
+--------------------------------------+------+-----------+
| 44bc9f1f-0f9f-4331-81f9-e79f79b943d0 | a    |         0 |
| b37f0ed0-cffd-4a27-96b0-3d6ecf3f9155 | b    |         0 |
| 8759a283-538f-4729-bb60-40b6d06d4a1e | c    |         0 |
+--------------------------------------+------+-----------+
3 rows in set (0.00 sec)
```

# **Docker Compose**

## 1. **Create the Compose file**

The command that we used for that containers:

**app service**

```bash
docker run -dp 3000:3000 \
  -w /app -v "$(pwd):/app" \
  --network todo-app \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=secret \
  -e MYSQL_DB=todos \
  node:18-alpine \
  sh -c "yarn install && yarn run dev"
```

**MySQL service**

```bash
docker run -d \
  --network todo-app --network-alias mysql \
  -v todo-mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=todos \
  mysql:8.0
```

At the root of the app project, create a file named `docker-compose.yml`.

```bash
services:
  app:
    image: node:18-alpine
    command: sh -c "yarn install && yarn run dev"
    ports:
      - 3000:3000
    working_dir: /app
    volumes:
      - ./:/app
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos

  mysql:
    image: mysql:8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos

volumes:
  todo-mysql-data:
```

## 2. **Run the application stack**

1. Start up the application.  `-d`flag to run everything in the background

```bash
docker compose up -d
```

2. Tear it all down

```bash
docker compose down
```

- By default, named volumes in your compose file are NOT removed when running `docker compose down`To remove the volumes, you will need to add the `--volumes`flag