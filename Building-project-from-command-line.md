1. Clone the repo.
2. `cd` inside repo folder.
    - *Plugin for Python*
        * `cd` inside `DeepBugsPython` folder
    - *Plugin for JavaScript*
        * `cd` inside `DeepBugsJavaScript` folder
        * Gradle build script for DeepBugsJavaScript requires WebStorm to be installed. Edit the path to WebStorm in build.gradle file.
3. Run gradle wrapper with this command: `./gradlew build`. It should build the project from scratch.
4. If you want to run IDE with this plugin installed you can run `./gradlew :runIde`. Colon ensures that IDE will run only once.