This checklist is for adding a new module to our automated native Graal test-suite that is executed nightly on GitLab

### Module creation

- [ ] Create a new module in https://github.com/micronaut-graal-tests
- [ ] Add a README to the main branch as follows:
    ```
    # Micronaut XXXXX #

    :warning: **The main branch is not used anymore**. Checkout branches for each specific Micronaut version: `3.5.x`...
    ```
- [ ] Create and checkout a branch that matches the current version of micronaut (ie: `3.5.x` at time of writing)
- [ ] Add the code for your app to this branch
- [ ] Add a file [`build-native-image.sh`](https://github.com/micronaut-graal-tests/micronaut-email/blob/3.6.x/build-native-image.sh) to the root of the project
- [ ] Ensure the file has execute permissions with `chmod 755 build-native-image.sh`
- [ ] Push the branch
- [ ] Create and checkout a branch for the next minor release (ie: `3.6.x` at time of writing)
- [ ] Push this branch also

### Getting the tests executed

- [ ] Clone the GitLab [`micronaut-graal-tests`](https://gitlab.com/micronaut-projects/micronaut-graal-tests) repo
- [ ] Checkout the stable branch of the current version (ie: `3.5.x-stable`)
- [ ] Add a [`build-xxxx.sh`](https://gitlab.com/micronaut-projects/micronaut-graal-tests/-/blob/3.5.x-stable/build-email.sh) script
- [ ] And a [`test-xxxx.sh`](https://gitlab.com/micronaut-projects/micronaut-graal-tests/-/blob/3.5.x-stable/test-email.sh) script
- [ ] Ensure they are both executable
- [ ] Add the app to [`.gitlab-ci.yml`](https://gitlab.com/micronaut-projects/micronaut-graal-tests/-/blob/3.5.x-stable/.gitlab-ci.yml)
- [ ] Commit the changes and push

### Updating utility scripts

- [ ] Clone the GitLab [`upgrade-micronaut-version`](https://gitlab.com/micronaut-projects/upgrade-micronaut-version) project
- [ ] Add your new module to
    - `create-new-branch.sh`
    - `upgrade-gradle-plugin-version.sh`
    - `upgrade-gradle-version.sh`
    - `upgrade-micronaut-version.sh`
    - `upgrade-shadow-plugin-version.sh`
- [ ] Push your changes
