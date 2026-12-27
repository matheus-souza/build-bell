<a id="readme-top"></a>

<!-- code-analysis-badge -->



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/matheus-souza/build-bell">
    <img src="images/logo.png" alt="Logo" width="100" height="100">
  </a>

  <h3 align="center">BuildBell</h3>

  <p align="center">
    Never miss a build again. BuildBell plays a sound when your Gradle build finishes, so you can work on something else without checking Android Studio.
    <br />
    <br />
    <a href="https://github.com/matheus-souza/build-bell/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/matheus-souza/build-bell/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
  <br />
  <img src="https://img.shields.io/badge/Android%20Studio-Dolphin%202021.3%20→%20Quail%202025.4-3DDC84?style=flat-square&logo=androidstudio&logoColor=white" alt="Supported Android Studio versions: Dolphin 2021.3 to Quail 2025.4">
  <a href="https://plugins.jetbrains.com/plugin/32401"><img src="https://img.shields.io/jetbrains/plugin/v/32401?style=flat-square&color=3DDC84&label=version" alt="Latest version on JetBrains Marketplace"></a>
  <a href="https://plugins.jetbrains.com/plugin/32401"><img src="https://img.shields.io/jetbrains/plugin/d/32401?style=flat-square&label=downloads&color=3DDC84" alt="JetBrains Plugin Downloads"></a>
  <a href="https://sonarcloud.io/summary/new_code?id=matheus-souza_build-bell"><img src="https://img.shields.io/sonar/quality_gate/matheus-souza_build-bell?server=https%3A%2F%2Fsonarcloud.io&style=flat-square&logo=sonarcloud&logoColor=white" alt="Quality Gate Status"></a>
  <a href="https://sonarcloud.io/summary/new_code?id=matheus-souza_build-bell"><img src="https://img.shields.io/sonar/coverage/matheus-souza_build-bell?server=https%3A%2F%2Fsonarcloud.io&style=flat-square&logo=sonarcloud&logoColor=white" alt="Coverage"></a>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#installation">Installation</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

| | |
|---|---|
| **Problem** | Gradle builds on large Android projects take minutes. You either watch the progress bar or switch tasks and come back too late. |
| **Solution** | An Android Studio plugin that plays one sound when the build passes and a different one when it fails. |
| **Result** | Published on the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/32401) with 90+ downloads. Works from Android Studio Dolphin (2021.3) to the current release. |

How it is built and maintained:

- **Kotlin** on the IntelliJ Platform, listening to Gradle build events.
- **Version watch:** a weekly GitHub Actions job detects new Android Studio releases and opens a pull request that updates the supported range.
- **Releases:** semantic-release publishes each version to the Marketplace from conventional commits, with an EAP channel for pre-releases.
- **Quality:** SonarCloud quality gate and test coverage on every pull request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

[![Kotlin][kotlin-shield]][kotlin-url]
[![Gradle][gradle-shield]][gradle-url]
[![IntelliJ Platform][intellij-shield]][intellij-url]
[![Android Studio][androidstudio-shield]][androidstudio-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- INSTALLATION -->
## Installation

**Via Android Studio Plugin Marketplace (recommended):**

<a href="https://plugins.jetbrains.com/plugin/32401">
  <img alt="Install on JetBrains Marketplace" src="https://img.shields.io/badge/Install%20on-JetBrains%20Marketplace-000000?style=for-the-badge&logo=jetbrains&logoColor=white">
</a>

1. Open Android Studio
2. Go to **Settings → Plugins**
3. Search for **BuildBell**
4. Click **Install** and restart the IDE

**Manual installation:**

1. Download the latest `.zip` from the [Releases](https://github.com/matheus-souza/build-bell/releases) page
2. In Android Studio, go to **Settings → Plugins → ⚙️ → Install Plugin from Disk**
3. Select the downloaded file and restart the IDE

> Make sure your speakers or headphones are connected and the volume is adjusted accordingly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

Check the [Roadmap](ROADMAP.md) to see what's planned. Contributions are welcome and greatly appreciated.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- LICENSE -->
## License

Distributed under the Apache License 2.0. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Matheus Souza - [matheuhsouza.com.br](https://matheuhsouza.com.br) - mh.matheussouza@gmail.com

Project Link: [https://github.com/matheus-souza/build-bell](https://github.com/matheus-souza/build-bell)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [BuildFinishNotifier](https://github.com/WonJoongLee/BuildFinishNotifier) by WonJoongLee — the original project this plugin is based on, licensed under Apache 2.0.
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) by othneildrew

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
[kotlin-shield]: https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white
[kotlin-url]: https://kotlinlang.org
[gradle-shield]: https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white
[gradle-url]: https://gradle.org
[intellij-shield]: https://img.shields.io/badge/IntelliJ%20Platform-000000?style=for-the-badge&logo=intellijidea&logoColor=white
[intellij-url]: https://plugins.jetbrains.com/docs/intellij/welcome.html
[androidstudio-shield]: https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white
[androidstudio-url]: https://developer.android.com/studio
