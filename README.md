# Code Quality Pipeline: Jenkins and SonarQube

A Jenkins pipeline that analyzes a static website with SonarQube, using a scanner packaged in its own Docker image.

## Pipeline stages

1. **Clean Workspace:** start from an empty workspace.
2. **Clone Repository:** check out the `projet` branch.
3. **Build Sonar Scanner CLI:** build the scanner image from `sonar/Dockerfile`.
4. **Sonar Scan:** run the analysis and send the results to SonarQube.

## Requirements

- A Jenkins agent with Docker, and the SonarQube Scanner plugin
- A SonarQube server configured in Jenkins under the name `sonar`
- Jenkins credentials: `git` (repository access) and `sonar` (SonarQube token, stored as secret text)

Before running it, set your own SonarQube address in `SONAR_HOST_URL` (`Jenkinsfile`) and `sonar.host.url` (`sonar-project.properties`).

## Structure

```
├── Jenkinsfile                # Pipeline definition
├── sonar/Dockerfile           # Sonar Scanner CLI image
├── sonar-project.properties   # Analysis settings
└── browny-v1.0/               # Sample website that gets analyzed
```

## Credits

The sample website is the free [Browny template by ThemeSINE](https://www.themesine.com/). The work in this project is the pipeline around it.

## Author

Guy Roger Tchoffo · [Portfolio](https://tgi-tech.github.io/guytchoffo.github.io/)
