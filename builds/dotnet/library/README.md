# Package an SDK-style .NET library

Produce a native NuGet package from a small SDK-style library.

## Prerequisites and status

Oyzu's .NET builder is experimental. It supports Linux and Windows x64 native host builds and Linux amd64 isolated builds with Docker or crun; macOS is unsupported. In an isolated build the .NET SDK (10.0.401 by default) is a locked Oyzu tool restored read-only into the container, not a separately provisioned executor, and the base execution image carries no SDK. Native host builds use the SDK that `oyzu install` provisions. Do not treat a `dotnet` already present on the host as equivalent qualification. See [.NET builds](https://docs.oyzu.ai/docs/reference/dotnet).

Product support is separate from example verification. Check the catalog and exact
verification subject before relying on a host, executor or target.

## Build and inspect

Copy the complete `project/` to a directory outside this collection. Run there:

```sh
oyzu pin
oyzu build --plan
oyzu build --isolated
oyzu inspect dist
```

`oyzu pin` locks the `oyzu:dotnet` tool, including the SDK, so the isolated
build restores it into the container. The isolated build needs Docker (or crun
on Linux); nothing else has to be provisioned. The plan is not execution
evidence. Initial tool/dependency acquisition needs network access; offline
replay requires the corresponding cache and the locked tools. Correct missing prerequisites before retrying. No platform account or
secret belongs in committed configuration.

## Native configuration

The SDK project owns framework and package identity. This sample targets net10.0, following the currently qualified captured SDK. It has no third-party runtime dependency.

<!-- example-source: project/Greeting.cs -->

## Consume the delivered artifact

Use a separate console project targeting net10.0, add the delivered NuGet package from a directory-only NuGet source, and call Greeting.Hello(). Expect Hello from .NET. A restore from a public package feed would not verify this artifact.

The tested build uses the locked SDK 10.0.401 matching this builder's current
SDK contract, rather than assuming a newer SDK is equivalent.
Its immutable identity is recorded with the independent package consumer. Earlier
missing-image failures remain historical evidence.

Use recorded artifact paths and identities. This baseline build does not claim
tests, coverage, lint or format checks that were not selected. Failed checks and
partial output never become a green verification record.

## Recovery, cleanup and exact revision

Read native error output and correct the reported prerequisite or project error
before rerunning. Do not substitute an untracked compiler, fabricated lock or
fake engine. Remove only this copy's local build/cache/output directories when
finished; do not remove shared installed tools or another task's resources. No
live publication or deployment is performed by this recipe.

Obtain the exact commit named by the documentation's canonical source link with
`git checkout <that-commit>`. Copy the matching entire project and retain LICENSE.
See [current native build support](https://docs.oyzu.ai/docs/reference/local-builds).
