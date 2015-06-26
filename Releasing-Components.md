## Releasing Components to Maven Central

Follow this guide if you would like to release components to [Maven Central](http://search.maven.org/).

### Registering with Sonatype

Sonatype is intermediate repository and 3rd party on which releases are staged and eventually picked up from maven central.

1. [Sign up for an account](https://issues.sonatype.org/secure/Signup!default.jspa)
2.  Contact an existing team member (@dpwspoon) asking them to give your account permissions to release under the "org.kaazing" groupId.

### Setting up your local environment
  
Enable code signing on your local system as documented on [Sonatype](http://central.sonatype.org/pages/apache-maven.html#gpg-signed-components).  Specifically this involves:  

 * [Installing GPG](https://www.gnupg.org/download): Mac OSX users should use the **MacGPG** installer from `gpgtools` project instead of `GnuPG` installer.
 * [Generating and Distributing Public Key](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
   - Generate a Key Pair: `gpg --gen-key`
   - List Your Public-Key: `gpg2 --list-keys`
   - Distribute Your Public-Key: `gpg2 --keyserver hkp://pool.sks-keyservers.net --send-keys <key>`
 * Configuring GPG in Maven's settings.xml as shown below.
```
<profile>
    <id>ossrh</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>super_secret_password</gpg.passphrase>
    </properties>
</profile>
```
0. Add [osshr as a server](http://central.sonatype.org/pages/apache-maven.html#distribution-management-and-authentication) in your settings.xml.  An example is below
```
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>your-sonatype-id</username>
      <password>your-sonatype-pwd</password>
    </server>
  </servers>
</settings>
```

Note: See [encrypting passwords in settings.xml](https://maven.apache.org/guides/mini/guide-encryption.html)

### Performing a release

Kaazing uses gitflow for its version control and branching model.  To perform a release install the latest version of the [gitflow plugin](https://github.com/petervanderdoes/gitflow).

#### Performing a release from develop
The following lists and describes the steps of releasing a component "widget" with version "1.0"


Checkout locally and get relevant branches
```
git clone https://github.com/kaazing/widget;
cd widget;
git checkout master; git checkout develop;
```

Initialize git settings
```
git flow init -d
```

Start release process
```
git flow release start 1.0
```

Set version number
```
mvn versions:set -DgenerateBackupPoms=false -DnewVersion=1.0
git commit -a -m "Prepare release 1.0"
# no merge version number commit to develop
git checkout develop
git merge -s ours release/1.0
git commit
```

For long lived release branches that are not going to be released to maven central ASAP do the following
```
git push origin develop
git checkout release/1.0
git push origin release/1.0
```

Perform a release to staging repository
```
git checkout release/1.0
mvn clean deploy -U -Prelease
```

Note, if the release fails you are more than welcome to make fixes on the release branch! Those changes will get merged back to develop when closing the release.  Then simply rerun the command.

At this point there will be a staged repo in the [sonatype staging repository](https://oss.sonatype.org/#view-repositories). Please note that credentials are required to login and see the staging repositories.  Please confirm that the staging repository contains what is desired, if it does click the "release" button on the repo.  If not, click "drop". <strong> Note: Clicking the "Release" button for the sonatype repo is a one time thing and as soon as it is done the release branch must be closed!<strong>.
  
Here are the steps to release the staged repo:

0. Login to [sonatype](https://oss.sonatype.org/#view-repositories) using your credentials.
0. Click on **Staging Repositories** tab.
0. Select the checkbox for the appropriate repo that you would like to release.
0. Click the **Release** button.

Here are the steps to close the release branch:

```
git push origin release/1.0
git flow release finish -p 1.0
```


#### Performing a hotfix release
```
TODO
```