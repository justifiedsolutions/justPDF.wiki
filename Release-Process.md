1. Checkout new branch
1. Update release version in `pom.xml`

        mvn versions:set -DnewVersion=1.2.6
        mvn versions:commit

1. Update `README.md` with release notes
1. Commit and push to origin
1. Verify build completes successfully and no issues identified in SonarCloud
1. Create PR
1. Merge PR
1. Create release in GitHub with the appropriate version tag
