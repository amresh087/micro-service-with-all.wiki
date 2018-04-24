## This Application follow micro service architecture
***

The following technologies are used
* Spring Boot
* MongoDb
* Eureka
* Zuul
* Ribbon
* Sleuth
* Hystrix
* Hystrix-Dashboard
* Maven
* java 1.8
* Swagger
* Actuator
* Dev Tool
* spring cloud config server
***

## The work flow of the application
if you want hit url server but using zuul port or you want transfer request from zuul.

http://localhost:8079/api/server/rest/profile/all

This request send zuul proxy server then zuul transfer request to hello-server application 

Here 8079 is port of zuul server
### Api is root path from zuul section
### server
Server is microservice branch
If you want send request from client side mean Load balancing

http://localhost:8079/api/client/rest/profile/all

Here 8079 is port of zuul proxy server then zuul transfer to hello-client application.

Now hello-client application send request to hello-server application.

Finally hello-server send response to hello-client and hello-client send resonse to actual client

***


## Run project

### Run eureka application

open browser and type url

http://localhost:8070/

![](https://github.com/amresh087/imageRepo/blob/master/eureka.png)

### Run Zuul Application
Refresh browser and type url

http://localhost:8070/

Then you can see Zuul application is added sucessfully in Eureka server


![](https://github.com/amresh087/imageRepo/blob/master/zuuladdedoneureka.png)

### Run hello-server Application
Here run two instance for hello-server because checking load balancing(this application run on two port. properties file change port no then run  )

So you can see two instance run on eureka

instance 1

![](https://github.com/amresh087/imageRepo/blob/master/helloserverinstance1.png)

instance 2

![](https://github.com/amresh087/imageRepo/blob/master/helloserverinstance2.png)


### Now Run hello-client application

That is also register on eureka 


***





## PostMan Request
## 1. Get url
http://localhost:8079/api/client/rest/profile/all

Now can check hello-client application response come two server using round Rabin algorithm

Now Here give postman collection link import in your postman

https://github.com/amresh087/imageRepo/blob/master/zuul%20api.postman_collection.json

***


## Swagger Api

http://localhost:8079/api/client/v2/api-docs


http://localhost:8079/api/client/swagger-ui.htm

***

