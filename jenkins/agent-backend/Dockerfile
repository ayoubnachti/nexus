# Backend build agent: Maven tests (through each service's ./mvnw),
# Docker image builds and deploys. Every stage is multi-arch (amd64 + arm64).
# JDK 21 (base image) stays the default JAVA_HOME: buy-01 builds unchanged.
# JDK 25 for travel-plan lives in /opt/java/jdk25 and is selected per build with
# `tools { jdk 'jdk25' }` (JCasC tool, TP-8). All tags pinned (TP-8).

# Source of the static Docker CLI + compose/buildx plugins
FROM docker:29.9.2-cli AS docker-cli

# Source of JDK 25: same Temurin build as the travel-plan service images (ADR-006)
FROM eclipse-temurin:25.0.5.1_2-jdk-noble AS jdk25

# Source of Gitleaks (secret scanning in the travel-plan pipeline, TP-53).
# Pinned release, download checked against the official checksums at build time.
FROM scratch AS gitleaks-amd64
ADD --checksum=sha256:551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz /gitleaks.tar.gz
FROM scratch AS gitleaks-arm64
ADD --checksum=sha256:e4a487ee7ccd7d3a7f7ec08657610aa3606637dab924210b3aee62570fb4b080 https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_arm64.tar.gz /gitleaks.tar.gz
FROM gitleaks-${TARGETARCH} AS gitleaks

FROM jenkins/ssh-agent:9.9.0-jdk21

COPY --from=docker-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker-cli /usr/local/libexec/docker/cli-plugins /usr/local/libexec/docker/cli-plugins
COPY --from=jdk25 /opt/java/openjdk /opt/java/jdk25
COPY --from=gitleaks /gitleaks.tar.gz /tmp/gitleaks.tar.gz
RUN tar --no-same-owner -xzf /tmp/gitleaks.tar.gz -C /usr/local/bin gitleaks \
 && rm /tmp/gitleaks.tar.gz && chmod 755 /usr/local/bin/gitleaks \
 && gitleaks version

# Owned by jenkins so the named volume mounted here starts writable
RUN install -d -o jenkins -g jenkins /home/jenkins/.m2

COPY docker-socket-access.sh /usr/local/bin/docker-socket-access
RUN chmod 755 /usr/local/bin/docker-socket-access
ENTRYPOINT ["docker-socket-access"]
