# User Service

#### Create MySQL Container for User Service 

```sh
docker container run  -d --name mysql-user \

-e MYSQL_ROOT_PASSWORD=123456 \

-e MYSQL_DATABASE=user  mysql:latest
```


[[images/Deployments-with-Docker/1.png]]



#### Compile User Service 

```sh
mvn clean package
```



[[images/Deployments-with-Docker/2.png]]



#### Create Dockerfile for User Service

/user-service/Dockerfile

```dockerfile
FROM frolvlad/alpine-oraclejdk8:slim
ADD  ./target/user-service.jar app.jar
ENTRYPOINT [ "sh", "-c", "java -jar app.jar" ]
```



[[images/Deployments-with-Docker/3.png]]



#### Create User Service Docker Image

```sh
docker image build -t user-service .
```



[[images/Deployments-with-Docker/4.png]]



#### Create user-service container  and Link to mysql-user container

```sh
docker container run  -d --name user-service \
--link mysql-user \
-p 9001:9001 user-service
```



[[images/Deployments-with-Docker/5.png]]



#### Test User Service



[[images/Deployments-with-Docker/6.png]]



# Order Service



#### Create MySQL Container for User Service 

```sh
docker container run  -d --name mysql-order  \
-e MYSQL_ROOT_PASSWORD=123456 \
-e MYSQL_DATABASE=order  mysql:latest
```



[[images/Deployments-with-Docker/7.png]]



#### Compile Order Service 

```sh
mvn clean package
```



[[images/Deployments-with-Docker/8.png]]



#### Create Dockerfile for User Service

/order-service/Dockerfile

```dockerfile
FROM frolvlad/alpine-oraclejdk8:slim
ADD  ./target/order-service.jar app.jar
ENTRYPOINT [ "sh", "-c", "java -jar app.jar" ]
```



[[images/Deployments-with-Docker/9.png]]



#### Create Order Service Docker Image

```sh
docker image build -t order-service .
```



[[images/Deployments-with-Docker/10.png]]



#### Create user-service container  and Link to mysql-user container

```sh
docker container run  -d --name order-service \
--link mysql-order \
--link user-service \
-p 9002:9001 order-service
```



[[images/Deployments-with-Docker/11.png]]



#### Test User Service



[[images/Deployments-with-Docker/12.png]]