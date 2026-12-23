# Small Linux image. The scanner download includes its own Java.
FROM debian:12-slim

ENV SONAR_SCANNER_VERSION=7.3.0.5189
ENV SONAR_SCANNER_URL=https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-${SONAR_SCANNER_VERSION}-linux-x64.zip

# Install required tools (curl, unzip)
RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl unzip && \
    rm -rf /var/lib/apt/lists/*

# Download and extract Sonar Scanner
RUN curl -fsSL "$SONAR_SCANNER_URL" -o sonar-scanner-cli.zip && \
    unzip -q sonar-scanner-cli.zip -d /opt && \
    rm sonar-scanner-cli.zip

ENV PATH="${PATH}:/opt/sonar-scanner-${SONAR_SCANNER_VERSION}-linux-x64/bin"

# Print Sonar Scanner version for verification
RUN sonar-scanner -v

# The pipeline shares the project code in this folder
WORKDIR /app
