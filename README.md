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

The grant is delivered as an ACM Policy (`ci/mcm-delivery-policy.yaml`) applied by the Hub install path when the ACM policy API is present. The manifest ships its own `Placement` (`open-cluster-management-global-set/allow-mcm-delivery-rbac`) instead of depending on ACM's built-in `global` Placement object; it selects every cluster in ACM's built-in `global` ManagedClusterSet (all managed clusters, including local-cluster) and tolerates unreachable/unavailable clusters, mirroring the built-in placement's behavior. The policy (`allow-mcm-delivery-rbac`) and its binding live in `open-cluster-management-global-set` next to the Placement (a PlacementBinding can only reference a Placement in its namespace). The config-policy-controller on each selected managed cluster creates and keeps the `kmm-mcm-delivery-<spoke-namespace>` ClusterRole/ClusterRoleBinding granting `klusterlet-work-sa` those two verbs on the spoke namespace. It self-heals on drift and reuses the same object names on reinstall, so it is intentionally not deleted by `cluster-cleanup`. The `namespaces` resource is cluster-scoped, which is why a namespace-scoped grant would not satisfy the admission policy.

After applying the policy, the Hub install path verifies the Placement exists (fails loudly if it does not), waits briefly for placement decisions, prints the selected clusters, **enables the `policyController` addon on each selected cluster** (`klusterletaddonconfig`), and then waits for the `kmm-mcm-delivery-<spoke-namespace>` ClusterRole to appear on the managed cluster — an end-to-end check that the whole delivery chain worked (addon enabled -> config-policy-controller -> ConfigurationPolicy enforced). The addon enablement patches the existing `klusterletaddonconfig` when present; raw-imported clusters that have none get one created (policyController enabled, the other addons disabled, all required spec blocks populated). Any read failure other than NotFound aborts the install instead of guessing, so an already-configured object is never overwritten. The wait fails loudly after `KMM_MCM_RBAC_WAIT_TIMEOUT_MINUTES` (default 15) or is skipped with a warning when the managed cluster kubeconfig is not available in `SHARED_DIR`. This matters because the governance policy-framework addons are disabled by default on clusters registered via the raw import-manifest path, which is exactly why the grant used to never reach the spoke and the VAP kept denying every MCM-applied Module.

Set `KMM_MCM_DELIVERY_SPOKE_NAMESPACE` to target a namespace other than `openshift-kmm`, `KMM_MCM_RBAC=false` to skip applying the policy, or `KMM_MCM_DELIVERY_POLICY_FILE` to point at a different policy manifest. If the ACM policy API is absent at Hub install time, the step logs a warning and skips the grant (managed clusters will retain the pre-grant behavior).
