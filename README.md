# kmm-ci

CI orchestration and QE test matrix for Kernel Module Management on OpenShift.

This repository owns the independent KMM QA workflows that run on OpenShift
CI. The reusable test implementation remains in
[`eco-gotests`](https://github.com/rh-ecosystem-edge/eco-gotests); this project
provides the QA-specific orchestration, version matrix, and Prow entry points.

## Scope

- Keep KMM pull-request presubmits focused and fast.
- Run independent KMM QA presubmits, postsubmits, and periodics.
- Use the KMM cluster pool through OpenShift CI cluster claims.
- Pin the KMM and eco-gotests revisions used by scheduled QA.
- Keep credentials in OpenShift CI Secret Manager; never store them here.

Hub/Spoke coverage and hardware-specific matrices will be added after the
regular single-cluster KMM baseline is stable.

## Local operator lifecycle

The same lifecycle commands used by the Prow steps can be run against a
configured cluster:

```bash
make cluster-operators
make cluster-cleanup
```

The installer creates a version-specific `kmm-konflux` CatalogSource from the
OCP-specific image in the matching local `releases/releases-*.json` manifest,
then installs KMM through an OLM Subscription. The manifests are bundled into
the CI image so Prow jobs do not need runtime access to internal GitLab. The
namespace, package, channel, release manifest, manifest directory, catalog
image, release-manifest catalog key, and subscription can be overridden with
the corresponding `KMM_*` environment variables. The standard
`kernel-module-management` package uses the `kmm` catalog key; the
`kernel-module-management-hub` package automatically uses `kmmhub`. Set
`KMM_RELEASE_JSON_KEY` explicitly when selecting a different catalog key. If a
local manifest is not available, the installer retains the GitLab URL as a
compatibility fallback for existing local users. The standard package is
installed with an all-namespaces OperatorGroup, while the Hub package is
installed with an OwnNamespace OperatorGroup in `KMM_NAMESPACE`.
