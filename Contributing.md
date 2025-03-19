# Repo Management
To contribute to the project follow this steps:

1. Clone the repo
```sh
git clone https://github.com/AngoraSix/repository.git
cd repository
```
2. Create a new branch
    * the branch name should be Trello-<trello code>_<name> where trello_code is the code of the ticket for this task in Trello
```sh
git checkout -b Trello-{trello_code}_{name}
```
3. Develop the feature
4. Commit changes
    * add a descriptive message, Trello-<trello code> <message>
```sh
git commit -m "Trello-{trello_code}: Your descriptive commit message"
```
5. For spring projects, run `mvn clean && mvn verify` to check for a successful build. It's recommended to install ktlint to autoformat the project with `ktlint --format` (see [ktlint](https://pinterest.github.io/ktlint/latest/install/cli/#download-and-verification)).
6. Push changes
7. Create pull request
    * Go to the original repository on GitHub.
    * Click on "New Pull Request."
    * Select your branch in the "Compare" dropdown.
    * Ensure the base branch is the appropriate one (e.g., main).
    * Provide a clear title and description for your pull request.

# Workflow
For working locally with docker containers, you can try the following workflow:
- start services in docker containers
- develop your feature
- compile the package if necessary (mvn package)
- stop container of the edited service
- build stopped container
- start it again
- try feature
- remember to test your code

