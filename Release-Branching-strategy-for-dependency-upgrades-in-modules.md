I have been merging dependency upgrade PRs. Probably, too happily. 

I have discussed with Alvaro how we should do it. This is my attempt to recap what I discussed with him.

Given module `bananas` in `master` branch with module version equals 3.0.3 and Micronaut Core 2.0.1 version.

Scenario A) Dependency upgrade PR in the module repository which updates `testImplementation` scope dependencies with a **minor** or **patch** version bump. If the tests pass, we can merge them. 

Scenario B) Dependency upgrade PR in the module repository which updates `implementation` or `api`  scope dependencies with a **patch** version bump. If the tests pass, we can merge them. 

Scenario C) Dependency upgrade PR which updates `implementation` or `api`  scope depencies with a **minor** version bump. If the tests pass, we should: 

- Don’t merge the `minor` bump PR yet.
- Try to fix any low hanging fruit bugs in the module’s repository. 
- Once those bugs are fixed, release a new version of the module’s repo. In the example, we release version A `3.0.4` of module A. 
- Branch of repository `bananas` `master` branch to a new branch named `3.0.x`. 
- Change module’s version in `master` `gradle.properties` set `3.1.0.BUILD-SNAPSHOT` as module version number. 
- Merge the PR which bumps dependency minor into `master`. 

Once we are ready to release a 3.1.x version of module `bananas` I think that release should not update Micronaut 2.0.x’s BOM instead it should upate Micronaut 2.1.x M’s BOM. 

That it is to say: Micronaut Core 2.1.x  can include versions of 3.1.x of module A but Micronaut core 2.0.x can include only versions of 3.0.x of the module. 

Scenario D) Dependency upgrade PR which updates `implementation` or `api` scope depencies with a **mayor** version bump. If the tests pass, we could:

- Create a branch off of module’s master for a new mayor version, 4.0.x in our example. 
- Merge the mayor dependency bump to 4.0.x branch.
- Release a new version of the plugin but don’t update Micronaut core’s BOM since there is not yet a Micronaut 3.0 branch in core repository. Micronaut BOM will only reference 4.0.x version of the module when a new mayor version of Micronaut is released. 

Is secenario D even possible with our currently build infraestructure? Can we release a new version of a module without updating Micronaut’s BOM?

Maybe it is worth it to have in Micronaut’s core the branches for the next minor and mayor branches releases. 