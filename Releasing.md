# How to release updates

## Maven release

Add server auth to your `$HOME/.m2/settings.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.1.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd">
  <servers>
    <server>
      <id>ossrh</id>
      <username>$USERNAME</username>
      <password>$PASSWORD</password>
    </server>
  </servers>
</settings>
```

### Snapshot

```
mvn process-sources deploy -Pcomplete-build,release -Dmaven.deploy.skip=true
# Test local env
# Then remove deploy skip
```

### Release

TODO https://central.sonatype.org/publish/publish-maven/#performing-a-release-deployment

## Javadocs

`process-sources` first to generate delombok sources

```
mvn clean process-sources site -P complete-build
```