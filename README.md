# phenostore-sdk-go

Go SDK for [Phenostore](https://phenoml.com), a FHIR-compatible data store by Phenoml.

## Installation

Requires Go 1.26.0 or later.

```sh
go get github.com/phenoml/phenostore-sdk-go
```

## Usage

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"

	"github.com/phenoml/phenostore-sdk-go/phenostore"
)

func main() {
	client, err := phenostore.NewClient(
		"https://api.phenostore.example.com",
		"your-client-id",
		"your-client-secret",
		"my-tenant",
		"my-store",
	)
	if err != nil {
		log.Fatal(err)
	}

	ctx := context.Background()

	// Read a Patient
	patient, err := client.ReadResource(ctx, "Patient", "pat-123")
	if phenostore.IsNotFound(err) {
		fmt.Println("not found")
		return
	}
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(patient))

	// Create an Observation
	obs := json.RawMessage(`{
		"resourceType": "Observation",
		"status": "final",
		"code": {"text": "Blood pressure"},
		"subject": {"reference": "Patient/pat-123"}
	}`)
	created, err := client.CreateResource(ctx, "Observation", obs, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(created))
}
```

## Convenience methods

| Method | Description |
|--------|-------------|
| `ReadResource` | Get a resource by type and ID |
| `CreateResource` | Create a new resource |
| `UpdateResource` | Update (or upsert) a resource |
| `DeleteResource` | Delete a resource |
| `SearchResources` | Search with FHIR query parameters |
| `ProcessBundle` | Execute a transaction or batch bundle |

For operations not covered by convenience methods (patch, history, bulk, etc.), use `client.Inner()` to access the full generated API client.

## Authentication

The client authenticates via OAuth2 client credentials. Tokens are acquired lazily and refreshed automatically.

```go
// Custom HTTP client (e.g. for custom TLS)
client, err := phenostore.NewClient(baseURL, clientID, clientSecret, tenant, store,
	phenostore.WithHTTPClient(myHTTPClient),
)
```

Use `phenostore.WithScopes(...)` to request specific OAuth2 scopes during token exchange.

## Code generation

The client code in `phenostore/gen/` is generated from the OpenAPI spec in `api/openapi.yaml` using [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen). The spec is imported from the upstream Phenostore API repo — do not edit it directly here. To regenerate after a spec update:

```sh
make generate
```

The generator is pinned in the separate `tools/go.mod` module so its dependencies
and Go requirements do not become SDK requirements. The SDK requires Go 1.26.0;
generation uses the toolchain required by `tools/go.mod` (Go can download it
automatically). The `make check-generated` target verifies that the committed
spec, generator version, and generated client agree.

## Automated SDK regeneration

The **Regenerate SDK** workflow accepts upstream `spec-updated` dispatches and
manual runs. It starts from `main`, validates and imports the supplied spec for
upstream dispatches, regenerates the client, and checks the build, race tests,
lint, and generation consistency through `make check`. Runtime checks use the
SDK's minimum Go version; generation uses the separate tools module's toolchain.

If compatibility checks fail, Claude may adapt the handwritten wrapper, tests,
examples, and documentation. All checks must then pass before publication.
Only the imported spec, generated client, and validated handwritten changes are
included; tooling, dependencies, and workflows are excluded.

The [shared actions](https://github.com/PhenoML/sdk-shared-actions#phenostore-sdk-automation)
maintain one regeneration PR on `sdk/regenerate`. An upstream dispatch closes
an obsolete PR when the SDK and spec match `main`. A manual run uses the
committed spec and cannot replace a pending regeneration PR.

Spec-only updates keep the bundled contract current with a `chore:` title.
Tooling-only upgrades also use `chore:`. For SDK changes, Sonnet proposes a
Conventional Commit title, summary, changelog and any required migration steps.
Publication checks that the staged tree still matches the validated changes.
Invalid metadata opens a new draft with a provisional `chore:` title. Updates
preserve the existing PR's review status.

Review the title before squash merging. While the SDK is below 1.0,
`feat:` and `fix:` trigger patch releases and `feat!:` triggers a minor
release. Use `ci:` or `chore:` for workflow changes. Approve pending CI
workflows or dispatch CI on the PR branch before merging.

Claude uses Anthropic workload identity federation. On `refs/heads/main`,
authorize `generate.yml` for `repository_dispatch` and `workflow_dispatch`,
and `update-generator.yml` for `schedule` and `workflow_dispatch`. The caller
supplies its repository-specific federation rule ID. The shared actions
supply the organization, workspace and service account IDs. Enable debug
logging for Claude diagnostics and start a fresh run after workflow changes.

## Dependency maintenance

Dependabot groups monthly updates to Go dependencies and GitHub Actions
separately. The generator workflow handles routine `oapi-codegen/runtime`
updates. Dependabot handles other direct Go dependencies, with transitive
dependencies following their parents. Dependabot security updates cover SDK
and tooling dependencies, including the oapi-codegen runtime.

The **Update SDK generator** workflow runs monthly or manually. It calls
`make update-generator` to upgrade the generator and its companion runtime
together, regenerate the client from the committed spec, and run `make check`
before opening one maintenance PR. An open maintenance PR from this repository
targeting `main` prevents duplicates. Build, race tests, and lint run on the SDK's
minimum Go version, with generation checks using the tools module's toolchain.

Run `make update-generator` to use the latest generator and runtime releases.
To test a specific pair, set both versions locally or use the corresponding
inputs on a manual workflow run.

```sh
make update-generator GENERATOR_VERSION=v2.9.0 RUNTIME_VERSION=v1.9.1
```

To validate other SDK changes, including generator security PRs:

```sh
make check
```

Commit `tools/go.mod`, `tools/go.sum`, any SDK dependency changes, and the
regenerated client together. Review changes to the generated public API and
behavior before merging. The HTTP contract tests exercise the wrapper and
generated client together against a local TLS server, including authentication,
FHIR request serialization, search parameters, bundles, and errors.

CI builds and runs tests on Go 1.26.0 before checking regeneration with the tools
toolchain. Dependency updates that require a newer SDK Go version fail that
check; raising the minimum requires an explicit CI and documentation update.
`make update-generator` also preserves the SDK's minimum Go version and runs
the full `make check` validation locally before returning success. An incompatible
generator update fails validation without opening a maintenance PR; the
automation does not adapt the wrapper to hide a generator compatibility failure.

The generator configuration enables `enable-auth-scopes-on-context` to retain
the public `gen.BearerAuthScopes` constant. Use the typed constant as a context
key and `string(gen.BearerAuthScopes)` where a string is required. The HTTP
contract tests also exercise the HTTP-date `Last-Modified` header described in
the upstream spec.

## License

[MIT](LICENSE)
