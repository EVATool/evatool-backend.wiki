# Delivery

## Procedure

The build pipeline build and tests the project and generates a jar file. This file, when executed, is the spring application.
When the main branch changes, this pipeline is activated, and the newest version of the server is deployed onto the remote server.

## GitHub Setup

The GitHub Action required for deploying the app into the server and running it required several securely stored parameters:

- HOST: The url or ip address of the remote server
- PORT: The port that allows ssh communication
- USER: The username on the remote machine
- SSH_PRIVATE_KEY: The private ssh key for the user to allow access

A password is not required.

## Server Setup

The server needs to have docker installed, and the installation requires some adjustments (one time setup).
Because sudo rights cannot be obtained without a terminal (and GitHub Actions do not access via a terminal)
The docker installation must be amended to allow non-sudo user execution.

If *docker stop* is not allowed (permission denied) *sudo aa-remove-unknown* might solve the problem.

## GitHub Action

The [GitHub Action](https://github.com/EVATool/evatool-backend/blob/main/.github/workflows/main_deploy_job.yml) can be
broken down into steps:

- Create an executable jar via `mvn -B clean install --file pom.xml`
- Transfer the `Dockerfile`, `deploy.sh script` and `jar` to the remote server\
  (using existing GitHub Action: *garygrossgarten/github-action-scp@release*)
- Execute the `deploy.sh` script on the remote server\
  (using existing GitHub Action: *appleboy/ssh-action@master*)

### The Dockerfile

```
FROM openjdk:11-jdk-slim
VOLUME /tmp
ARG JAR_FILE=evatoolapp.jar
COPY ${JAR_FILE} evatoolapp.jar
ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /evatoolapp.jar ${0} ${@}"]
```

The Dockerfile is used by the docker commands in the `deploy.sh` script.

### The deployment script

The most important script snippets are:

```
docker build -t evatoolapp_image /home/evauser/evatool
```

This creates a new docker image with name `evatoolapp_image` using Dockerfile, that should be located in:
`/home/evauser/evatool`. New updated container will use this image.

```
docker stop evatoolapp_container
```

Stops the currently running container. This technically creates a downtime of the application.
At the moment it takes only a few seconds.

```
docker run --name evatoolapp_container -d --rm -p 443:8080 evatoolapp_image --server.port=8080
```

The previously created docker image is used in a new detached (`-d`) container with the name `evatoolapp_container`.
Option `-p` forwards the ports. Application starts on port `8080` but current server has open port `443`.
The container will be automatically removed when stopped (`--rm`).

## Future of the Project

The build pipeline might be expanded on in the future. A dev_deploy environment (on a server and with a separate branch)
should be created to test new deployment code.

Notes:

- If commands in the `deploy.sh` script fail, the GitHub Action will not be marked with a red cross as failed.
At the moment the output of this script can be inspected only manually in the Action-Log.
- The `jar` file can be zipped and extracted.
