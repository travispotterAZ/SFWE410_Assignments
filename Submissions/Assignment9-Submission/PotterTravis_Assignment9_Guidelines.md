# Assignment 9 Submission - Securing Microservices with Keycloak

Keycloak runs at `http://keycloak:8080/auth/` (admin console login `admin` / `admin`). The organization service runs on `http://localhost:8081` and is protected with Spring Security and the Keycloak Spring Boot adapter.

The Postman collection (`PotterTravis_Assignment9_PostmanCollection.postman_collection.json`) has two sub-folders: **Step3_Tests** and **Step4**.

## Prerequisites

- Apache Maven
- JDK 17 (the project targets Java 11, but its old Lombok version does not compile on newer JDKs, see Step 2)
- Docker Desktop (running)
- Postman
- The hosts-file entry `127.0.0.1 keycloak` (`C:\Windows\System32\drivers\etc\hosts`, edit as administrator). Postman and the browser use `keycloak` to reach Keycloak, the same name the containers use on the Docker network.

## Step 2 - Build and run

Unzip `PotterTravis_Assignment9_Code.zip`. It contains a single `chapter9` folder. Open a terminal in that folder:

```powershell
cd chapter9
mvn clean package dockerfile:build
docker-compose -f docker/docker-compose.yml up
```

Keycloak imports `docker/realm-export.json` on startup. That file already contains the finished Step 4 setup: the `ds-ostock` client, the `ds-ostock-admin` and `ds-ostock-user` roles, and both users with their passwords. Nothing has to be created by hand in the Keycloak console.

---

## Step 3 - Original setup (`ostock`)

Step 3 was recorded in the video `PotterTravis_Assignment9_Step3Video.mp4`, so nothing needs to be run again. These are the same tests as Step 4, run against the repo's original setup:

- Client `ostock`, with the client roles `ADMIN` and `USER`.
- Realm roles `ostock-admin` and `ostock-user`.
- Two users created in the console: `admin1` (role `ostock-admin`) and `user1` (role `ostock-user`).
- The `ostock` client is confidential, so the token requests use Basic auth with the client id and secret.

The folder **Step3_Tests** in the Postman collection holds those requests (3.5 tokens, 3.6 authenticated-only access, 3.7 admin-only DELETE). They are kept as a record. They will not pass against the current setup, because the `ostock` client and roles were deleted in Step 4.

---

## Step 4 - New client `ds-ostock` and new roles

### Changes in Keycloak (`spmia-realm`)

1. Deleted the client `ostock` (this also removes its client roles `ADMIN` and `USER`).
2. Deleted the realm roles `ostock-admin` and `ostock-user`.
3. Created the client `ds-ostock`. It is a public client with **Direct Access Grants** enabled, which is what the password grant used in Postman needs.
4. Created the realm roles `ds-ostock-admin` and `ds-ostock-user`.
5. Created two users with a non-temporary password and no required actions:

   | Username | Password |
   |---|---|
   | `ds-ostock-admin` | `dsadmin1` |
   | `ds-ostock-user` | `dsuser1` |

These changes were made in the admin console and then exported to `docker/realm-export.json`, so Keycloak loads them on startup.

### Changes in the code

The services must use the new client, and they must read the new roles. Tokens from `ds-ostock` carry the roles as **realm roles**, in the `realm_access` section of the JWT. Nothing is under `resource_access` for `ds-ostock`.

**1. Config server properties** for both services, in `configserver/src/main/resources/config/organization-service.properties` and `licensing-service.properties`:

```properties
keycloak.realm = spmia-realm
keycloak.auth-server-url = http://keycloak:8080/auth
keycloak.ssl-required = external
keycloak.resource = ds-ostock
keycloak.use-resource-role-mappings = false
keycloak.bearer-only = true
```

- `keycloak.resource` changed from `ostock` to `ds-ostock`.
- `keycloak.use-resource-role-mappings` changed from `true` to `false`. With `true`, the adapter reads client roles; with `false`, it reads realm roles. The new roles are realm roles, so `false` is needed.
- The `keycloak.credentials.secret` line was removed. The services are `bearer-only`: they only validate the access token on each request (signature, expiry and issuer, using the realm's public key from Keycloak) and never log anyone in. A bearer-only service does not use a client secret, and `ds-ostock` is a public client without one.

**2. `OrganizationController`** (`organization-service/src/main/java/com/optimagrowth/organization/controller/OrganizationController.java`): the `@RolesAllowed` annotations now use the new role names.

```java
@RolesAllowed({ "ds-ostock-admin", "ds-ostock-user" })   // GET, PUT, POST
@RolesAllowed("ds-ostock-admin")                          // DELETE
```

`SecurityConfig` already requires authentication for every request (`.anyRequest().authenticated()`), so it did not change.

To confirm the config server is serving the new values, open `http://localhost:8071/organization-service/dev` and look for `"keycloak.resource":"ds-ostock"`.

### Tests (Postman, folder **Step4**)

Run the folders in order: **Step4.4**, then **Step4.5**, then **Step4.6**. Each request has a test script that checks the status code. The access tokens expire after 5 minutes, so if a request returns 401 unexpectedly, run Step4.4 again. The collection variables hold the users, their passwords and the saved tokens, so nothing needs to be typed in.

**Step4.4 - Keycloak tokens** (`POST http://keycloak:8080/auth/realms/spmia-realm/protocol/openid-connect/token`)

The user is identified by body with `grant_type=password`, `client_id=ds-ostock`, and the user's username and password. There is no Basic auth, because `ds-ostock` is a public client.

- *Get Token - ds-ostock-admin*: expects 200 and an `access_token`. The test saves the token (and refresh token) to a collection variable.
- *Get Token - ds-ostock-user*: the same, for the second user.

**Step4.5 - Organization endpoint is available only to authenticated users** (`GET http://localhost:8081/v1/organization/e6a625cc-718b-48c2-ac76-1dfdff9a531e`)

- *no token*: no Authorization header. Expects **401 Unauthorized**.
- *ds-ostock-user token*: Bearer token for `ds-ostock-user`. Expects **200** and the organization (`Ostock`) in the body.
- *ds-ostock-admin token*: Bearer token for `ds-ostock-admin`. Expects **200** and the same organization.

Both users get the same response body. The GET endpoint allows both roles and returns the same record to everyone who is allowed in.

**Step4.6 - DELETE is authorized for the admin role only** (`DELETE http://localhost:8081/v1/organization/{id}`)

- *Setup - POST throwaway organization*: creates a disposable organization as `ds-ostock-admin` and saves its id in a variable. The two DELETE requests then target that organization, so the real data is not removed. Expects 200.
- *DELETE - ds-ostock-user token*: expects **403 Forbidden**. The user is authenticated, but only `ds-ostock-admin` is allowed to delete.
- *DELETE - ds-ostock-admin token*: expects **204 No Content**. The organization is deleted.

Taken together: no token gives 401, a valid token with the wrong role gives 403, and a valid token with the right role gives the success response.

---

## Stopping

```powershell
docker-compose -f docker/docker-compose.yml down
```
