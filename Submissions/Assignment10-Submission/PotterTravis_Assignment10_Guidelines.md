# Assignment 10 Submission - Event-Driven Architecture with Spring Cloud Stream

The organization service publishes a message to Kafka every time an organization is read, created, updated or deleted. The licensing service consumes those messages and uses them to keep a Redis cache of organization data correct. Everything is reached through the gateway at `http://localhost:8072`.

## Prerequisites

- Apache Maven
- JDK 17
- Docker Desktop
- Postman

## Step 2 - Build and run

Unzip the code. It contains a single `chapter10` folder. Open a terminal in that folder and then build and start everything:

```powershell
mvn clean package dockerfile:build
docker compose -f docker/docker-compose.yml up
```

When the stack is up, the Eureka dashboard (`http://localhost:8070`) lists `GATEWAY-SERVER`, `LICENSING-SERVICE` and `ORGANIZATION-SERVICE`.

---

## Step 3 - Kafka and Redis

`docker/docker-compose.yml` contains the services:

| Service | Image | Port | Notes |
|---|---|---|---|
| `zookeeper` | `wurstmeister/zookeeper` | 2181 | Required by Kafka |
| `kafkaserver` | `wurstmeister/kafka` | 9092 | Network alias `kafka`; creates topics `dresses` and `ratings` on startup |
| `redisserver` | `redis:alpine` | 6379 | Network alias `redis` |

To start only these three:

```powershell
docker compose -f docker/docker-compose.yml up -d zookeeper kafkaserver redisserver
docker compose -f docker/docker-compose.yml ps
```

## Step 4 - Spring Cloud Stream producer and consumer

Both sides were already wired in the repo. Nothing had to be added for this step.

**Producer, `organization-service`**
- `pom.xml` has `spring-cloud-stream` and `spring-cloud-starter-stream-kafka`.
- `OrganizationServiceApplication` has `@EnableBinding(Source.class)`.
- `SimpleSourceBean.publishOrganizationChange(action, organizationId)` sends an `OrganizationChangeModel` to `source.output()`.
- `OrganizationService` calls it on GET, SAVE, UPDATE and DELETE.
- Binding in `configserver/src/main/resources/config/organization-service.properties`:

  ```properties
  spring.cloud.stream.bindings.output.destination=organizationEventsTopic
  spring.cloud.stream.bindings.output.content-type=application/json
  spring.cloud.stream.kafka.binder.zkNodes=kafka
  spring.cloud.stream.kafka.binder.brokers=kafka
  ```

**Consumer, `licensing-service`**
- `pom.xml` has the same two Spring Cloud Stream dependencies.
- `CustomChannels` declares an input channel named `inboundOrgChanges`.
- `OrganizationChangeHandler` has `@EnableBinding(CustomChannels.class)` and a `@StreamListener("inboundOrgChanges")` method that logs each event by type. 
- Binding in `configserver/src/main/resources/config/licensing-service.properties`:

  ```properties
  spring.cloud.stream.bindings.inboundOrgChanges.destination= organizationEventsTopic
  spring.cloud.stream.bindings.inboundOrgChanges.content-type= application/json
  spring.cloud.stream.bindings.inboundOrgChanges.group= licensingGroup
  ```

  All instances of the licensing service share the group `licensingGroup`, so each message is processed by only one instance.

On startup the licensing service logs `Subscribed to topic(s): organizationEventsTopic` and `licensingGroup: partitions assigned: [organizationEventsTopic-0]`.

---

## Step 5 - Test the producer and consumer

Run the folder **Steps 5-6** in the Postman collection (requests 1 to 4). Each request has a test script that checks the status code. The create request saves the new organization's id in a collection variable, and the other requests use it.

| Request | Expected status | Expected licensing-service log |
|---|---|---|
| `POST /organization/v1/organization/` (Ostock body from Section 10.3.4) | 200 | `Received a SAVE event from the organization service for organization id <id>` |
| `GET /organization/v1/organization/{id}` | 200 | `Received a GET event ...` |
| `PUT /organization/v1/organization/{id}` | 200 | `Received a UPDATE event ...` |
| `DELETE /organization/v1/organization/{id}` | 204 | `Received a DELETE event ...` |

Postman shows only the HTTP responses. The Kafka messages are visible in the two services' logs. Open two terminals before sending the requests:

```powershell
docker logs -f docker-organizationservice-1     # look for: Sending Kafka message SAVE for Organization Id: <id>
docker logs -f docker-licensingservice-1        # look for: Received a SAVE event from the organization service ...
```

Example from the test run, for one organization:

```
organization-service: Sending Kafka message SAVE for Organization Id: 3ad5dffc-a378-49a0-a579-92f9d4dad4e0
licensing-service:    Received a SAVE event from the organization service for organization id 3ad5dffc-a378-49a0-a579-92f9d4dad4e0
```

### Reading the consumer log after the requests have run (PowerShell)

The raw container log is long, because each line also carries the date, log level, thread and class name, and Spring and Kafka print a lot at startup. This command reads the **licensing service** log (the consumer side, container `docker-licensingservice-1`) for the last 2 minutes, keeps only the lines about received events and the Redis cache, and trims each line to its time and message:

```powershell
docker logs --since 2m docker-licensingservice-1 2>&1 |
  Select-String "Received a|redis cache|Evicted" |
  ForEach-Object { $_.Line -replace '^[0-9-]+ ([0-9:]+)\.[0-9]+ +DEBUG 1 --- \[[^\]]*\] [a-zA-Z.]+ *: ', '$1 ' }
```

Run it right after the Postman requests. It only shows the last 2 minutes.

The matching producer lines, from the organization service, show the same four events and the same id being sent (`Sending Kafka message SAVE for Organization Id: <id>`, and so on):

```powershell
docker logs --since 2m docker-organizationservice-1 2>&1 | Select-String "Sending Kafka"
```

## Step 6 - Change the topic name

The topic was renamed from `orgChangeTopic` to **`organizationEventsTopic`**. It appears in exactly two lines, one in each properties file:

- `configserver/.../config/organization-service.properties`: `spring.cloud.stream.bindings.output.destination`
- `configserver/.../config/licensing-service.properties`: `spring.cloud.stream.bindings.inboundOrgChanges.destination`

The config server serves these files from inside its Docker image, so after changing them the config server image had to be rebuilt and the services restarted so they fetch the new values.

To confirm the new topic is in use:

```powershell
docker exec docker-kafkaserver-1 kafka-topics.sh --list --zookeeper zookeeper:2181
```

The list now includes `organizationEventsTopic`.

---

## Step 7 - Distributed caching with Redis

### What was already in the repo

`OrganizationRestTemplateClient.getOrganization()` in the licensing service checks Redis first. On a miss it calls the organization service and saves the result as a Redis hash named `organization` (`@RedisHash("organization")` on the `Organization` model, through `OrganizationRedisRepository`). A Redis error is logged and the call falls through to the organization service, so the cache can never make a request fail. The Jedis connection and `RedisTemplate` beans are in `LicenseServiceApplication`, and the host and port come from `redis.server` and `redis.port` in `licensing-service.properties`.

### What was added

The textbook describes the licensing service clearing the cached organization when it receives an update message, but `OrganizationChangeHandler` only logged events. Without eviction, renaming an organization left the old name in Redis and the license kept returning it. The handler now injects `OrganizationRedisRepository` and deletes the cached entry on UPDATE and DELETE events:

```java
case "UPDATE":
    logger.debug("Received a UPDATE event from the organization service for organization id {}", organization.getOrganizationId());
    evictOrganizationFromCache(organization.getOrganizationId());
    break;
case "DELETE":
    ...
    evictOrganizationFromCache(organization.getOrganizationId());
    break;

private void evictOrganizationFromCache(String organizationId) {
    try {
        organizationRedisRepository.deleteById(organizationId);
        logger.debug("Evicted organization {} from the redis cache", organizationId);
    } catch (Exception ex) {
        logger.error("Unable to evict organization {} from the redis cache. Exception {}", organizationId, ex);
    }
}
```

As with the cache reads, a Redis failure is logged and does not break message handling.

### Tests (Postman, folder **Step 7**)

Run the requests in order. They use the seeded organization `e839ee96-28de-4f67-bb79-870ca89743a0` and its license `279709ff-e6d5-4a54-8b55-a5c37542025b`, and the license endpoint is `GET /license/v1/organization/{organizationId}/license/{licenseId}/rest`, which uses the Redis-backed REST client.

| # | Request | What it shows | licensing-service log |
|---|---|---|---|
| 1 | `PUT` organization, name `Ostock` | Reset, so the run can be repeated. The UPDATE evicts any cached entry. | `Evicted organization ... from the redis cache` |
| 2 | License `GET` | Cache **miss**. Name is `Ostock`. | `Unable to locate organization from the redis cache` |
| 3 | License `GET` | Cache **hit**. Name is `Ostock`. | `I have successfully retrieved an organization ... from the redis cache` |
| 4 | `PUT` organization, name `Ostock Distributed Cache` | The organization service publishes UPDATE to Kafka. | `Received a UPDATE event`, then `Evicted organization ...` |
| 5 | License `GET` | Cache **miss**. The response has the **new** name, so the stale entry was evicted. | `Unable to locate organization from the redis cache` |
| 6 | License `GET` | Cache **hit** with the new name. | `I have successfully retrieved an organization ...` |
| 7 | `PUT` organization, name `Ostock` | Restores the seed data. | `Evicted organization ...` |

Each license `GET` test checks that the status is 200 and that `organizationName` has the expected value.

To look at Redis directly:

```powershell
docker exec docker-redisserver-1 redis-cli KEYS '*'
docker exec docker-redisserver-1 redis-cli HGETALL organization:e839ee96-28de-4f67-bb79-870ca89743a0
docker exec docker-redisserver-1 redis-cli EXISTS organization:e839ee96-28de-4f67-bb79-870ca89743a0    # 0 after an eviction
```

After step 2 the hash `organization:<id>` exists with the fields `id`, `name`, `contactName`, `contactEmail` and `contactPhone`. After step 4 it is gone, and step 5 creates it again with the new name.

---

## Stopping

```powershell
docker compose -f docker/docker-compose.yml down
```
