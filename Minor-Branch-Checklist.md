Micronaut follows semantic versioning. When working on a new feature, your [PR base branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-base-branch-of-a-pull-request) should be the next minor version of the module. 

If the minor branch does not exist, you can create it. Create a new branch from the previous one. For example, if you are working on branch `1.4.x`:

- [ ] Create `1.5.x` branching from 1.4.x
- [ ] Edit `gradle.properties`. Set `projectVersion` to `1.5.0-SNAPSHOT`. 
- [ ] Commit and push. You [could skip ci](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/skipping-workflow-runs) with a commit message such as: `ci: projectVersion=1.5.0-SNAPSHOT [ci skip]`
- [ ] Set the [default branch to the next minor branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/changing-the-default-branch). If you don't have access, ask [Graeme](https://github.com/graemerocher) or [Sergio](https://github.com/sdelamo) to do that. 