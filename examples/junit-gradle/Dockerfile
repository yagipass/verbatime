# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

FROM maven:3-eclipse-temurin-27-resolute@sha256:d83a21e811015316979636601b39ad091a98b3dd544268e4ebb3521401daa6b4 AS agent
WORKDIR /src
COPY pom.xml LICENSE NOTICE ./
COPY .mvn .mvn
COPY modules/jmc/pom.xml modules/jmc/pom.xml
COPY modules/cli/pom.xml modules/cli/pom.xml
COPY modules/format modules/format
COPY modules/agent modules/agent
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -pl modules/agent -am package -DskipTests -Dmaven.test.skip=true -Dmaven.antrun.skip=true

FROM gradle:9.9.4-jdk27-resolute@sha256:f6bce16008d443acca1573b1acfa57d40bdd286bbe79b36a935222eceb0b6aec
COPY --chown=gradle:gradle examples/workload /work/workload
COPY --chown=gradle:gradle examples/junit-gradle /work/junit-gradle
WORKDIR /work/junit-gradle
RUN gradle test --no-daemon --console=plain && rm -rf build .gradle
COPY --from=agent --chown=gradle:gradle /src/modules/agent/target/verbatime-agent.jar /work/verbatime-agent.jar
