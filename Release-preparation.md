> Parts of the information below may be **outdated**.

Notes on how to prepare a release:

* check out the version that should be the new release on a new local branch named `releases-YYYY-MM-x.y.z`
* run `mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion="x.y.z.vyyyymmdd"`
* check archiveArtifacts folder in JenkinsFile, need to be `updatesite` (p2) and `klighd` (m2) for releases (`klighd-snapshots` (m2) for nightly), see https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/Jenkinsfile#L54-L63,
depends on distribution repo definition in root pom, see https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/pom.xml#L113-L122
* make sure that target platform versions and referenced p2 update sites are in sync, like
https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/build/de.cau.cs.kieler.klighd.targetplatform/de.cau.cs.kieler.klighd.targetplatform.target#L23
and
https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/build/de.cau.cs.kieler.klighd.repository/category.xml#L56-L62
and
https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/build/de.cau.cs.kieler.klighd.repository/pom.xml#L47-L61
* check version numbers in property definitions of '...klighd.repository/pom.xml', see
https://github.com/kieler/KLighD/blob/release-2020-03-1.1.0/build/de.cau.cs.kieler.klighd.repository/pom.xml#L62-L67
* run a local `mvn clean deploy` build, maybe with `-Dmaven.test.skip=true` in the first place
  * keep in mind that KLighD build is a Tycho build and most of the tests are Tycho Surefire tests that are _not_ run by `mvn test` or `mvn package`, but only with `mvn verify`, `mvn install`, or `mvn deploy`
* push the release branch to GitHub
   (make sure as far as possible to not run any other branch build in parallel, will harm the UI tests)

* let Jenkins build again and download _workspace_ -> `build/de.cau.cs.kieler.klighd.repository/target/de.cau.cs.kieler.klighd.repository-....zip`, alternative use locally build artifacts

* if all tests are fine, create and push tag named like `release-YYYY-MM-x.y.z`
* checkout the branch `gh-pages` into a separate repository clone via
`git clone --single-branch --branch gh-pages git@github.com:kieler/KLighD.git <nameOfRepoClone>`

* create folder `v...` and copy p2 artifacts in there, see previous release artifacts for reference
* add release folder to `compositeContent.xml` and `compositeArtifacts.xml`, increase value `size` of children, update timestamp e.g. by means of https://www.epochconverter.com/
* stage, commit, and push changes, check https://github.com/kieler/KLighD/deployments for the successful deployment
* to be completed here: how to deploy m2 artifacts into compound m2 repo in `./repo/`
  * download archived artifacts of `./klighd/` (m2) from Jenkins or use locally built artifacts (be consistent with the p2 artifacts)
  * ...
  * make sure to avoid any dependency on `edu.umd.cs.piccolo@...-SNAPSHOT`, instead have the required (release) version contained
  * make sure the root pom doesn't reference any snapshot repos (esp. on Jenkins)

* on https://github.com/kieler/KLighD/releases create a release via `Draft a new release`
  * provide name and add a link to the `gh-pages`-based online p2 repository
  * upload zipped p2 update site named as `KLighD-vx.y.z.zip` containing the same artifacts pushed to `gh-pages`, taken e.g. from Jenkins release branch build -> _workspace_ -> `build/de.cau.cs.kieler.klighd.repository/target/de.cau.cs.kieler.klighd.repository-....zip` 
  * add some release notes
* after the sucessfull release, on the master run `mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion="x.y.z+1.qualifier"` and push that to origin.