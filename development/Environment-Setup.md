> **This Document is a STUB**
>
> This document may contain incomplete or false information.

## Getting Started

### Minimum Requirements

FlagWar requires only two things to be built:
- Apache Maven, for managing builds and checking code compliance
- A Java Development Kit (JDK) for Java 8+

Note, both of these _may_ be provided by your IDE. IntelliJ for example ships with Apache Maven 3, and has the option to grab from a list of available JDKs. Eclipse by comparision also provides integration for Maven via [M2Eclipse][m2e], though Maven is not bundled with the integration.

Don't have a JDK or Maven installed, and using an IDE that doesn't include either? Time to grab them! See either [Manual Setup on Windows](#Manual-Setup-on-Windows) or [use SDKMAN!](#Using-SDKMAN!).


#### Manual Setup on Windows
##### Apache Maven
<!--TODO: Needs work.-->

##### Oracle OpenJDK
<!-- -->

#### Manual Setup on Ubuntu LTS

#### Manual Setup on Enterprise Linux (RedHat / CentOS / RockyLinux)

#### Using SDKMAN!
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


### Additional Tools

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
