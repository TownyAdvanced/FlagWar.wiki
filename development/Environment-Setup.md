# Setting up your environment for development

This page covers installing necessary software packages for
building FlagWar from source, either for testing or development.
It also covers some additional tools to make development a little easier.

## Contents
- [Minimum Requirements](#Minimum-Requirements)
  - [Using _SDKMAN!_](#Using-SDKMAN!) (Recommended)
  - [Traditonal Package Managers](#Traditional-Package-Managers)
    - [Linux](#Linux-Packages)
    - [Windows](#Microsoft-Windows)
    - [macOS](#Apple-macOS)
  - [Manual Setup](#Manual-Setup)

- [Additional Tools](#Additional-Tools)

## Minimum Requirements

The following software is required to clone and build FlagWar. An active internet connection is also required for
grabbing build dependencies and fetching changes from version control.

- [Apache Maven 3][maven], our current build tool of choice.
- A [Java Development Kit][jdk] for Java 16, or greater.
  - Viable distributions: Adoptium (formerly AdoptOpenJDK), Amazon Corretto, Microsoft OpenJDK, Oracle OpenJDK
  - Minecraft-Native Java: Microsoft OpenJDK 16 (MC 1.17+), Oracle Java SE 1.8 (MC < 1.16.5)
- The [Git version control software](https://git-scm.com/downloads)

See [Aditional Tools](#Additional-Tools) for more software recommendations.

[maven]: https://maven.apache.org "Apache Maven software project management and comprehension tool."
[jdk]: https://jdk.java.net "Java Development Kit builds, from Oracle"

Note that both Maven and a JDK _may_ be provided, or be retrievable, by your IDE. Check your documentation, or use a
search engine to find out.

Don't have a JDK or Maven installed, and using an IDE that doesn't include either? Time to grab them!

### Using SDKMAN!

We recommend using [SDKMAN!][sdkman], a 3rd-party package manager, for aquiring development-related software.
It runs on most Unix-like environments, such as Linux, FreeBSD, Solaris, and macOS. It even runs on Cygwin, and WSL2.

It can be used to manage both your Java and Maven installations, as well as other development tools.
See [SDKMAN! Installation][sdk-inst] to install it on your system.

For convenience's sake, the following shell commands should be all you need for a usable environment after SKDMAN!'s
installation. You will still need to download `git` manually or through a traditional package manager.

```bash
# Show available Java distributions
sdk list java 

# Install a specific Java distribution (examples, may be out of date)
sdk install java 16.0.1.hs-adpt   ## Installs Adoptium/AdoptOpenJDK 16 for the HotSpot VM
sdk install java 16.0.1.9.1-amzn  ## Installs Amazon's Corretto 16
sdk install java 16.0.1.9.1-ms    ## Installs Microsoft's OpenJDK build (Minecraft-native)
sdk install java 16.0.1-open      ## Installs Oracle OpenJDK 16 from Java.net

# You can install multiple java distributions. To switch to a specific one for your environment, use...
sdk java use [version]            ## Useful for switching between vendors and/or versions


# Installs Apache Maven
sdk install maven 3.8.1
```

> Note! Do not use the `alternatives` maven profile if using any _SDKMAN!_ retrieved distributions.
> It's not necessary, and can break the `javadoc` profile.

[sdk-inst]: https://sdkman.io/install "Installation - SDKMAN!"
[m2e]: https://www.eclipse.org/m2e/ "M2Eclipse"
[sdkman]: https://sdkman.io/ "SDKMAN! The Software Development Kit Manager"


### Traditional Package Managers

Don't want to use _SDKMAN!_? The traditional package managers work just as well.

Traditional package managers are great for grabbing things, and keeping them up-to-date (usually).

They are also somewhat of a newer concept for Windows, and macOS doesn't have a native package manager aside from the
AppStore. (As far as I know, anyways.)

#### Linux Packages

- Snapcraft (Snap Packages)
  - OpenJDK: https://snapcraft.io/openjdk
  - Maven: Unavailable, find different source
  
- Arch
  - Use `sudo pacman -S {package}`, or build from the Arch User Repository (AUR)
  - Java: See the Arch Wiki [Java](https://wiki.archlinux.org/title/Java) page
  - Maven: `maven`
  
- Debian (Sid), Ubuntu 20.04 / 21.04, or derivative of either
  - Use `sudo apt install {package}`
  - Java: `openjdk-16-jdk` or `openjdk-16-headless`
  - Maven: `maven`
  
- Fedora, Fedora EPEL (RedHat, CentOS)
  - Use `sudo dnf install {package}`
  - Java: `java-latest-openjdk-devel`
  - maven: `maven`
  
- OpenSUSE Tumbleweed 
  - Use `sudo zypper install {package}`
  - Java: `java-16-openjdk` (Not available on OpenSUSE Leap 15.3)
  - maven: `maven`
  
#### Microsoft Windows

- Windows Package Manager (winget) - Official package manager for Windows 10
  - Use `winget install {package}` (as administrator?)
  - Java: `Microsoft.OpenJDK.16`
  - Maven: N/A - Install manually or with Chocolatey
  
- Chocolatey - An unofficial community-made package manager for Windows
  - Use `choco install {package}`
  - Java: `openjdk`, `adoptopenjdk16`, `zulu16`
  - maven: `maven`
  
#### Apple macOS

- Homebrew - Unofficial community-made package manager for macOS and Linux.
  - Use `brew install {package}@{ver}`
  - Java: `openjdk@16`
  - Maven: `maven@3.8`
  
### Manual Setup

Sometimes, you can't find the package you were looking for. Or you may not have access to a package repository. In these
cases, installing manually may be required. Please remember to consult the documentation when installing manually.

#### Apache Maven Installation 

See the official [Maven Installation Guide](https://maven.apache.org/install.html).

#### OpenJDK Installation

Due to the different vendors available, we recommend consulting vendor-specific documentation.
Vendors may provide archives (`.zip`/`.tar`/etc), installer files, or both.

- [Eclipse Adoptium (formerly AdoptOpenJDK)](https://adoptium.net/?variant=openjdk16&jvmVariant=hotspot)
- [Amazon Corretto 16](https://docs.aws.amazon.com/corretto/latest/corretto-16-ug/what-is-corretto-16.html)
- [Microsoft OpenJDK](https://www.microsoft.com/openjdk)
- [Oracle OpenJDK (Java.net)](https://openjdk.java.net/install/)



## Additional Tools

The following tools are not _strictly_ necessary, but they do provide good workflow improvements, or may help you spot
mistakes early on.
- An Integrated Development Environment (IDE) such as [Eclipse][ide-eclipse] or [IntelliJ IDEA][ide-intellij]

- A Markdown-capable editor, such as GitHub's Atom Editor or Microsoft's Visual Studio Code for writing documentation.
  - All markdown should adhere to the [GitHub Flavored Markdown (GFM) Specification][gfm].
  
- A [Checkstyle][checkstyle] plugin for your IDE
  - Bad checkstyle compliance results in failed builds.

- An [EditorConfig][editorconfig] plugin for your IDE
  - See [here][editorconfig-included] for IDEs with built-in support
  - See [here][editorconfig-plugin] for IDEs supported via plugins

- [SpotBugs][spotbugs] (or FindBugs), standalone or plugin.
  - A static code analysis platform for finding bugs, dodgy code, and breaks in standard code conventions.
  - [IntelliJ Plugin][spotbugs-intellij]
  - [Eclipse Plugin][spotbugs-eclipse]
  - [Standalone GUI][spotbugs-gui]

- [SonarLint][sonarlint]; Static code analysis tool focused on code smells.
  - [IntelliJ Plugin][sonarlint-intellij]
  - [Eclipse Plugin][sonarlint-eclipse]

[checkstyle]: https://checkstyle.sourceforge.io/ "Checkstyle Homepage"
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
