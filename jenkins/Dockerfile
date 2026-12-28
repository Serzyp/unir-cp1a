ARG BASE_IMAGE=jenkins/jenkins:lts-jdk21
FROM ${BASE_IMAGE}

USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl python3 python3-pytest python3-flask flake8 bandit && \
    rm -rf /var/lib/apt/lists/*

ARG WIREMOCK_VERSION=3.9.1
RUN mkdir -p /opt/wiremock && \
    curl -fsSL -o /opt/wiremock/wiremock-standalone.jar \
      https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/${WIREMOCK_VERSION}/wiremock-standalone-${WIREMOCK_VERSION}.jar

USER jenkins