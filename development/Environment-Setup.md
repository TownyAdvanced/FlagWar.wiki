> **This Document is a Work-In-Progress**
> Portions of it may be out of date with the development cycle or simply innacurate.

# Getting Started

## Minimum Requirements

Base requirements:
- [Apache Maven][maven], for managing builds, grabbing dependencies, and checking code compliance.
- A [Java Development Kit][jdk], capable of targeting Java 8. (JDK 8 & 11 recommended for LTS)
- An active internet connection, for dynamically downloading dependencies for the first time. (Data rates may apply.)

[maven]: https://maven.apache.org "Apache Maven software project management and comprehension tool."
[jdk]: https://jdk.java.net "Java Development Kit builds, from Oracle"

Note, both of these _may_ be provided by your IDE.

IntelliJ for example ships with Maven, and has the option to grab from a list of available JDKs.

<details>
  <summary>Downloading a JDK through IntelliJ</summary>

  Open `Project Structure` from the `File` menu.

  ![Step 1](/development/pictures/intellij-jdk-1.png)
    
  Navigate to `Platform Settings` / `SDKs`, select the `+` icon at the top and choose `Download JDK...`

  ![Step 2](/development/pictures/intellij-jdk-2.png)
    
  Select your Version and Vendor, then click Download

  ![Step 2](/development/pictures/intellij-jdk-3.png)

</details>

-------

Eclipse by comparision also provides integration for Maven via [M2Eclipse][m2e], though Maven is not bundled with the integration.

Don't have a JDK or Maven installed, and using an IDE that doesn't include either? Time to grab them! See either [Manual Setup](#Manual-Setup) or [use SDKMAN!](#Using-SDKMAN!).


### Manual Setup
#### Apache Maven Installation 

See the official [Maven Installation Guide](https://maven.apache.org/install.html).

#### OpenJDK Installation

Due to the different vendors available, we recommend consulting vendor-specific documentation. Vendors may provide archives (`.zip`/`.tar`/etc), installer files, or both.

- [AdoptOpenJDK (Eclipse Adoptium)](https://adoptopenjdk.net/installation.html)
- [Amazon Corretto 11](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Oracle OpenJDK](https://openjdk.java.net/install/)

### Using SDKMAN!
You might check out the [SDKMAN!][sdkman] project, which can be used to manage both. See [SDKMAN! Installation][sdk-inst] if that's the route you want to take.

For convenience's sake, the following shell commands should be all you need for a usable environment after installation.

```bash
# For specific JDK distributions, see https://sdkman.io/jdks
sdk install java

# Installs Apache Maven
sdk install maven
```
[sdk-inst]: https://sdkman.io/install "Installation - SDKMAN!"
[m2e]: https://www.eclipse.org/m2e/ "M2Eclipse"
[sdkman]: https://sdkman.io/ "SDKMAN! The Software Development Kit Manager"


## Additional Tools

The Following tools are not _strictly_ necessary, but they do provide good workflow improvements, or may help you spot mistakes early on.
- An Integrated Development Environment (IDE) such as [Eclipse][ide-eclipse] or [IntelliJ IDEA][ide-intellij]

- A Markdown (aware) editor, such as Atom Editor, Visual Studio Code, or your IDE; for writing documentation. All markdown should adhere to the [GitHub Flavored Markdown (GFM) Specification][gfm].

- An [EditorConfig][editorconfig] plugin for your IDE
    - See [here][editorconfig-included] for IDEs with built-in support
    - See [here][editorconfig-plugin] for IDEs supported via plugins

- [SpotBugs][spotbugs] - A static code analysis platform for finding bugs, dodgy code, and breaks in standard code conventions.
    - [IntelliJ Plugin][spotbugs-intellij]
    - [Eclipse Plugin][spotbugs-eclipse]
    - [Standalone GUI][spotbugs-gui]

- [SonarLint][sonarlint] - A static code analysis tool focused on code smells, with some overlap with SpotBugs. Integrates well with SonarQube for multiple-developer projects.
    - [IntelliJ Plugin][sonarlint-intellij]
    - [Eclipse Plugin][sonarlint-eclipse]

[gfm]: https://github.github.com/gfm/ "GitHub Flavored Markdown Spec"
[ide-eclipse]: https://www.eclipse.org/eclipseide/ "Eclipse IDE | The Eclipse Foundation"
[ide-intellij]: https://www.jetbrains.com/idea/ "IntelliJ IDEA: The Capable & Ergonomic IDE for JVM"
[editorconfig]: https://editorconfig.org/ "EditorConfig"
[editorconfig-included]: https://editorconfig.org/#pre-installed "EditorConfig: No Plugin Necessary"
[editorconfig-plugin]: https://editorconfig.org/#download "EditorConfig: Download a Plugin"
[spotbugs]: https://spotbugs.github.io "SpotBugs: Find bugs in Java Programs"
[spotbugs-intellij]: https://plugins.jetbrains.com/plugin/14014-spotbugs "IntelliJ SpotBugs Plugin"
[spotbugs-eclipse]: https://spotbugs.readthedocs.io/en/latest/eclipse.html "Using the SpotBugs Eclipse plugin | SpotBugs Documentation"
[spotbugs-gui]: https://spotbugs.readthedocs.io/en/latest/gui.html "Using the SpotBugs GUI | SpotBugs Documentation"
[sonarlint]: https://www.sonarlint.org "SonarLint | Fix issues before they exist"
[sonarlint-intellij]: https://www.sonarlint.org/intellij "IntelliJ Plugin | SonarLint"
[sonarlint-eclipse]: https://www.sonarlint.org/eclipse "Eclipse Plugin | SonarLint"
