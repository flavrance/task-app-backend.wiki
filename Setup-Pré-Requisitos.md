# Faça o Download e execute o container RabbitMQ
```sh
$ docker run -d --hostname my-rabbitmq-server --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```
# Faça o Download e execute o container MongoDB
***
```sh
$ ./mongodb.sh
mongo
mongo
56aaa704cabf95d55416b84cc123c8d85d3724b49bed6496c556068e685eb78a
```
# Verifique o Download
***
```sh
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
mongo               latest              d22888af0ce0        17 hours ago        361MB
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                            NAMES
ba28cf144478        mongo               "docker-entrypoint..."   2 days ago          Up 2 days           0.0.0.0:27017->27017/tcp                         setup_mongodb_1
```
# Verifique se o container está executando (running)
***
```sh
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                      NAMES
56aaa704cabf        mongo               "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:27017->27017/tcp   mongo
```
Se tudo correr bem, o MongoDB será executado com a string de conexão `mongodb://10.0.75.1:27017`.