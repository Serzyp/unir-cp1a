ARG BASE_IMAGE=jenkins/jenkins:lts-jdk21
FROM ${BASE_IMAGE}

USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl python3 python3-pytest python3-flask python3-coverage flake8 bandit && \
    rm -rf /var/lib/apt/lists/*

ARG WIREMOCK_VERSION=3.9.1
RUN mkdir -p /opt/wiremock && \
    curl -fsSL -o /opt/wiremock/wiremock-standalone.jar \
      https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/${WIREMOCK_VERSION}/wiremock-standalone-${WIREMOCK_VERSION}.jar

ARG JMETER_VERSION=5.6.3
RUN curl -fsSL https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz | tar -xz -C /opt && \
    mv /opt/apache-jmeter-${JMETER_VERSION} /opt/jmeter && \
    ln -s /opt/jmeter/bin/jmeter /usr/local/bin/jmeter

USER jenkins