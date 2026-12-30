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

FROM maven:3-eclipse-temurin-27-resolute@sha256:d83a21e811015316979636601b39ad091a98b3dd544268e4ebb3521401daa6b4 AS app
WORKDIR /src
COPY examples/workload examples/workload
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -f examples/workload/pom.xml install -DskipTests
COPY examples/tomcat-war examples/tomcat-war
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -f examples/tomcat-war/pom.xml package -DskipTests

FROM icr.io/appcafe/open-liberty:26.0.0.11-full-java25-openj9-ubi-minimal@sha256:3da85bc372fb2d057a8878c7d22d2b22335e992c0bf7819f67ae4ab9f4b3daf5
COPY --chown=1001:0 examples/open-liberty-war/config/ /config/
COPY --from=agent --chown=1001:0 /src/modules/agent/target/verbatime-agent.jar /config/verbatime-agent.jar
COPY --from=app --chown=1001:0 /src/examples/tomcat-war/target/ROOT.war /config/apps/ROOT.war
EXPOSE 8080 7091
