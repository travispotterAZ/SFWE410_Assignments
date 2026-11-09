# Assignment 6 Submission

## What changed from the original chapter code

- **Git-based Config Server:** `configserver/src/main/resources/bootstrap.yml` uses a composite setup. The local `classpath:/config` files are checked first, then the GitHub repo `https://github.com/ihuaylupo/config.git` supplies the rest.
- **HA Eureka (3 instances):** `docker/docker-compose.yml` runs the same `ostock/eurekaserver` image three times as `eurekaserver`, `eurekaserver2` and `eurekaserver3`, with Spring profiles `peer1`, `peer2` and `peer3`. Host ports are 8070, 8170 and 8270.
- **Peer config:** `configserver/.../config/eureka-server.yml` sets `registerWithEureka` and `fetchRegistry` to true. Its `serviceUrl.defaultZone` lists all three peers. `eureka-server-peer1/2/3.yml` set each peer's hostname.
- The licensing and organization services register with Eureka, which replicates the registrations to every peer.

## Prerequisites

- Apache Maven
- JDK 11
- Docker Desktop (Engine, CLI, Compose)
- Postman

## Run the stack

Unzip `PotterTravis_Assignment6_Code.zip`, then `cd` into the extracted `PotterTravis_Assignment6_Code` directory. It must be the folder that contains `pom.xml` and `docker/`. (In the repo this is `chapter6/Final`, not `chapter6`.)

```powershell
cd PotterTravis_Assignment6_Code
mvn clean package dockerfile:build
docker-compose -f docker/docker-compose.yml up
```

> Docker must expose port 2375 for the dockerfile plugin. Allow a couple of minutes for startup.

## Verify

- Step 4 (services registered): http://localhost:8070 shows LICENSING-SERVICE and ORGANIZATION-SERVICE. (Screenshot: `PotterTravis_Assignment6_Step4ServicesScreenshot.png`)
- Step 6 (HA): http://localhost:8070 (also :8170 and :8270) lists the other two peers under **DS Replicas**. EUREKA-SERVER shows `UP (3)` and both services are registered. (Screenshot: `PotterTravis_Assignment6_Step6ThreeInstancesOfEurekaScreenshot.png`)

## Testing with Postman

Import `PotterTravis_Assignment6_PostmanCollection.postman_collection.json` and run it once all containers are up. Every request is a `GET` against Eureka and should return 200:

| Request | Shows |
|---|---|
| Eureka Peer 1 / 2 / 3 - All Apps (8070 / 8170 / 8270) | All three peers return the same registry (`EUREKA-SERVER`, `LICENSING-SERVICE`, `ORGANIZATION-SERVICE`), so registrations are replicated across the cluster. |
| Eureka - Licensing Service Registration | `licensing-service` is registered and UP. |
| Eureka - Organization Service Registration | `organization-service` is registered and UP. |

## Stop

```powershell
docker-compose -f docker/docker-compose.yml down -v
```
