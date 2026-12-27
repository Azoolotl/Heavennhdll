# Heaven & Hell: The Eternal Conflict

This repository is configured to build the uploaded Fabric mod source with Java 21 and Gradle 9.2.1.

## Add the source archive

Upload the project ZIP to the repository root with this exact filename:

`heaven-hell-milestone10.zip`

The GitHub Actions workflow then extracts the project, runs `sh test.sh`, runs `gradle build --stacktrace`, and publishes the compiled JAR as the `heavenhell-jar` artifact.

## Download the JAR

After the workflow succeeds, open **Actions → Build Heaven & Hell → latest successful run → Artifacts → heavenhell-jar**.

## Target environment

- Minecraft 1.21.11
- Fabric Loader 0.20.1
- Fabric API 0.141.3+1.21.11
- Java 21
- GeckoLib 5.4.7
