# DHI migration example verification

Verification repo for [docker/docs#25201](https://github.com/docker/docs/pull/25201), which adds .NET and Java migration examples for Docker Hardened Images (DHI).

Each directory contains a minimal sample app and all Dockerfile variants from the PR. Everything was built and run locally to confirm what works and what doesn't.

---

## Structure

```
dotnet/          minimal .NET 8 console app
  app.csproj
  Program.cs
  Dockerfile.doi-before      Before (DOI)   — mcr.microsoft.com/dotnet/sdk:8.0
  Dockerfile.wolfi-before    Before (Wolfi) — cgr.dev/chainguard/dotnet-sdk:latest-dev
  Dockerfile.dhi-multi       After (multi-stage, corrected)
  Dockerfile.dhi-single      After (single-stage, corrected)

java/            minimal Maven/Java 21 app
  pom.xml
  src/main/java/com/example/App.java
  Dockerfile.doi-before      Before (DOI)   — maven:3.9-eclipse-temurin-21
  Dockerfile.wolfi-before    Before (Wolfi) — cgr.dev/chainguard/maven:latest-dev
  Dockerfile.dhi-multi       After (multi-stage, corrected)
  Dockerfile.dhi-single      After (single-stage, corrected)
```

---

## Results

### .NET

| Variant | Dockerfile | Build | Run | Notes |
|---|---|---|---|---|
| Before (Ubuntu) | — | — | — | Removed — `ubuntu/dotnet-sdk:8.0-24.04` does not exist |
| Before (Wolfi) | `Dockerfile.wolfi-before` | ✅ | ⚠️ | Builds fine, but `latest` is now .NET 10 — fails at runtime with a net8.0 app (see note below) |
| Before (DOI) | `Dockerfile.doi-before` | ✅ | ✅ | |
| After (multi-stage) | `Dockerfile.dhi-multi` | ✅ | ✅ | PR had wrong image names and tags (see fixes below) |
| After (single-stage) | `Dockerfile.dhi-single` | ✅ | ✅ | PR had wrong image names, tags, and a broken `cp` step |

### Java

| Variant | Dockerfile | Build | Run | Notes |
|---|---|---|---|---|
| Before (Ubuntu) | — | ❌ | — | `ubuntu/jre:21-24.04` has no shell, no `javac`, no `mvn` — build fails |
| Before (Wolfi) | `Dockerfile.wolfi-before` | ✅ | ✅ | |
| Before (DOI) | `Dockerfile.doi-before` | ✅ | ✅ | |
| After (multi-stage) | `Dockerfile.dhi-multi` | ✅ | ✅ | PR had wrong image names and tags (see fixes below) |
| After (single-stage) | `Dockerfile.dhi-single` | ✅ | ✅ | PR had wrong image name and tag |

---

## Issues found

### Java — `Before (Ubuntu)` breaks the build

`ubuntu/jre:21-24.04` is a JRE-only image. It has no shell (`/bin/sh`), no `javac`, and no `mvn`. The `RUN mvn -B package -DskipTests` line fails immediately:

```
$ docker build . (using ubuntu/jre:21-24.04 AS builder)

[4/4] RUN mvn -B package -DskipTests
runc run failed: exec: "/bin/sh": stat /bin/sh: no such file or directory
ERROR: exit code: 1
```

Fix: use `ubuntu/jdk:21-24.04` as the build stage and install Maven via `apt-get install -y maven`.

---

### .NET — `Before (Ubuntu)` tab should be removed

`ubuntu/dotnet-sdk:8.0-24.04` does not exist. Canonical does not publish a .NET SDK image:

```
$ docker manifest inspect ubuntu/dotnet-sdk:8.0-24.04
→ not found
```

The runtime image exists with a suffix (`ubuntu/dotnet-aspnet:8.0-24.04_stable`), but there is no SDK equivalent. Unlike Go, Python, and Node.js, there is no Ubuntu-based "before" story for .NET. The tab should be removed.

---

### .NET — `Before (Wolfi)` runtime version mismatch

`cgr.dev/chainguard/dotnet-sdk:latest-dev` and `cgr.dev/chainguard/aspnet-runtime:latest` now ship .NET 10 (confirmed: `dotnet --version` → `10.0.300`). The Dockerfile compiles fine but fails at runtime if the app targets net8.0:

```
$ docker run dhi-test-dotnet-wolfi
You must install or update .NET to run this application.
Framework: 'Microsoft.NETCore.App', version '8.0.0' (x64)
The following frameworks were found:
  10.0.8 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
```

The Dockerfile is structurally correct and works fine for net10.0 apps. Worth noting in the docs that `latest` now resolves to .NET 10, and that Chainguard's free tier does not retain older version-pinned tags for these images.

Also note: the Wolfi builder runs as non-root, so `dotnet publish -o /app` (publishing to a root-level directory) fails with a permissions error. The publish path must be within the working directory (e.g. `-o /src/out`). This is fixed in `Dockerfile.wolfi-before` here.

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

Correct image names and tags:
```
dhi.io/dotnet:8-sdk-alpine3.22      (was: dhi.io/dotnet-sdk:8-alpine3.21-dev)
dhi.io/aspnetcore:8-alpine3.22      (was: dhi.io/dotnet-aspnet:8-alpine3.21)
```

---

### Java — `After` stages use wrong DHI image names and tags

`dhi.io/maven:3-alpine3.21-dev` and `dhi.io/eclipse-temurin:21-alpine3.21` do not exist. DHI maven tags require an explicit JDK version, and there are no alpine 3.21 builds:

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

Correct tags:
```
dhi.io/maven:3-jdk21-alpine3.22-dev     (was: dhi.io/maven:3-alpine3.21-dev)
dhi.io/eclipse-temurin:21-alpine3.22    (was: dhi.io/eclipse-temurin:21-alpine3.21)
```

---

### .NET — `After (single-stage)` has a redundant `cp` that silently no-ops

The PR's single-stage Dockerfile includes:

```dockerfile
RUN dotnet publish -c Release -o /app --no-restore
WORKDIR /app
RUN cp -r /src/bin/Release/net8.0/publish/* /app/ 2>/dev/null || true
```

Because `dotnet publish -o /app` writes directly to `/app`, the default `bin/Release/net8.0/publish/` path is never created. The `cp` silently fails (`2>/dev/null || true`) and the image appears to build successfully. Remove the `cp` line — the output is already at `/app`.
