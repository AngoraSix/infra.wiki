# Build Locally with Docker

Follow the steps below to set up and run the project in your development environment using Docker.

## Prerequisites :hammer_and_pick:

Make sure you have the following programs installed before getting started:

- [Visual Studio Code](https://code.visualstudio.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)

## Installation Steps :clipboard:

1. *Install Maven:*
   - Download Maven from [the official website](https://maven.apache.org/download.cgi).
   - Add the /bin folder to your system's PATH.

2. *Install Node and npm:*
   - Install Node.js and npm from [the official website](https://nodejs.org/).

3. *Install Docker:*
   - Follow the instructions in [the official documentation](https://docs.docker.com/get-docker/) to install Docker.
   - Installing Docker Desktop might be useful.

4. *Install Java and JDK:*
   - Download and install Java and JDK from [Oracle](https://www.oracle.com/java/technologies/javase-downloads.html).

5. *Install Kotlin:*
   - Follow the instructions in the [official Kotlin documentation](https://kotlinlang.org/docs/tutorials/command-line.html) to install Kotlin.

6. *Install Go:*
   - Follow the instructions in [the official Go documentation](https://golang.org/doc/install) to install Go.

7. *Clone Repositories:*
   - Clone all the repositories from this project

8. *Open Development Environment:*
   - Open Visual Studio Code and load the "front" and "infra" projects into a workspace.
   - Open IntelliJ IDEA and add the other projects as modules.

9. *Create JAR Files:*
   - From the root of each module, "clubs," "contributors," and "gateway," run the following command to build the .jar file:
     ```bash
     mvn package
     ```

10. *Add .env File:*
    - Add the .env file to the "infra" folder.

11. *Configure Docker-Compose:*
    - Comment out the "platform" line in the docker-compose.yml file if you are not using an ARM processor on your PC.

12. *Run Docker-Compose:*
    - Execute the following commands to build and run the Docker containers:
      ```bash
      docker-compose build
      docker-compose up
      ```
      
    - Note that this process may take some time.

All set! The project should now be up and running in your development environment.