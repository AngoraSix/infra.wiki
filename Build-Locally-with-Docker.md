Follow the steps below to set up and run the project in your development environment using Docker.

## Prerequisites :hammer_and_pick:

Make sure you have the following programs installed before getting started:

- [Visual Studio Code](https://code.visualstudio.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)

Install the following resources (Windows):
1. *Install Maven:* (>3.x)
   - Download Maven from [the official website](https://maven.apache.org/download.cgi).
   - Add the /bin folder to your system's PATH.

2. *Install Node and npm:* (>18.x)
   - Install Node.js and npm from [the official website](https://nodejs.org/).

3. *Install Docker and docker-compose:*
   - Follow the instructions in [the official documentation](https://docs.docker.com/get-docker/) to install Docker.
   - Installing Docker Desktop might be useful.

4. *Install Java and JDK:* (>jdk-17)
   - Download and install Java and JDK from [Oracle](https://www.oracle.com/java/technologies/javase-downloads.html).

5. *Install Kotlin:* (usually is installed with intellij)
   - Follow the instructions in the [official Kotlin documentation](https://kotlinlang.org/docs/tutorials/command-line.html) to install Kotlin.

6. *Install Go:* (go1.21.x)
   - Follow the instructions in [the official Go documentation](https://golang.org/doc/install) to install Go.

7. *Setup IntelliJ Coding Style*:
   - `Preferences > Editor > Code Style > Kotlin > (Gear Icon) > Import Scheme > IntelliJ IDEA code style > (search for infra/resources/dev-settings/kotlin XML file`

   - Then setup [Ktlint Plugin](https://pinterest.github.io/ktlint/latest/install/setup/) (in `distract free` mode) 



For Linux or macOS you can add these packages with your package manager (apt, pacman, etc).

## Installation Steps :clipboard:

1. *Clone Repositories:*
   - Clone all the repositories from this project, respect directory structure:
      ```sh           
      mkdir -p angorasix
      cd angorasix
      git clone git@github.com:AngoraSix/build.parent-pom.kotlin.git parent-poms/parent-pom-kotlin         
      git clone git@github.com:AngoraSix/build.parent-pom.spring-java.git parent-poms/parent-pom-spring-java   
      git clone git@github.com:AngoraSix/build.parent-pom.spring-kotlin.git parent-poms/parent-pom-spring-kotlin
      git clone git@github.com:AngoraSix/commons.core.git LIBRARIES/commons/commons.core
      git clone git@github.com:AngoraSix/infra.git infra                           
      git clone git@github.com:AngoraSix/front.AngoraSix.git front/AngoraSix
      git clone git@github.com:AngoraSix/front.AindaNow.git front/AindaNow
      git clone git@github.com:AngoraSix/projects.core.git projects/core         
      git clone git@github.com:AngoraSix/projects.presentations projects/presentations
      git clone git@github.com:AngoraSix/projects-management.core.git projects/mgmt/core          
      git clone git@github.com:AngoraSix/projects-management.integrations.git projects/mgmt/integrations 
      git clone git@github.com:AngoraSix/projects-management.tasks.git projects/mgmt/tasks
      git clone git@github.com:AngoraSix/projects-management.accounting.git projects/mgmt/accounting
      git clone git@github.com:AngoraSix/clubs.git clubs                       
      git clone git@github.com:AngoraSix/contributors.git contributors
      git clone git@github.com:AngoraSix/gateway.git gateway
      git clone git@github.com:AngoraSix/media.git media
      git clone git@github.com:AngoraSix/events.git notifications
      git clone git@github.com:AngoraSix/notifications.git events
      git clone git@github.com:AngoraSix/messaging.git messaginggit clone git@github.com:AngoraSix/build.parent-pom.kotlin.git parent-poms/parent-pom-kotlin         
      git clone git@github.com:AngoraSix/build.parent-pom.spring-java.git parent-poms/parent-pom-spring-java   
      git clone git@github.com:AngoraSix/build.parent-pom.spring-kotlin.git parent-poms/parent-pom-spring-kotlin
      git clone git@github.com:AngoraSix/commons.core.git LIBRARIES/commons/commons.core
      git clone git@github.com:AngoraSix/infra.git infra                           
      git clone git@github.com:AngoraSix/front.AngoraSix.git front/AngoraSix
      git clone git@github.com:AngoraSix/front.AindaNow.git front/AindaNow
      git clone git@github.com:AngoraSix/projects.core.git projects/core         
      git clone git@github.com:AngoraSix/projects.presentations projects/presentations
      git clone git@github.com:AngoraSix/projects-management.core.git projects/mgmt/core          
      git clone git@github.com:AngoraSix/projects-management.integrations.git projects/mgmt/integrations 
      git clone git@github.com:AngoraSix/projects-management.tasks.git projects/mgmt/tasks
      git clone git@github.com:AngoraSix/clubs.git clubs                       
      git clone git@github.com:AngoraSix/contributors.git contributors
      git clone git@github.com:AngoraSix/gateway.git gateway
      git clone git@github.com:AngoraSix/media.git media
      git clone git@github.com:AngoraSix/events.git notifications
      git clone git@github.com:AngoraSix/notifications.git events
      git clone git@github.com:AngoraSix/messaging.git messaging
      ```

2. *Open Development Environment:*
   - Open Visual Studio Code and load the "front" and "infra" projects into a new workspace.
   - Open IntelliJ IDEA and add the other projects *(except Media)* as modules into a new project (file->new->module from existing sources-> maven)
   - media project is usually managed in a separate workspace in vscode, as it uses Golang.

3. *Create JAR Files:* **(step probably deprecated in the future)**
   - From the root of each module, "clubs", "contributors", "projects.management.core", "projects.presentations", "projects.core", and "gateway" run the following command to build the .jar file:
     ```sh
     mvn package
     ```

4. *Add .env File:*
    - Request the .env file with the suitable setup for the local environment to other Devs
    - Add the .env file to the "infra" directory.

5. *Configure Docker-Compose:* **(step probably deprecated in the future)**
    - Comment out the "platform" line in the docker-compose.yml file if you are not using an ARM processor on your PC. 

6. *Run docker-compose-local:*
    - Execute the following commands to build and run the Docker containers:
      ```sh
      docker-compose -f docker-compose-local.yml build
      docker-compose -f docker-compose-local.yml up
      ```
      
    - Note that this process may take some time.

    - if you are running in mac or an arm64 based system you should use docker-compose-local.mac.yml file instead
    - [optional] you can try using docker-compose-local.full.yml, this will compile java packages for you but takes longer to start processes.
    - [optional] you can use docker-compose-local-linux.yml (only works for linux), this will run services directly in your host network. This will allow you to run services with docker and also in your IDE. In this case the recommended workflow is to run the services you are making changes in your IDE and run the other ones in docker, this will allow a faster development since you don't need to rebuild the docker image. Example:
      ```sh
      docker-compose -f docker-compose-local.yml up -d
      docker-compose -f docker-compose-local.yml down front.aindanow
      ```
      And in the front/AindaNow directory run the application:
      ```sh
      npm install
      npm run dev
      ```
   





:star2: All set! The project should now be up and running in your development environment. You should be able to access the web application on http://localhost:9090 .