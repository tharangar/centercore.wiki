## Jhipster for microservice development and deployment

Ref : [Jhipster site](https://www.jhipster.tech/jhipster-uml/)

Ref : [Jhipster microservice with various deployments](https://dzone.com/articles/develop-and-deploy-microservices-with-jhipster-1)

Ref : [Jhipster microservice based for this page](https://medium.com/@deepu105/create-full-microservice-stack-using-jhipster-domain-language-under-30-minutes-ecc6e7fc3f77)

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

**Install gradle**
`sudo apt install -y gradle`

Hear development machine is a ubuntu machine.

**Install jhipster latest**

`sudo npm install generator-jhipster -g`

**Check the version**
`jhipster --version`

**Start Building**

`mkdir ecommerce && cd ecommerce`

**Create the app.jdl**

`nano app.jdl`



**upgrade to swagger new versions**

`sudo npm install swagger-ui@3.1`

**Due to istanbul@0.4.5 deprecated

`sudo npm i nyc`

**install @sinonjs/samsam instead of deprecated samsam@1.3.0

`sudo npm install @sinonjs/samsam`


**Launch the ap**
`sudo jhipster import-jdl app.jdl`

**This application wants java 1.8. if you have multiple java versions installed use following command to switch.**

`sudo update-alternatives --config java`


Use

sudo update-alternatives --config java
which lists all installed versions with current active one marked and provides dialog to switch:

There are 3 choices for the alternative java (providing /usr/bin/java).

Selection    Path...

------------------------------------------------------------

  0            /usr/lib/jvm/java-9-oracle/bin/java...

* 1            /usr/lib/jvm/java-7-oracle/jre/bin/java...

  2            /usr/lib/jvm/java-8-oracle/jre/bin/java...

  3            /usr/lib/jvm/java-9-oracle/bin/java...

Press <enter> to keep...[*], or type selection number: 
Use

`export JAVA_HOME="$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));')"
to set $JAVA_HOME from current active version`


### Once Application building is over then you have to start to deploy it with docker file.



