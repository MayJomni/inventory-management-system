
FROM jenkins/jenkins:lts-jdk21

USER root

# Installer le client Docker et Git
RUN apt-get update && \
    apt-get install -y docker.io git && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

USER jenkins

