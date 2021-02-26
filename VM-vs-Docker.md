# Virtual machine vs. Docker

## VM - Proof of Concept (PoC)

* [VirtualBox](https://www.virtualbox.org) was used for PoC
* [Ubuntu Sever 20.04](https://ubuntu.com/download/server) was used for as OS-Image for VM
* Create VM ([Video-Tutorial](https://www.youtube.com/watch?v=PhErfLCd7OQ))
* Configuration of VM (SSH, port forwarding and so on - use [google](https://google.com))
* Install Apache Tomcat on VM ([Tutorial](https://www.digitalocean.com/community/tutorials/install-tomcat-9-ubuntu-1804))
* Add new maven plugin `tomcat7-maven-plugin` for your Spring Boot Application
  to deploy you App onto remote tomcat
  * see [vmpoc - pom](https://github.com/EVATool/evatool-poc/blob/main/vmpoc/pom.xml)
  * use [google](https://google.com) for more details
* `mvn tomcat7:deploy` to deploy your Spring Boot Application

## Docker - PoC

* Install [Docker](https://www.docker.com)
    * local as well as remote installation ware used for PoC
* Create [Dockerfile](https://github.com/EVATool/evatool-poc/blob/main/dockerpoc/Dockerfile)
    * Tutorials:
      * [Getting Started | Spring Boot with Docker](https://spring.io/guides/gs/spring-boot-docker/)
      * [Topical Guide | Spring Boot Docker](https://spring.io/guides/topicals/spring-boot-docker)  
* Create delivery shell script ([local](https://github.com/EVATool/evatool-poc/blob/main/dockerpoc/local_delivery.sh)
as well as [remote](https://github.com/EVATool/evatool-poc/blob/main/dockerpoc/vm_delivery.sh))
* use shell script to deploy/deliver your Docker container  

