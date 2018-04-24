For setup, follow the steps in http://central.sonatype.org/pages/gradle.html

Take the following steps to deploy and release Archie to version x.x.x:
* In the build.gradle file, update the version of the project
* In the README, also update the version anywhere that it is used
* Commit these two files with the message "Update version to x.x.x"
* Add a tag to this version
    * `git tag x.x.x`
    * `git push --tags`
    * `git push`
* Start a deployment
    * `./gradlew clean build uploadArchives`


After this is all done, update the version in the build.gradle file to x.x.y-snapshot and push this to Github.