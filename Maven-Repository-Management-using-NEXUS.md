[Sonatype NEXUS](https://blog.sonatype.com/) is the pack, as well as a commercial version of NEXUS, version as well as commercial version of NEXUS is available. However its OSS version also has adequate functionalities.

### Why NEXUS?
When there is only one developer, a central repository on the internet and a local repository on a developer’s machine can be developed using Maven.

However, when a Java application is to be divided into multiple sub-projects and development is to be carried out in a team, library dependency resolution becomes complex; hence this dependency resolution needs to be automated. For this, availability of package repository server is essential.

The following package repositories are required in Java application development project.

* **Proxy repository** creates proxy to access external repository server including the central repository
* **3rd party repository** for distributing the artifacts provided by others within the organization that are not available in the repository on internet
* **Private repository** for storing the artifacts developed within the project
* **Group repository** for consolidating access to artifacts of different multiple repositories into a single repository URL

In case of NEXUS, operations of such multiple repositories can be easily managed.
### Install and Start-up
The machine on which NEXUS is to be installed should satisfy the following conditions.

* JRE6 or later should be installed
* Http access to the Central repository (URL starting with http://repo1.maven.org/) is enabled

The installation procedure is as follows:

Download NEXUS OSS and deploy archive.
* Start NEXUS by executing bin/nexus or bin/nexus.bat.
* Access http://[IP or FQDN]:8081/nexus/ and check whether welcome screen of NEXUS is displayed.
* Some repositories are provided by default. Except for a few cases, they are used as is for development. Repository list is displayed on clicking Repositories on the menu on the left side of screen.

http://terasolunaorg.github.io/guideline/5.3.1.RELEASE/en/Appendix/Nexus.html