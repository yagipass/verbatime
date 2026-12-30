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

FROM maven:3-eclipse-temurin-27-resolute@sha256:d83a21e811015316979636601b39ad091a98b3dd544268e4ebb3521401daa6b4
COPY examples/workload /work/workload
COPY examples/junit-maven /work/junit-maven
WORKDIR /work/junit-maven
RUN --mount=type=cache,id=verbatime-m2-junit-maven,target=/m2,sharing=locked \
    mvn -B -Dmaven.repo.local=/m2 -f /work/workload/pom.xml install -DskipTests \
    && mvn -B -Dmaven.repo.local=/m2 test \
    && mkdir -p /root/.m2/repository \
    && cp -a /m2/. /root/.m2/repository/ \
    && rm -rf target /work/workload/target
COPY --from=agent /src/modules/agent/target/verbatime-agent.jar /work/verbatime-agent.jar
