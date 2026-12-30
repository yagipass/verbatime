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
COPY examples/plain-httpserver examples/plain-httpserver
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -f examples/plain-httpserver/pom.xml package -DskipTests

FROM eclipse-temurin:27-jre-resolute@sha256:76868e7c0f4a3fe21d1a86c2736fc2d0cf0e486b5164a0ca05e2c7044f9bbcab
WORKDIR /app
COPY --from=agent /src/modules/agent/target/verbatime-agent.jar /app/verbatime-agent.jar
COPY --from=app /src/examples/plain-httpserver/target/lib /app/lib
COPY --from=app /src/examples/plain-httpserver/target/app.jar /app/app.jar
EXPOSE 8080 7091
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
