FROM jenkins/jenkins:lts
USER root
RUN apt-get update && apt-get install -y docker.io && rm -rf /var/lib/apt/lists/*
RUN jenkins-plugin-cli --plugins git workflow-aggregator docker-workflow pipeline-stage-view
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false"
