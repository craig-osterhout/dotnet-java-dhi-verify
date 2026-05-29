# DHI migration example verification

Verification repo for [docker/docs#25201](https://github.com/docker/docs/pull/25201), which adds .NET and Java migration examples for Docker Hardened Images (DHI).

Each directory contains a minimal sample app, the original Dockerfiles from the PR (`original/`), and corrected Dockerfiles that build and run successfully (`fixed/`).

---

## Structure

```
dotnet/
  app.csproj
  Program.cs
  original/                    Dockerfiles copied verbatim from the PR
    Dockerfile.ubuntu-before   FAILS: ubuntu/dotnet-sdk:8.0-24.04 does not exist
    Dockerfile.wolfi-before    FAILS: non-root permissions + net8/net10 runtime mismatch
    Dockerfile.doi-before      OK
    Dockerfile.dhi-multi       FAILS: dhi.io/dotnet-sdk and dhi.io/dotnet-aspnet do not exist
    Dockerfile.dhi-single      FAILS: same + redundant cp step
  fixed/                       Corrected Dockerfiles — all build and run
    Dockerfile.wolfi-before
    Dockerfile.doi-before
    Dockerfile.dhi-multi
    Dockerfile.dhi-single

java/
  pom.xml
  src/main/java/com/example/App.java
  original/                    Dockerfiles copied verbatim from the PR
    Dockerfile.ubuntu-before   FAILS: ubuntu/jre has no shell, no javac, no mvn
    Dockerfile.wolfi-before    OK
    Dockerfile.doi-before      OK
    Dockerfile.dhi-multi       FAILS: dhi.io/maven:3-alpine3.21-dev does not exist
    Dockerfile.dhi-single      FAILS: same
  fixed/                       Corrected Dockerfiles — all build and run
    Dockerfile.ubuntu-before
    Dockerfile.wolfi-before    (same as original)
    Dockerfile.doi-before      (same as original)
    Dockerfile.dhi-multi
    Dockerfile.dhi-single
```

## Building

Run all commands from the language directory so the source files are in the build context:

```
cd dotnet
docker build -f original/Dockerfile.doi-before .
docker build -f fixed/Dockerfile.dhi-multi .

cd java
docker build -f original/Dockerfile.wolfi-before .
docker build -f fixed/Dockerfile.dhi-multi .
```

---

## Results

### .NET

| Variant | Dockerfile | Build | Run | Notes |
|---|---|---|---|---|
| Before (Ubuntu) | `original/Dockerfile.ubuntu-before` | ❌ | — | `ubuntu/dotnet-sdk:8.0-24.04` does not exist — tab should be removed |
| Before (Wolfi) | `original/Dockerfile.wolfi-before` | ❌ | — | Chainguard non-root user can't create `/app/`; also `latest` is now .NET 10 — fails at runtime with net8.0 app |
| Before (Wolfi) | `fixed/Dockerfile.wolfi-before` | ✅ | ⚠️ | Builds with path fix; runtime version note below |
| Before (DOI) | `original/Dockerfile.doi-before` | ✅ | ✅ | |
| After (multi-stage) | `original/Dockerfile.dhi-multi` | ❌ | — | `dhi.io/dotnet-sdk` and `dhi.io/dotnet-aspnet` do not exist |
| After (multi-stage) | `fixed/Dockerfile.dhi-multi` | ✅ | ✅ | |
| After (single-stage) | `original/Dockerfile.dhi-single` | ❌ | — | `dhi.io/dotnet-sdk` does not exist; also has broken `cp` step |
| After (single-stage) | `fixed/Dockerfile.dhi-single` | ✅ | ✅ | |

### Java

| Variant | Dockerfile | Build | Run | Notes |
|---|---|---|---|---|
| Before (Ubuntu) | `original/Dockerfile.ubuntu-before` | ❌ | — | `ubuntu/jre` is a Pebble-based image with no shell, no `javac`, no `mvn` |
| Before (Ubuntu) | `fixed/Dockerfile.ubuntu-before` | ✅ | ✅ | Uses `ubuntu:24.04` with JDK + Maven installed via apt |
| Before (Wolfi) | `original/Dockerfile.wolfi-before` | ✅ | ✅ | |
| Before (DOI) | `original/Dockerfile.doi-before` | ✅ | ✅ | |
| After (multi-stage) | `original/Dockerfile.dhi-multi` | ❌ | — | `dhi.io/maven:3-alpine3.21-dev` and `dhi.io/eclipse-temurin:21-alpine3.21` do not exist |
| After (multi-stage) | `fixed/Dockerfile.dhi-multi` | ✅ | ✅ | |
| After (single-stage) | `original/Dockerfile.dhi-single` | ❌ | — | `dhi.io/maven:3-alpine3.21-dev` does not exist |
| After (single-stage) | `fixed/Dockerfile.dhi-single` | ✅ | ✅ | |

---

## Issues found

### Java — `Before (Ubuntu)` uses a Pebble-based image as a build stage

`ubuntu/jre:21-24.04` is a Canonical "rock" image built with Pebble. It has no shell (`/bin/sh`), no `javac`, and no `mvn`. The `RUN mvn -B package` step fails immediately:

```
$ docker build . (using ubuntu/jre:21-24.04 AS builder)

[4/4] RUN mvn -B package -DskipTests
runc run failed: exec: "/bin/sh": stat /bin/sh: no such file or directory
ERROR: exit code: 1
```

The same applies to `ubuntu/jdk:21-24.04` — it is also Pebble-based with a broken dpkg, making it unsuitable as a build base. The fix is to use `ubuntu:24.04` (standard Ubuntu) and install JDK and Maven via apt. See `java/fixed/Dockerfile.ubuntu-before`.

---

### .NET — `Before (Ubuntu)` tab should be removed

`ubuntu/dotnet-sdk:8.0-24.04` does not exist. Canonical does not publish a .NET SDK image:

```
$ docker manifest inspect ubuntu/dotnet-sdk:8.0-24.04
→ not found
```

Unlike Go, Python, and Node.js, there is no Canonical `ubuntu/*` .NET SDK image. The tab should be removed. The runtime image exists but requires a `_stable`/`_edge` suffix (`ubuntu/dotnet-aspnet:8.0-24.04_stable`).

---

### .NET — `Before (Wolfi)` has two issues

**1. Non-root permissions:** `cgr.dev/chainguard/dotnet-sdk:latest-dev` runs as non-root. Publishing to `/app/` (a root-level directory) fails:

```
error MSB3191: Unable to create directory "/app/". Access to the path '/app/' is denied.
```

Fix: publish to a path within the working directory (e.g. `-o /src/out`), then `COPY --from=builder /src/out ./` in the final stage. See `dotnet/fixed/Dockerfile.wolfi-before`.

**2. Runtime version mismatch:** `cgr.dev/chainguard/dotnet-sdk:latest-dev` is now .NET 10 (`10.0.300`). A net8.0 app fails at runtime:

```
$ docker run dhi-test-dotnet-wolfi
You must install or update .NET to run this application.
Framework: 'Microsoft.NETCore.App', version '8.0.0' (x64)
The following frameworks were found:
  10.0.8 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
```

The Dockerfile works for net10.0 apps. Worth noting in the docs that Chainguard's `latest` has moved to .NET 10 and version-pinned tags are not available on the free tier.

---

### .NET — `After` stages use wrong DHI image names and tags

`dhi.io/dotnet-sdk` and `dhi.io/dotnet-aspnet` do not exist, and there are no alpine 3.21 builds:

```
$ docker pull dhi.io/dotnet-sdk:8-alpine3.21-dev
Error: dhi.io/dotnet-sdk:8-alpine3.21-dev: not found
```

From `docker dhi catalog get dotnet` and `docker dhi catalog get aspnetcore`:

```
VERSION           TAGS
.NET 8.x SDK      8-sdk-alpine3.22, 8.0-sdk-alpine3.22 ...
ASP.NET Core 8.x  8-alpine3.22, 8.0-alpine3.22 ...
```

Corrected (verified building and running):
```
dhi.io/dotnet:8-sdk-alpine3.22      (was: dhi.io/dotnet-sdk:8-alpine3.21-dev)
dhi.io/aspnetcore:8-alpine3.22      (was: dhi.io/dotnet-aspnet:8-alpine3.21)
```

---

### Java — `After` stages use wrong DHI image name and tags

`dhi.io/maven:3-alpine3.21-dev` and `dhi.io/eclipse-temurin:21-alpine3.21` do not exist. DHI maven tags require an explicit JDK version and there are no alpine 3.21 builds:

```
$ docker pull dhi.io/maven:3-alpine3.21-dev
Error: dhi.io/maven:3-alpine3.21-dev: not found
```

From `docker dhi catalog get maven` and `docker dhi catalog get eclipse-temurin`:

```
VERSION                    TAGS
Maven 3.x JDK 21.x (dev)  3-jdk21-alpine3.22-dev, 3.9-jdk21-alpine3.22-dev ...
Eclipse Temurin 21.x JRE   21-alpine3.22, 21.0-alpine3.22 ...
```

Corrected (verified building and running):
```
dhi.io/maven:3-jdk21-alpine3.22-dev     (was: dhi.io/maven:3-alpine3.21-dev)
dhi.io/eclipse-temurin:21-alpine3.22    (was: dhi.io/eclipse-temurin:21-alpine3.21)
```

---

### .NET — `After (single-stage)` has a redundant `cp` that silently no-ops

```dockerfile
RUN dotnet publish -c Release -o /app --no-restore
WORKDIR /app
RUN cp -r /src/bin/Release/net8.0/publish/* /app/ 2>/dev/null || true
```

`dotnet publish -o /app` writes directly to `/app` — the `bin/Release/net8.0/publish/` path is never created when `-o` is specified. The `cp` silently fails and the build appears to succeed. Remove it.
