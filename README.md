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

## Spoke RBAC for hub-to-spoke (MCM) delivery

The `kmm-resource-access` deny-by-default ValidatingAdmissionPolicy is present in current KMM releases (2.5.x, 2.7.x, 2.8.x) and denies `Module`/`BootModuleConfig` create/update for anyone without the matching `manage-kmm-modules`/`manage-kmm-bootmoduleconfigs` permission on the namespace. Hub-to-spoke delivery is applied by the OCM `klusterlet-work-sa` (the identity the klusterlet-agent pod runs as), which does not hold that permission, so without a grant the ManifestWork stays `Applied=False` and the spoke Module is never created.

The grant is delivered in two ways:

1. **Direct grant on the managed cluster (primary in OpenShift CI).** The managed install path applies `ci/mcm-delivery-rbac.yaml` directly with `oc apply`, creating the same `kmm-mcm-delivery-<spoke-namespace>` ClusterRole/ClusterRoleBinding for `klusterlet-work-sa`. In the CI hub-spoke topology the spoke is imported through the raw klusterlet import-manifest path and never receives the policy-framework addons on the hub (only cluster-proxy, work-manager and managed-serviceaccount are delivered), so the ACM Policy can never be enforced on it — the direct grant is what makes hub-to-spoke delivery work there. It is deterministic, idempotent, and does not depend on the ACM addon framework at all.

2. **ACM Policy on the Hub (for clusters with the policy framework).** The Hub install path (`ci/install-kmm` when installing `kernel-module-management-hub`) applies `ci/mcm-delivery-policy.yaml` when the ACM policy API is present. The manifest ships its own `Placement` (`open-cluster-management-global-set/allow-mcm-delivery-rbac`) instead of depending on ACM's built-in `global` Placement object; it selects every cluster in ACM's built-in `global` ManagedClusterSet (all managed clusters, including local-cluster) and tolerates unreachable/unavailable clusters, mirroring the built-in placement's behavior. The policy (`allow-mcm-delivery-rbac`) and its binding live in `open-cluster-management-global-set` next to the Placement (a PlacementBinding can only reference a Placement in its namespace). The config-policy-controller on each selected managed cluster creates and keeps the `kmm-mcm-delivery-<spoke-namespace>` ClusterRole/ClusterRoleBinding granting `klusterlet-work-sa` those two verbs on the spoke namespace. It self-heals on drift and reuses the same object names on reinstall, so it is intentionally not deleted by `cluster-cleanup`. The `namespaces` resource is cluster-scoped, which is why a namespace-scoped grant would not satisfy the admission policy.

The two grants are identical in content and share the same object names, so applying both (direct on the managed cluster plus the ACM Policy on the Hub) is safe and converges. The cleanup target (`make cluster-cleanup`) deletes neither: the spoke-side grant intentionally survives spoke cleanup so pool clusters do not fight the hub-side policy controller (the policy `mustonlyhave`s the same-named objects).

After applying the policy, the Hub install path verifies the Placement exists (fails loudly if it does not), then waits briefly for placement decisions and prints the selected clusters; it only warns (does not fail) when the Placement selects no managed clusters. Set `KMM_MCM_DELIVERY_SPOKE_NAMESPACE` to target a namespace other than `openshift-kmm`, `KMM_MCM_RBAC=false` to skip the grants entirely, or point `KMM_MCM_DELIVERY_POLICY_FILE`/`KMM_MCM_DELIVERY_RBAC_FILE` at different manifests. If the ACM policy API is absent at Hub install time, the step logs a warning and skips the hub-side grant (the direct grant on the managed cluster still applies, and is what unblocks hub-to-spoke delivery).
