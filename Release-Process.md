After all changes relevant to the release are made do the following to do a release:

1. If applicable, create a blog post and have it reviewed and ready to publish
1. Merge up any prior branch if applicable in micronaut-core
2. Wait for build to pass and snapshot to be published
3. Merge up any prior branch if applicable in micronaut-starter
3. Trigger a build of micronaut-starter using the latest core snapshot to ensure the latest changes are compatible
4. Wait for the starter build to pass
5. Trigger the release of micronaut-core
6. Wait for the release to be available in maven central https://repo1.maven.org/maven2/io/micronaut/micronaut-bom/
7. Update `micronautVersion` in `gradle.properties` of starter to the release version and push
8. Wait for the build to pass
9. Trigger a release of starter
10. Wait for the release to succeed
11. Update `micronautVersion` in `gradle.properties` of starter to the next snapshot version and push
12. Wait for the build to pass
13. Update https://github.com/micronaut-projects/micronaut-guides/blob/master/version.txt and send a new PR
14. Verify https://micronaut.io/docs/ shows the latest release
15. If applicable, publish the blog post and tweet about the release
16. When releasing a minor or major version, create the new branch in both `micronaut-core` and `micronaut-starter` making sure that `projectVersion` and `micronautVersion` is correct in both cases. Then push the branches to publish the new snapshots
17. Update the Micronaut Version in the [GraalVM test projects](https://github.com/micronaut-graal-tests/) using the [scripts](https://gitlab.com/micronaut-projects/upgrade-micronaut-version/). For example, if `3.3.4` is released, the following command updates the test applications to use `3.3.5-SNAPSHOT`. `./upgrade-micronaut-version.sh 3.3.x 3.3.4 3.3.5`. Moreover, update the test projects using the scripts if Shade, Micronaut Build Plugin, or Micronaut Data have newer versions. 