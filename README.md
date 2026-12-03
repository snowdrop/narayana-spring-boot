[![Version](https://img.shields.io/maven-central/v/dev.snowdrop/narayana-spring-boot-parent?logo=apache-maven&style=for-the-badge)](https://central.sonatype.com/artifact/dev.snowdrop/narayana-spring-boot-parent/versions)
[![GitHub Actions Status](<https://img.shields.io/github/actions/workflow/status/snowdrop/narayana-spring-boot/build.yml?branch=main&logo=GitHub&style=for-the-badge>)](https://github.com/snowdrop/narayana-spring-boot/actions/workflows/build.yml)
[![License](https://img.shields.io/github/license/snowdrop/narayana-spring-boot?style=for-the-badge&logo=apache)](https://www.apache.org/licenses/LICENSE-2.0)

# Narayana Spring Boot

Narayana is a popular open source JTA transaction manager implementation supported by Red Hat.
You can use the `narayana-spring-boot-starter` starter to add the appropriate Narayana dependencies to your project.
Spring Boot automatically configures Narayana and post-processes your beans to ensure that startup and shutdown ordering
is correct.

```xml
<dependency>
    <groupId>dev.snowdrop</groupId>
    <artifactId>narayana-spring-boot-starter</artifactId>
    <version>RELEASE</version>
</dependency>
```

By default, Narayana transaction logs are written to a `transaction-logs` directory in your application home directory
(the directory in which your application jar file resides). You can customize the location of this directory by setting
a `narayana.log-dir` property in your application.yaml file. Properties starting with `narayana` can also be used
to customize the Narayana configuration. See the
[NarayanaProperties](narayana-spring-boot-core/src/main/java/dev/snowdrop/boot/narayana/core/properties/NarayanaProperties.java)
Javadoc for complete details.

> Only a limited number of Narayana configuration options are exposed via `application.yaml`. For a more complex
configuration you can provide a `jbossts-properties.xml` file. To get more details, please, consult
Narayana project [documentation](http://narayana.io/docs/project/index.html).

> To ensure that multiple transaction managers can safely coordinate the same resource managers, each Narayana instance
must be configured with a unique ID. By default, this ID is set to 1. To ensure uniqueness in production, you should
configure the `narayana.node-identifier` property with a different value for each instance of your application. This value
must not exceed a length of 28 bytes. To ensure that the value is shortened to a valid length by hashing with SHA-224 and encoding
with base64, configure `narayana.shorten-node-identifier-if-necessary` property to true. Be aware, this may result in duplicate
strings which break the uniqueness that is mandatory for safe transaction usage!

# Batch application

If you are running your Spring Boot application as a batch program, you'll have to explicitly call exit (`SIGTERM`) on your application to proper shutdown.
This is needed because of Narayana is running periodic recovery in a non-daemon background thread.

This could be achieved with the following code example:
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.exit(SpringApplication.run(Application.class, args));
    }
}
```

# Using databases

By default, [Narayana Transactional driver](https://www.narayana.io/docs/api/com/arjuna/ats/jdbc/TransactionalDriver.html)
is used to enlist a relational database to a JTA transaction which provides a basic `javax.transaction.xa.XAResource`
enlistment and recovery as well as a simple pooling mechanism which is disabled as default. See
[TransactionalDriverProperties](narayana-spring-boot-core/src/main/java/dev/snowdrop/boot/narayana/core/properties/TransactionalDriverProperties.java)
for more details.

> Be aware that Narayana Transactional driver automatically set transaction isolation level to `java.sql.Connection.TRANSACTION_SERIALIZABLE`,
which might change default behaviour of the used database system!
For example, [Oracle Database](narayana-spring-boot-starter-it/src/test/resources/oracle-initscript.sql)

## Add pooling

If you need a more sophisticated connection management, we advise you to use [agroal-spring-boot-starter](https://agroal.github.io)
which provides connection pooling and many other features. To enable Agroal add the following dependency to your application configuration:
```xml
<dependency>
    <groupId>io.agroal</groupId>
    <artifactId>agroal-spring-boot-starter</artifactId>
    <version>3.x.x</version>
</dependency>
```

All Agroal configuration properties described in its [documentation](https://agroal.github.io/docs.html)

## Examples

For common database management systems, there are unit tests implemented with [testcontainers](https://testcontainers.com/)
to demonstrate the usage and the basic default configuration of `narayana-spring-boot-starter` in two use cases with
single `java.sql.Connection` (`<xxx>GenericRecoveryIT`) and pooled `java.sql.Connection` (`<xxx>PooledRecoveryIT`) managed
`java.sql.DataSource`.

Have a look at the following
[test cases](narayana-spring-boot-starter-it/src/test/java/dev/snowdrop/boot/narayana/testcontainers) for details.

# Using messaging brokers

This Narayana starter supports two ways to enlist a messaging broker to a JTA transaction: plain connection
factory and MessagingHub pooled connection factory.

By default, [Narayana Connection Proxy](https://www.narayana.io/docs/api/org/jboss/narayana/jta/jms/ConnectionFactoryProxy.html)
around the JMS connection factory is used which provides a basic XAResource enlistment and recovery.

## Add pooling

If you need a more sophisticated connection management, you can enable MessagingHub support which provides connection pooling
and many other features. To enable MessagingHub add the following dependency and property to you application configuration:
```xml
<dependency>
    <groupId>org.messaginghub</groupId>
    <artifactId>pooled-jms</artifactId>
</dependency>
```
```yaml
narayana.messaginghub.enabled: true
```

All MessagingHub configuration properties described in its [documentation](https://github.com/messaginghub/pooled-jms/blob/main/pooled-jms-docs/Configuration.md)
are mapped with a prefix `narayana.messaginghub`. So for example if you'd like to set a max connections pool size to 10,
you could do that by adding this entry to your application configuration:
```yaml
narayana.messaginghub.maxConnections: 10
```

# Release Process

This repository uses an automated two-step process for releasing artifacts to Maven Central.

## Step 1: Prepare the Release Version

Before creating a GitHub Release, you need to manually prepare the release version via a Pull Request:

1. **Create a branch** for the version update:
   ```bash
   git checkout -b prepare-release-X.Y.Z
   ```

2. **Update the version in all `pom.xml` files** (the root and every module):
   - Change from `X.Y.Z-SNAPSHOT` to `X.Y.Z` (remove the `-SNAPSHOT` suffix)
   - Example: `1.2.3-SNAPSHOT` → `1.2.3`
   ```bash
   ./mvnw versions:set -DnewVersion=X.Y.Z -DgenerateBackupPoms=false
   ```

3. **Commit, push, and open a PR**:
   ```bash
   git commit -am "prepare release X.Y.Z"
   git push origin prepare-release-X.Y.Z
   ```
   Open a Pull Request targeting `main` and ask for review. Once CI passes it can be merged.

## Step 2: Create a GitHub Release

1. Go to the [Releases section](../../releases) in GitHub.
2. Click **"Draft a new release"**.
3. In the **Tag version** field, enter the release version (e.g., `1.2.3`, without a `v` prefix).
   - ⚠️ **Important**: The tag must match the version in `pom.xml`.
   - Make sure the **Target** branch is the one where the prepare-release PR was merged (`main` by default).
   - Make sure the prepare-release PR **is merged** before publishing the release.
4. Fill in the **Release title** and **description**.
5. Click **"Publish release"**.

## What Happens Next?

### Automated Step 1: Publish to Maven Central

The `Publish package to the Maven Central Repository` is triggered. This workflow will automatically:
- Checkout the code at the release tag
- Verify that the `pom.xml` version matches the release tag
- Verify that the version is not a `-SNAPSHOT`
- Publish the release to Maven Central

### Automated Step 2: Bump to Next SNAPSHOT Version

Once the GitHub Release is published, the `Version Bump to Next SNAPSHOT` workflow is triggered. This workflow will automatically:
- Calculate the next patch `-SNAPSHOT` version from the version on `main` (e.g., `1.2.4-SNAPSHOT`)
- Create a new branch called `bump-version-X.Y.Z-SNAPSHOT`
- Update the `pom.xml` with the new version
- Open a Pull Request with the version bump

## Step 3: Merge the Version Bump PR

1. Review the automatically created Pull Request.
2. If everything looks correct, **merge the PR**.
3. Your `main` branch will now be at the next `-SNAPSHOT` version, ready for development.

## Complete Flow Diagram

```
1. Manual: Create branch, update pom.xml (1.2.3-SNAPSHOT → 1.2.3)
   ↓
2. Manual: Open PR, review, and merge to main
   ↓
3. Manual: Create GitHub Release with tag 1.2.3
   ↓
4. Automated: Publish workflow verifies and publishes 1.2.3 to Maven Central
   ↓
5. Automated: Bump-version workflow (triggered by the release event) creates PR for 1.2.4-SNAPSHOT
   ↓
6. Manual: Review and merge the PR
   ↓
7. Done: main branch is now at 1.2.4-SNAPSHOT
```

## Important Notes

- ⚠️ The tag created in the GitHub release **must match** the version in `pom.xml` (e.g., tag `1.2.3` for version `1.2.3`). Existing tags use no `v` prefix; the publish workflow strips a leading `v` before comparing, but keep tags consistent.
- ⚠️ The version in `pom.xml` must **not** contain `-SNAPSHOT` when creating the release.
- ✅ The publish workflow includes safety checks to prevent publishing incorrect versions.
- ✅ The version bump workflow is triggered directly by the release event (not chained to the publish workflow).
- 🔧 Both workflows can also be triggered manually via `workflow_dispatch` if needed.


## Minor Versions and Maintenance Branches

The project version follows the Spring Boot minor version (e.g., `4.1.x` is built against Spring Boot 4.1).
The bump-version workflow only increments the patch version, so moving to a new minor version is done manually,
usually in the same PR that upgrades Spring Boot (e.g., `4.1.2-SNAPSHOT` → `4.2.0-SNAPSHOT`).

Once `main` has moved to a new minor version, a patch release of the previous line must be done from a
maintenance branch:

1. Create the maintenance branch from the last commit of the previous line, if it does not exist yet:
   ```bash
   git checkout -b 4.1.x <last-commit-of-the-4.1-line>
   git push origin 4.1.x
   ```
2. Prepare the release as in Step 1, but open the PR against the maintenance branch.
   - ⚠️ The CI workflow only runs for pull requests targeting `main`. For other branches, check the CI run triggered by the push of the PR branch.
3. Create the GitHub Release as in Step 2, selecting the maintenance branch as **Target**.
4. The bump-version workflow always works on `main`, so it opens a PR with a wrong version
   (e.g., `4.2.1-SNAPSHOT` while `main` is still at `4.2.0-SNAPSHOT`). **Close that PR without merging.**
5. If needed, bump the maintenance branch to the next `-SNAPSHOT` version manually.

## Snapshot & debug release job (Post-Sonatype Migration)

This workflow is designed to release a snapshot on Maven Central and to validate under the hood that signing an artifact is working
It helps verify that critical aspects of the release process—such as Maven settings, credentials, GPG key import and usage, and artifact signing—are functioning correctly.

⚠️ Note: This workflow is not intended for production releases.
It is triggered manually via workflow_dispatch and can be reused for debugging or validation before running a full release.

Key steps in this job:

- Sets up the JDK and configures settings.xml to authenticate with Maven Central.
- Verifies that the GPG key has been correctly imported by signing a dummy file.
- Executes a mvn deploy using the release profile and GPG signing.
- Validates that the generated artifacts are properly signed.

