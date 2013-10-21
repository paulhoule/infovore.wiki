1. Spin up Infovore A instance (attach 107.20.*.* Elastic IP address)
2. cd /infovore/infovore
3. git pull
4. git status -- make sure there are no local changes
5. mvn release:prepare
 * the release version is tyyyymmdd (where t means time, y means year, m means month,  and d means date.)  An example is t20131021.  In case you're working exceptionally hard or screwing up a lot,  multiple releases on the same day get prefixed with lower case letters,  such as t20131021a, t20131021b,  etc.
 * the release tag is the same as the version
 * future development will happen in 2.0-SNAPSHOT
6. mvn release:perform
7. rename the 'N' milestone to tyyyymmdd 
8. go to the [github releases page](https://github.com/paulhoule/infovore/releases) and write up some notes for the release,  linking to the milestone page is a must and it's a good idea to use #NN to link up some of the important changes.
9. log into [Sonatype](https://oss.sonatype.org/)
10. follow the promotion procedure described [here](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt)
 * find the staging repository
 * close the staging repository
 * wait a few minutes
 * release the staging repository
11. git push
12. mvn release:clean
13. shutdown Infovore A
13. submit the release to freecode
 