1. Checkout new branch
1. Update release version in pom.xml on `main`
1. Update `README.md` on `main` with release notes and update maven version
1. Commit and push to origin
1. Verify build completes successfully and no issues identified in SonarCloud
1. Create PR
1. Merge PR
1. Create release in GitHub with the appropriate version tag
1. Approve release (shouldn't have to do this now - verify auto release)
   1. Login to Nexus Repository Manager
   1. Select Staging Repositories
   1. Select the release
   1. Click Release button
   1. Click Confirm button
