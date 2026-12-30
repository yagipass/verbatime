# syntax=docker/dockerfile:1

FROM maven:3-eclipse-temurin-27-resolute AS agent
WORKDIR /src
COPY pom.xml LICENSE NOTICE ./
COPY .mvn .mvn
COPY modules/jmc/pom.xml modules/jmc/pom.xml
COPY modules/cli/pom.xml modules/cli/pom.xml
COPY modules/format modules/format
COPY modules/agent modules/agent
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -pl modules/agent -am package -DskipTests -Dmaven.test.skip=true -Dmaven.antrun.skip=true

FROM maven:3-eclipse-temurin-27-resolute AS app
WORKDIR /src
COPY examples/workload examples/workload
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -f examples/workload/pom.xml install -DskipTests
COPY examples/plain-httpserver examples/plain-httpserver
RUN --mount=type=cache,id=verbatime-m2,target=/root/.m2/repository,sharing=locked \
    mvn -B -f examples/plain-httpserver/pom.xml package -DskipTests

FROM eclipse-temurin:27-jre-resolute
WORKDIR /app
COPY --from=agent /src/modules/agent/target/verbatime-agent.jar /app/verbatime-agent.jar
COPY --from=app /src/examples/plain-httpserver/target/lib /app/lib
COPY --from=app /src/examples/plain-httpserver/target/app.jar /app/app.jar
EXPOSE 8080 7091
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
