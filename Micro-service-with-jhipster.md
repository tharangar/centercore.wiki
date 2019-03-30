
Lets start checking the pre requities.

` docker -v                                                                                                                       
Docker version 18.06.1-ce, build e68fc7a

$ docker-compose -v                                
docker-compose version 1.20.1, build 5d8c71b

$ node -v                
v8.11.4

$ java -version          
java version "1.8.0_131"
Java(TM) SE Runtime Environment (build 1.8.0_131-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.131-b11, mixed mode)`


Hear development machine is a ubuntu machine.

**Install jhipster latest**

`sudo npm install generator-jhipster -g`

**Check the version**
`jhipster --version`



**upgrade to swagger new versions**

`sudo npm install swagger-ui@3.1`

**Due to istanbul@0.4.5 deprecated

`sudo npm i nyc`

**install @sinonjs/samsam instead of deprecated samsam@1.3.0

`sudo npm install @sinonjs/samsam`


**Launch the ap**
`sudo jhipster import-jdl app.jdl`

