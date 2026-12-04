# Assignment 11 Submission - Distributed Tracing with Spring Cloud Sleuth, Zipkin and ELK

Every request through the gateway gets a Sleuth trace ID. The gateway, licensing service and organization service write that ID into their logs (Logback to Logstash to Elasticsearch, viewed in Kibana) and report timing spans to Zipkin. Everything is reached through the gateway at `http://localhost:8072`.

## Prerequisites

- Apache Maven
- JDK 11 or newer (built and tested with JDK 21; the poms target Java 11)
- Docker Desktop
- Postman

## Step 1 - Chapter 11 repository

Unzip the code; it contains a single `chapter11` folder.

## Step 2 - Build and run

Open a terminal in the `chapter11` folder:

```powershell
mvn clean package dockerfile:build
docker compose -f docker/docker-compose.yml up -d
```

When the stack is up:

| What | URL |
|---|---|
| Eureka (lists `GATEWAY-SERVER`, `LICENSING-SERVICE`, `ORGANIZATION-SERVICE`) | http://localhost:8070 |
| Zipkin | http://localhost:9411/zipkin/ |
| Kibana | http://localhost:5601 |

Kibana takes a minute or two longer than the services to become available.

---

## Step 3 - Spring Cloud Sleuth and Logback

Already wired in the repo; nothing had to be added.

- **Sleuth and Zipkin**: the `gatewayserver`, `licensing-service` and `organization-service` poms contain `spring-cloud-starter-sleuth` and `spring-cloud-sleuth-zipkin`. The config server settings point at Zipkin and sample every request:

  ```properties
  spring.zipkin.baseUrl: http://zipkin:9411
  spring.sleuth.sampler.percentage: 1
  ```

  (In `licensing-service.properties` and `organization-service.properties`, and the equivalent in `gateway-server.yml`.)
- **Logback**: each service has `src/main/resources/logback-spring.xml`. It adds an `application_name` field from `spring.application.name`, and a `LogstashTcpSocketAppender` that sends JSON logs to `logstash:5000` alongside the console. The poms contain `logstash-logback-encoder`.

Sleuth adds `traceId` and `spanId` to every log line automatically.

## Step 4 - ELK integration

Logstash, Elasticsearch and Kibana are in `docker/docker-compose.yml`. The Logstash pipeline is `docker/config/logstash.conf`: a TCP input on port 5000 (JSON lines), a filter (see Step 7), and an Elasticsearch output. Logs land in `logstash-*` indices.

One manual step in Kibana: create an index pattern `logstash-*` with `@timestamp` as the time field (Stack Management, Index Patterns).

---

## Step 5 - Demonstrate the trace ID in Kibana

Run request 3 in the Postman collection (`GET /license/v1/organization/{organizationId}/license/{licenseId}/feign`). The gateway calls the licensing service, which calls the organization service. The response header `tmx-correlation-id` is the trace ID (it is printed in the Postman console too).

In Kibana, open Discover with the `logstash-*` pattern, set the time range to Last 15 minutes, add the columns `application_name`, `traceId`, `spanId` and `message`, and search:

```
traceId:"<tmx-correlation-id value>"
```

Example from the test run (trace `9e7838a5e0a28db2`), ordered by time:

| Service | spanId | Log message |
|---|---|---|
| gateway-server | `9e7838a5e0a28db2` | tmx-correlation-id generated in tracking filter |
| licensing-service | `7e96cac9cf6560b7` | I am using the feign client |
| organization-service | `4f34523578ab39de` | Entering the getOrganization() method |
| organization-service | `cd1beeba594d963c` | Sending Kafka message GET for Organization Id |
| licensing-service | `e6519709281038e0` | Received a message of type ...OrganizationChangeModel |
| licensing-service | `7e96cac9cf6560b7` | Retrieving license information |
| gateway-server | `9e7838a5e0a28db2` | Completing outgoing request |

The `traceId` is identical across all three services and across the Kafka hop; each hop has its own `spanId`.

## Step 6 - Zipkin visualization and response times

Open http://localhost:9411/zipkin/, click Run Query, and click SHOW on the newest `gateway-server: get` trace (or paste the trace ID into Search by trace ID). The timeline shows the nested spans.

Response times for trace `49d0b2c1970812bb`:

| Service | Span | Duration |
|---|---|---|
| gateway-server | `get` (root) | 127.99 ms |
| licensing-service | `get /v1/organization/{organizationid}/license/{licenseid}/{clienttype}` | 87.07 ms |
| organization-service | `get /v1/organization/{organizationid}` | 62.80 ms |
| organization-service | `getorgdbcall` (database) | 45.12 ms |
| organization-service | `send` (Kafka) | 1.70 ms |
| licensing-service | `send` (Kafka) | 1.96 ms |

Each service's time includes the calls it makes downstream: the gateway wraps licensing, which wraps organization, which wraps the database call. The trace header reads 180 ms because the licensing service's Kafka send finishes after the HTTP response has been returned; 128 ms is the response time the caller sees. The first requests after startup are much slower (about 1 to 2 seconds) because connections and caches are cold.

The Dependencies tab shows gateway-server, licensing-service and organization-service.

---

## Step 7 - Change the log tags

**The change is already implemented in the submitted code; nothing needs to be edited.** The Logstash pipeline, `docker/config/logstash.conf`, originally added a fixed tag, `manningPublications`, to every log. I replaced that with a filter that tags each log by the service that wrote it (the `application_name` field set in each service's `logback-spring.xml`):

```
filter {
  if [application_name] == "organization-service" {
    mutate { add_tag => [ "organization-service" ] }
  } else if [application_name] == "licensing-service" {
    mutate { add_tag => [ "license-service" ] }
  } else if [application_name] == "gateway-server" {
    mutate { add_tag => [ "gateway-service" ] }
  }
}
```

| `application_name` in the log | Tag |
|---|---|
| `organization-service` | `organization-service` |
| `licensing-service` | `license-service` |
| `gateway-server` | `gateway-service` |

`manningPublications` no longer appears on any new log. The pipeline file is mounted into the Logstash container from `docker/config`, so the Step 2 `docker compose up` already uses it.

## Step 8 - Demonstrate the change for new requests

Send any request through the gateway (Postman request 3 is a good one). Then in Kibana Discover, with the time range Last 15 minutes, add the columns `tags` and `application_name`, and search each tag in turn:

```
tags:"organization-service"
tags:"license-service"
tags:"gateway-service"
```

Each search returns only that service's logs. In the test run, new logs carried exactly one tag each: `license-service` (5 entries), `organization-service` (4) and `gateway-service` (3). (If the Elasticsearch data volume was kept from an earlier run, entries written before the change still show `manningPublications`, because Elasticsearch does not rewrite existing entries; a fresh start has none.)

---

## Postman collection

`PotterTravis_Assignment11_PostmanCollection.postman_collection.json` contains four requests: organization service via the gateway, license service via the gateway, the cross-service Feign call (the one used for the trace screenshots), and a Zipkin trace lookup (set the `traceId` collection variable first). The first three have test scripts that check for status 200 and the `tmx-correlation-id` header. The IDs used are the seeded organization `d898a142-de44-466c-8c88-9ceb2c2429d3` and license `f2a9c9d4-d2c0-44fa-97fe-724d77173c62`.

## Stopping

```powershell
docker compose -f docker/docker-compose.yml down
```
