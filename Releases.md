Steps to upload artefact:

If your version is a release version (does not end in -SNAPSHOT) and with this setup in place, you can run a deployment to OSSRH and an automated release to the Central Repository with the usual:

```
mvn clean deploy
```

With the property autoReleaseAfterClose set to false you can manually inspect the staging repository in Nexus and trigger a release of the staging repository later with

```
mvn nexus-staging:release
```

If you find something went wrong you can drop the staging repository with

```
mvn nexus-staging:drop
```

Please read Build Promotion with the Nexus Staging Suite in the book Repository Management with Nexus for more information about the Nexus Staging Maven Plugin.


References:

http://central.sonatype.org/pages/apache-maven.html
http://central.sonatype.org/pages/ossrh-guide.html
http://central.sonatype.org/pages/requirements.html
http://central.sonatype.org/pages/working-with-pgp-signatures.html
http://central.sonatype.org/pages/choosing-your-coordinates.html
