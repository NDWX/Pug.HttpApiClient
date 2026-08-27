## Code intelligence in this repo

Both indexes are available here: the solution is normally open in Rider (ReSharper MCP), and there
is a graphify graph at `graphify-out/`. See the user-level CLAUDE.md for how to choose between them
and for graphify's limits — in short, symbol questions go to ReSharper, orientation to the graph.

Two repo-specific reasons the split matters:

- The library multi-targets **7 frameworks** with heavy `#if NETCOREAPP2_1 || NETSTANDARD` branching.
  ReSharper analyses one active TFM, so it can miss usages in the inactive branches. The build across
  all TFMs stays the completeness gate.
- Several members here are overloads that share a name but serve different roles — for example
  `RefreshTokenManager.GetAccessToken( FormUrlEncodedContent, bool )` doubles as the constructor-time
  initial-grant helper, while `GetAccessTokenAsync( FormUrlEncodedContent )` serves only the refresh
  grant. Establish what calls each with `find_usages` before treating any such pair as a matched
  sync/async pair.

Run `graphify update .` after changing code.

## Divergences between a member's name and its behaviour

Where a member's name or signature promises something its implementation does not do, the reason is
recorded in the source in a `<remarks>` block or comment containing the word `DIVERGENCE`:

```bash
grep -rn "DIVERGENCE" --include=*.cs src/Pug.HttpApiClient/ src/Pug.HttpApiClient.Common/ src/Pug.HttpApiClient.OAuth2/
```

Each note states the observable consequence, whether there is a legitimate rationale (several are
spec-permitted choices, not defects), and why it has been left alone. **Read the note before
"fixing" one** — and before adding a new note asserting something is an oversight, confirm with
`find_usages` that it is.

## Testing

Three test projects, all running on a `net10.0` test host:

- **`Pug.HttpApiClient.Tests`** — unit tests against the net10.0 build (System.Text.Json paths).
- **`Pug.HttpApiClient.Tests.NetStandard`** — same modern host, but references the library via
  `SetTargetFramework="TargetFramework=netstandard2.0"`, so the `#if NETCOREAPP2_1 || NETSTANDARD`
  branches (Newtonsoft.Json, and a status mapping with 423/507 compiled out) are what is under test.
  `TargetFrameworkProbe` asserts the binding, so these cannot silently pass against the modern branch.
  Only add tests here for behaviour that genuinely differs by TFM; it is not a duplicate suite.
- **`Pug.HttpApiClient.Tests.Integration`** — real Keycloak 26.0 via Testcontainers, seeded from
  `acme-realm.json`. Self-skips when the Docker daemon is unreachable.

```bash
dotnet build Pug.HttpApiClient.sln -m:1
dotnet test  src/Pug.HttpApiClient.Tests -m:1
dotnet test  src/Pug.HttpApiClient.Tests.NetStandard -m:1
sg docker -c "dotnet test src/Pug.HttpApiClient.Tests.Integration -m:1"
```

### Before adding tests

- **`HttpApiClient.SendAsync` wraps its `HttpClient` in a `using`, disposing it after EVERY request.**
  The shared `StubHttpClientFactory` therefore hands out a new client per call over one handler built
  with `disposeHandler: false`. A cached client makes request #2 throw `ObjectDisposedException`.
- **Token managers have no injection seam** — each constructs its own `HttpApiClient` for both the
  discovery hop and the token hop, so they can only be driven through a fake `IHttpClientFactory`.
  `OAuth2StubServer` exists for this.
- **A permissive fake hides real defects.** The stub answers 200 to any `refresh_token`, and the
  Keycloak realm originally left `revokeRefreshToken` at its permissive default — between them they
  concealed a refresh-token replay bug through a whole suite. When a test is meant to prove a failure
  mode, configure the fake *and* the real provider for the strict policy that exposes it.
- Real Keycloak returns **401** (not the spec's 400) for bad client credentials, with
  `unauthorized_client`; and `invalid_grant` for bad user credentials. Assert observed values, not
  RFC example values.
