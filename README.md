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

Set your SonarQube address in Jenkins, under **Manage Jenkins > System > SonarQube servers**. The pipeline reads it from there.

## How it works

```mermaid
flowchart LR
    A[Clean workspace] --> B[Clone from GitHub]
    B --> C[Build scanner image]
    C --> D[Scan the code<br/>shared read-only]
    D --> E[SonarQube report]
```

## Run a scan without Jenkins

```bash
docker build -t sonarcli ./sonar
docker run --rm -e SONAR_HOST_URL -e SONAR_TOKEN \
  -v "$PWD:/app:ro" sonarcli \
  sonar-scanner -Dsonar.working.directory=/tmp/scannerwork
```

Set `SONAR_HOST_URL` and `SONAR_TOKEN` in your shell first.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `0 files indexed` but the build is green | The container cannot see the code. Check the `-v` option that shares the workspace. |
| `Not authorized` | The `sonar` token in Jenkins is wrong or expired. Create a new one in SonarQube. |
| The scanner cannot reach the server | `localhost` inside a container means the container itself. Use the server's network address. |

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
