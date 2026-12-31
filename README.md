# Maven repository

A static Maven repository hosted on GitHub. Artifacts live at the root of this
repo in the standard Maven layout, which `mvn deploy` creates:

```
com/example/my-lib/
├── maven-metadata.xml
└── 1.0.0/
    ├── my-lib-1.0.0.jar
    └── my-lib-1.0.0.pom
```

Checksum files (`.md5`, `.sha1`) sit next to each file.

## Using it

| Hosting | URL |
| --- | --- |
| GitHub Pages | `https://marcin-chwedczuk.github.io/maven/` |
| Plain repo | `https://raw.githubusercontent.com/marcin-chwedczuk/maven/main/` |

For GitHub Pages, first enable it under Settings > Pages: deploy from a
branch, `main`, `/ (root)`.

Maven:

```xml
<repositories>
  <repository>
    <id>my-repo</id>
    <url>https://marcin-chwedczuk.github.io/maven/</url>
    <snapshots><enabled>false</enabled></snapshots>
  </repository>
</repositories>
```

Gradle (Kotlin DSL):

```kotlin
repositories {
    mavenCentral()
    maven("https://marcin-chwedczuk.github.io/maven/")
}
```

## Publishing

1. Update this clone, so that `maven-metadata.xml` is current:

   ```sh
   git pull
   ```

2. From the library's project, deploy into this clone:

   ```sh
   mvn deploy -DaltDeploymentRepository=my-repo::file:///path/to/this/clone
   ```

   maven-deploy-plugin 2.x needs `my-repo::default::file:///...` instead.

3. Back in this clone, commit and push:

   ```sh
   git add .
   git commit -m "Publish my-lib 1.0.0"
   git push
   ```

## Rules

- Never change or overwrite a released version; publish a new one.
- Release versions only: `-SNAPSHOT` directories are ignored by Git.
- GitHub rejects files over 100 MB.
