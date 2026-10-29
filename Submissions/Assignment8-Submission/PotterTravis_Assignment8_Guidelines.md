# Assignment 8 Submission - Spring Cloud Gateway

This guide walks through Steps 3-8 in order. The gateway runs on `http://localhost:8072`.
All the gateway routes are defined in one file:

`chapter8/configserver/src/main/resources/config/gateway-server.yml`

THe Postman collection (`PotterTravis_Assignment8_PostmanCollection.postman_collection.json`) has a folder per step.

## Prerequisites

- Apache Maven
- JDK (the project targets Java 11; I built it with JDK 21)
- Docker Desktop (running)
- Postman

## Step 2 - Build and run

Unzip `PotterTravis_Assignment8_Code.zip`, then open a terminal in the `chapter8` directory:

```powershell
mvn clean package dockerfile:build
docker-compose -f docker/docker-compose.yml up
```

You can check `http://localhost:8070` (Eureka) to see `GATEWAY-SERVER`, `LICENSING-SERVICE` and `ORGANIZATION-SERVICE` registered.

Test data used below (from `docker/data.sql`):

- Organization ID: `d898a142-de44-466c-8c88-9ceb2c2429d3`
- License ID: `f2a9c9d4-d2c0-44fa-97fe-724d77173c62`

> In this project the config server reads its files from its own classpath, not from a GitHub repository. `gateway-server.yml` is packaged inside the config server's Docker image, so after editing it you must rebuild the image and recreate the container as described in each step.

---

## Step 3 - Test Automated Mapping (service discovery is required)

Service discovery routing is **off** in the submitted file, so enable it first.

1. If Docker is running, stop it: `docker-compose -f docker/docker-compose.yml down`
2. Open `gateway-server.yml` and **uncomment lines 20-22** (remove only the `#`, keep the spaces): chapter8\configserver\src\main\resources\config\gateway-server.yml
   ```yaml
   discovery.locator:
     enabled: true
     lowerCaseServiceId: true
   ```
3. Rebuild and launch Docker (commands in Step 2).

In Postman, run the folder **Step 3**.

**The test**

- Open `http://localhost:8072/actuator/gateway/routes`. Along with the manual routes you will see three `ReactiveCompositeDiscoveryClient_...` routes created automatically from the Eureka service IDs (for example `/organization-service/**` -> `lb://ORGANIZATION-SERVICE`).
- Open `http://localhost:8072/organization-service/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3`. It returns the OptimaGrowth organization (HTTP 200).
- Additionaly you can open `http://localhost:8072/licensing-service/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3/license/f2a9c9d4-d2c0-44fa-97fe-724d77173c62`.

No route for `/organization-service` was written by hand. The gateway uses the first path segment as the Eureka service name, finds an instance through Eureka, strips that segment and forwards `/v1/organization/...` to the service.

---

## Step 4 - Test Manual Mapping (service discovery off)

1. Stop Docker: `docker-compose -f docker/docker-compose.yml down`
2. In `gateway-server.yml`, **comment lines 20-22 back out** (put the `#` back).
3. Rebuild and launch Docker again (commands in Step 2). Wait about a minute.

In Postman, run the folder **Step 4**.

**The test**

- Open `http://localhost:8072/actuator/gateway/routes`. Only the manual routes are listed: `organization-service` (`/organization/**`) and `licensing-service` (`/license/**`), plus the Step 7 and 8 routes (`google`, `google-pacman`, `arizona`). There are no `ReactiveCompositeDiscoveryClient_...` entries.
- `http://localhost:8072/organization/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3` returns the organization (HTTP 200) through the manual route.
- `http://localhost:8072/organization-service/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3` now returns 404, because the automatic route is gone.

The manual route in the yml (lines 24-29) maps `/organization/**` to `lb://organization-service`.

---

## Reloading the gateway without restarting it (used in Step 5)

The gateway reads its config from the config server only when it starts, so a change to the file is not seen until the gateway is told to reload. The gateway container is never restarted.

1. Edit `gateway-server.yml`.
2. Rebuild only the config server and recreate its container:
   ```powershell
   mvn -pl configserver clean package dockerfile:build
   docker-compose -f docker/docker-compose.yml up -d --force-recreate --no-deps configserver
   ```
   (The config files live inside the config server image in this project. With a Git-backed config server you would commit and push instead.)
3. Tell the running gateway to reload. In PowerShell use `curl.exe`:
   ```powershell
   curl.exe -X POST http://localhost:8072/actuator/refresh
   curl.exe -X POST http://localhost:8072/actuator/gateway/refresh
   ```
   `/actuator/refresh` makes the gateway re-fetch its properties from the config server. `/actuator/gateway/refresh` rebuilds the route table. The second returns HTTP 200 with no body. In Postman these are the two POST requests in folder **Step 5**.

---

## Step 5 - Test Dynamically Reloading

Two shortened routes, `/org/**` and `/lic/**`, are in the file but **commented out** (lines 36-47), so the running gateway does not have them. To see them appear dynamically, keep Docker running from Step 4 and:

1. Before changing anything, open `http://localhost:8072/actuator/gateway/routes` (no `/org` or `/lic` routes) and `http://localhost:8072/org/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3` (returns 404).
2. In `gateway-server.yml`, **uncomment lines 36-47** (remove only the `#` on each line, keep the spaces).
3. Run steps 1 and 2 of the reload procedure (rebuild and recreate the config server). Check the routes listing again: the gateway still shows only the old routes, which shows it does not pick up the change by itself.
4. Run step 3 of the reload procedure (the two POSTs). The routes listing now shows `organization-service-short` (`/org/**`) and `licensing-service-short` (`/lic/**`), and the `/org/v1/organization/...` URL returns the organization (HTTP 200).

The gateway container was not restarted and new routes appear.

---

## Step 6 - Test the Pre-filter and Post-filter

The filters are in `gatewayserver/src/main/java/com/optimagrowth/gateway/filters/`: `TrackingFilter` (pre-filter), `ResponseFilter` (post-filter), `FilterUtils`.

This step uses the `/org` route, so complete Step 5 first.

**Pre-filter, ID generated:** open `http://localhost:8072/org/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3`. The request has no `tmx-correlation-id`, so `TrackingFilter` generates one. View the gateway log:

```powershell
docker logs docker-gatewayserver-1 | findstr "TrackingFilter ResponseFilter"
```

You will see `tmx-correlation-id generated in tracking filter: <id>`.

**Post-filter:** the same `<id>` is in the response headers (Chrome DevTools > Network > the request > Response headers, or the Headers tab in Postman) and in the log lines `Adding the correlation id to the outbound headers. <id>` and `Completing outgoing request for ...`.

**Pre-filter, ID already present:** send the header yourself:

```powershell
curl.exe -i -H "tmx-correlation-id: e3f6a72b-7d6c-41da-ac12-fb30fcd1e547" http://localhost:8072/org/v1/organization/d898a142-de44-466c-8c88-9ceb2c2429d3
```

The response header returns the same ID, and the log shows `tmx-correlation-id found in tracking filter: e3f6a72b-...`.

In Postman, run the folder **Step 6**. Postman shows the response header but not the gateway log.

---

## Step 7 - New route to Google

Two routes to `https://www.google.com` are active in the file, so no changes are needed (no uncommenting). They use a plain URI, not `lb://`, because Google is not registered in Eureka.

- `google` (lines 48-53): `/google/**` is forwarded to `www.google.com`, which is the basic version of the step.
- `google-pacman` (lines 60-66): `/pacman` is forwarded to `https://www.google.com/search?q=pacman+google`, which I did additionaly for fun.

Test: open `http://localhost:8072/google` and `http://localhost:8072/pacman`. Google returns HTTP 200 (any Google response is acceptable). The `tmx-correlation-id` header is on these responses too. 

In Postman, run the folder **Step 7**.

---

## Step 8 - New route to arizona.edu

The `arizona` route (lines 54-59) is active in the file, so no changes are needed. It forwards `/arizona/**` to `https://www.arizona.edu`. It points at `www.arizona.edu`.

Test: `http://localhost:8072/arizona` returns the University of Arizona home page (HTTP 200). The page appears without styling or images: its CSS and images are referenced with root-relative paths which the browser requests from `localhost:8072` directly rather than through `/arizona`, so they return 404. The route itself works. 

In Postman, run the folder **Step 8**.

---

## Stopping

```powershell
docker-compose -f docker/docker-compose.yml down
```
