## 1. Overview
The dependency plugin provides the capability to manipulate artifacts. It can copy and/or unpack artifacts from local or remote repositories to a specified location.
## 2. Plugin Goals
The Dependency plugin has several goals:

* _dependency:analyze_ analyzes the dependencies of this project and determines which are: used and declared; used and undeclared; unused and declared.
* _dependency:analyze-dep-mgt_ analyzes your projects dependencies and lists mismatches between resolved dependencies and those listed in your dependencyManagement section.
* _dependency:analyze-only_ is the same as analyze, but is meant to be bound in a pom. It does not fork the build and execute test-compile.
* _dependency:analyze-report_ analyzes the dependencies of this project and produces a report that summarises which are: used and declared; used and undeclared; unused and declared.
* _dependency:analyze-duplicate_ analyzes the <dependencies/> and <dependencyManagement/> tags in the pom.xml and determines the duplicate declared dependencies.
* _dependency:build-classpath_ tells Maven to output the path of the dependencies from the local repository in a classpath format to be used in java -cp. The classpath file may also be attached and installed/deployed along with the main artifact.
* _dependency:copy_ takes a list of artifacts defined in the plugin configuration section and copies them to a specified location, renaming them or stripping the version if desired. This goal can resolve the artifacts from remote repositories if they don't exist in either the local repository or the reactor.
* _dependency:copy-dependencies_ takes the list of project direct dependencies and optionally transitive dependencies and copies them to a specified location, stripping the version if desired. This goal can also be run from the command line.
* _dependency:display-ancestors_ displays all ancestor POMs of the project. This may be useful in a continuous integration system where you want to know all parent poms of the project. This goal can also be run from the command line.
* _dependency:get_ resolves a single artifact, eventually transitively, from a specified remote repository.
* _dependency:go-offline_ tells Maven to resolve everything this project is dependent on (dependencies, plugins, reports) in preparation for going offline.
* _dependency:list_ alias for resolve that lists the dependencies for this project.
* _dependency:list-repositories_ displays all project dependencies and then lists the repositories used.
* _dependency:properties_ set a property for each project dependency containing the to the artifact on the file system.
* _dependency:purge-local-repository_ tells Maven to clear dependency artifact files out of the local repository, and optionally re-resolve them.
* _dependency:resolve_ tells Maven to resolve all dependencies and displays the version. JAVA 9 NOTE: will display the module name when running with Java 9.
* _dependency:resolve-plugins_ tells Maven to resolve plugins and their dependencies.
* _dependency:sources_ tells Maven to resolve all dependencies and their source attachments, and displays the version.
* _dependency:tree_ displays the dependency tree for this project.
* _dependency:unpack_ like copy but unpacks.
* _dependency:unpack-dependencies_ like copy-dependencies but unpacks.
## 3. Usage
### The dependency:copy mojo
```xml
<project>
  [...]
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>3.1.1</version>
        <executions>
          <execution>
            <id>copy</id>
            <phase>package</phase>
            <goals>
              <goal>copy</goal>
            </goals>
            <configuration>
              <artifactItems>
                <artifactItem>
                  <groupId>[ groupId ]</groupId>
                  <artifactId>[ artifactId ]</artifactId>
                  <version>[ version ]</version>
                  <type>[ packaging ]</type>
                  <classifier> [classifier - optional] </classifier>
                  <overWrite>[ true or false ]</overWrite>
                  <outputDirectory>[ output directory ]</outputDirectory>
                  <destFileName>[ filename ]</destFileName>
                </artifactItem>
              </artifactItems>
              <!-- other configurations here -->
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
  [...]
</project>
```
## 4. Examples
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <version>2.10</version>

    <configuration>
        <failOnWarning>true</failOnWarning>

        <ignoredUnusedDeclaredDependencies>
            <ignoredUnusedDeclaredDependency>commons-io:commons-io:jar:*</ignoredUnusedDeclaredDependency>
        </ignoredUnusedDeclaredDependencies>
    </configuration>

    <executions>
        <execution>
            <id>dependency-analyze</id>

            <phase>package</phase>

            <goals>
                <goal>analyze</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
## 5. Conclusion
https://maven.apache.org/plugins/maven-dependency-plugin/