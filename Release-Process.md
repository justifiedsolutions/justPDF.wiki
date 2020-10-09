1. Update pom.xml on master update maven version
1. Update README.md on master with release notes and update maven version
1. Commit and push to origin
1. Verify Travis build completes and SonarCloud finds no new issues
1. `mvn clean deploy -Prelease`
1. Approve release
   1. Login to Nexus Repository Manager
   1. Select Staging Repositories
   1. Select the release
   1. Click Release button
   1. Click Confirm button
