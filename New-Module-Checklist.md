- [ ] Use [Project template](https://github.com/micronaut-projects/micronaut-project-template) to create a new repository.
- [ ] Prefix the repository with `micronaut-`.  
- [ ] Add the [project to file sync](https://github.com/micronaut-projects/micronaut-project-template/blob/master/.github/workflows/files-sync.yml#L14) without the `micronaut-` prefix. 
- [ ] Add the module to [management](https://github.com/micronaut-projects/management/blob/master/repos.auto.tfvars) repository. 
- [ ] Request a [Sonar Cloud](https://sonarcloud.io/organizations/micronaut-projects) admin to add the new project.
- [ ] Disable Automatic Analysis in the project administration in Sonar Cloud
![Disable Automatic Analysis in the project administration in Sonar Cloud](https://user-images.githubusercontent.com/864788/163421196-2b692f60-2122-43e3-9509-cd53c6d6f455.png)
- [ ] Add module to https://github.com/micronaut-projects/micronaut-docs-index/blob/main/modules.yml