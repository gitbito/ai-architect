# Deploying AI Architect on Amazon EKS with Kustomize

## Overview

Install Bito AI Architect on Amazon EKS from the Kustomize package. You describe your environment in a Kustomize overlay, validate it on your workstation, and apply it to the cluster in stages. This guide covers release 1.10.22.

### What you deploy

| Workload | Kind | Role |
|----|----|----|
| `ai-architect-config` | Deployment | Stores the platform configuration (cis-config) |
| `ai-architect-manager` | Deployment | Manages repositories and indexing (cis-manager) |
| `ai-architect-worker` | Deployment | Runs indexing work (cis-worker) |
| `ai-architect-tracker` | Deployment | Tracks usage |
| `ai-architect-provider` | Deployment | Serves the MCP endpoint `/mcp` |
| `ai-architect-temporal` | StatefulSet | Runs workflows |
| `ai-architect-mysql` | Deployment | MySQL 8.4, only when you choose the bundled database |

### How the deployment works

1.  **The package** holds a `base/` with the platform and a set of optional `components/`. You never edit it.
2.  **Your overlay** is one `kustomization.yaml` in your own Git repository. It points at the package, lists the components you need, and holds your patches and settings.
3.  **The validator** (`validate/validate.sh`) checks the rendered overlay on your workstation. It never contacts a cluster.
4.  **The apply** runs in five stages, so the database schema exists before any service starts:

```
infra  →  pre  →  db  →  app  →  post
```

| Stage | What it applies |
|----|----|
| `infra` | ServiceAccounts, ConfigMaps, volume claims, secret objects, the bundled MySQL |
| `pre` | The preflight checks |
| `db` | The two database schema Jobs |
| `app` | The services, Temporal, Services and Ingresses |
| `post` | Temporal set-up and the post-check |

### Installation at a glance

1.  [Check the prerequisites](#before-you-begin): tools, cluster add-ons, AWS resources.
2.  [Download the package](#download-the-package) from the CDN or GitHub; checking its signature is optional.
3.  [Create your overlay](#create-the-overlay) from the example.
4.  [Provide the secrets](#provide-secrets) the platform reads.
5.  [Set up the database](#set-up-the-database): bundled or your own MySQL.
6.  [Configure storage](#configure-storage) on Amazon EFS.
7.  [Configure ingress](#configure-ingress) for the APIs and `/mcp`.
8.  [Grant Bedrock access](#grant-bedrock-access) through an IAM role (optional).
9.  [Change configuration settings](#configuration-settings): platform settings and sizes in your overlay (optional).
10. [Validate the overlay](#validate-the-overlay).
11. [Deploy](#deploy) with kubectl, Argo CD or Flux.
12. [Verify the deployment](#verify-the-deployment).
13. [Configure the platform](#configure-the-platform): open the console, install the license key, set up the CLI and SSO.
14. [Connect MCP clients](#connect-mcp-clients): reach `/mcp`, choose the access token or SSO, install the connection in coding tools.
15. [Install plugins](#install-plugins): the Slack AI Assistant, the Task Analyzer, or both (optional).

### Choose your options

Each choice maps to one component in your overlay. Decide these before you start.

| Decision | Options | Step |
|----|----|----|
| Secrets | AWS Secrets Manager through `external-secrets`, or a Secret you create yourself | [Provide secrets](#provide-secrets) |
| Database | `bundled-mysql` (MySQL 8.4), or your existing MySQL 8.0 or 8.4 (Amazon RDS, or Aurora MySQL 3 for 8.0) | [Set up the database](#set-up-the-database) |
| Shared storage | `storage-eks` (EFS storage class) or `storage-eks-static` (EFS access points) | [Configure storage](#configure-storage) |
| Ingress | `byo-ingress-community-nginx`, `byo-ingress-f5-nginx` or `byo-ingress-alb` | [Configure ingress](#configure-ingress) |
| Bedrock identity | `irsa`, `pod-identity`, `web-identity`, or none | [Grant Bedrock access](#grant-bedrock-access) |
| Apply tool | `kubectl/apply-stages.sh`, Argo CD or Flux | [Deploy](#deploy) |
| Wingman source | The package's own copy (default), or the bundle image through `wingman-image` (for Argo CD and Flux) | [Create the overlay](#create-the-overlay) |
| Plugins (optional) | Slack AI Assistant, Task Analyzer: either, both, or neither, after the platform | [Install plugins](#install-plugins) |
| Recommended add-ons | `reloader` (restart on secret change), `preflight` (checks before and after), `shared-settings` (settings for plugin packages), `resources` (CPU, memory and volume sizes) | [Create your overlay](#create-the-overlay) |

> [!TIP]
> A typical production set-up: secrets in AWS Secrets Manager, Aurora MySQL, EFS, images in a private registry, and an IAM role for the Bedrock pods. The overlay then lists `external-secrets`, `reloader`, one ingress component, `irsa`, `storage-eks`, `resources`, `preflight` and `shared-settings`, and no database component.

> [!NOTE]
> The Slack AI Assistant and the Task Analyzer plugins ship as their own packages in the platform package's `plugins/` folder, with the Kafka and Redis they share in `plugin-services/`. Install them after the platform: [Install plugins](#install-plugins).

<details>

<summary>Components that must not be combined</summary>

- `irsa`, `pod-identity` and `web-identity`: one only. Each adds the ServiceAccount `bitoarch-bedrock-sa`, so two of them fail the build.
- `storage-eks` and `storage-eks-static`: one only. With both, the build passes and the last one listed wins.
- `byo-ingress-community-nginx`, `byo-ingress-f5-nginx` and `byo-ingress-alb`: one only. With both NGINX components, the build passes and the result is wrong; with `byo-ingress-alb` and an NGINX one, the build fails.

</details>

<details>

<summary>Placeholders used in this guide</summary>

Replace every placeholder, angle brackets included. The namespace in every example is `ai-architect`.

| Placeholder | Meaning |
|----|----|
| `<ACCOUNT_ID>` | Your AWS account ID |
| `<REGION>` | The AWS Region of the cluster, the secret and Bedrock |
| `<CLUSTER>` | The EKS cluster name |
| `<OIDC_PROVIDER>` | The cluster's OIDC issuer without `https://` |
| `<VERSION>` | The package version, for example `1.10.22` |
| `<release>` | The version with dashes, for example `1-10-22`, as used in Job names |
| `<ARCH>` | `amd64` or `arm64` |
| `<YOUR_HOST>` | The host name clients use |
| `<SECRETS_READER_ROLE>` | The IAM role the External Secrets Operator uses |
| `<SECRET_NAME>` | The name of your Secrets Manager secret, when it is not `ai-architect/platform` |
| `<SECRET_REF>` | The secret's name or its full ARN |
| `<SECRET_ARN>` | The full ARN of your Secrets Manager secret, suffix included |
| `<SECRET_ACCOUNT_ID>` | The AWS account that holds the secret, when it is not the cluster's account |
| `<KMS_KEY_ARN>` | The customer-managed KMS key that encrypts the secret |
| `<BEDROCK_ROLE>` | The IAM role cis-manager and cis-worker use for Bedrock |
| `<PULL_SECRET>` | The name of an image pull secret |
| `<LICENSE_SERVER_URL>` | The address of your license server, with `http://` or `https://` |
| `<WORKSPACE_ID>` | Your Bito workspace ID: sign in to [alpha.bito.ai](https://alpha.bito.ai/home/advance-settings) and open **Advanced settings** |
| `<CERTIFICATE_ARN>` | The ARN of the ACM certificate for your host, with `byo-ingress-alb` |
| `<REGISTRY>` | Your container registry, for example `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com` |
| `<EFS_ID>` | Your EFS file system id (`fs-...`) |
| `<AP_DATA>` … `<AP_INSIGHTS>` | The EFS access point id (`fsap-...`) for each volume |
| `<ALLOWED_CIDRS>` | The client address ranges an internet-facing ALB accepts, comma-separated, for example `10.0.0.0/8,192.168.0.0/16` |
| `<GROUP_NAME>` | The name of an ALB group, when Ingresses share one load balancer |
| `<EFS_CLASS>` | The name of your existing EFS storage class |
| `<EBS_CLASS>` | The name of your existing EBS storage class |
| `<EBS_CSI_ROLE>` | The IAM role of the EBS CSI driver |
| `<PROJECT_ID>`, `<TENANT_ID>` | The `projectId` and `tenantId` that the SSO setup returns |
| `<USER>`, `<PASSWORD>` | The user name and password of your container registry |
| `<OLD_VERSION>` | The release you roll back to |
| `<BASTION_HOST>`, `<INSTANCE_ID>`, `<KUBE_CONTEXT>` | Your bastion host, its EC2 instance ID and your kubectl context, where the guide reaches the cluster through them |
| `<POD>`, `<CONTAINER>`, `<JOB>`, `<DEPLOYMENT>`, `<STAGE>`, `<CLAIM>` | The name of the pod, container, Job, Deployment, stage or volume claim that a troubleshooting command looks at |
| `<INTEGRATION_ID>` | The `integration_id` that the Task Analyzer's Jira webhook setup returns |

</details>

## Before you begin

Put these in place before the first apply. Each item comes from the component that needs it, so you only need the rows for the components you chose.

### Tools on your workstation

| Tool | Used for |
|----|----|
| `kubectl` | Building and applying the overlay. Version 1.31 or later (Kustomize v5.1.0 or later); with Argo CD or Flux, the tool's own Kustomize must be v5.1.0 or later. The examples in this guide were built with kubectl 1.35. |
| `yq` v4 (Mike Farah) | The validator. Other programs named `yq` are refused. |
| `bash` | `kubectl/apply-stages.sh`, `validate/validate.sh` and `generate-platform-secret.sh` |
| `openssl` | The random values of the secret |
| `jq` | Creating the Secret from files, and the license and SSO API calls |
| `helm` | Installing the External Secrets Operator, if the cluster has none |
| AWS CLI | IAM roles, the secret, EFS |
| `curl`, `tar` | Downloading and unpacking the package; `gpg` too if you check its signature |

### Cluster add-ons and AWS resources

The package states no minimum Kubernetes version.

| Needed when you use | Install or create | If it is missing |
|----|----|----|
| Every install | The namespace (the package has no Namespace object) | The apply fails. |
| `external-secrets` | External Secrets Operator **0.16.0 or later** | The SecretStore and the ExternalSecret are refused. |
| `external-secrets`, `irsa` | An IAM OIDC provider for the cluster | The SecretStore never becomes ready; the pods get no role. |
| `pod-identity` | The EKS Pod Identity Agent add-on | The pods get no role. |
| `reloader` | Stakater Reloader, watching the namespace | A secret change restarts nothing. |
| An NGINX ingress component | The matching NGINX controller and an IngressClass `nginx` | Nothing answers on the host. |
| `byo-ingress-alb` | The AWS Load Balancer Controller at a release that supports `transforms` (v3.0.0 does), an IngressClass `alb`, subnets tagged for load balancers, and an ACM certificate for the host | Nothing answers on the host; without a valid certificate there is no HTTPS listener. |
| A storage component | The Amazon EFS CSI driver; an EFS file system with a mount target in every zone your nodes use; NFS (TCP 2049) allowed from the nodes | Claims stay `Pending`, or pods stay in `ContainerCreating`. |
| `bundled-mysql` | The Amazon EBS CSI driver, and a storage class `gp3` with `storage-eks`, or an EBS class of your own ([MySQL volume on EBS](#mysql-volume-on-ebs)) | MySQL's claim stays `Pending`. |
| A private registry | The package's images copied to it, digests kept, `docker.io/library/mysql` among them even with an existing database ([Container images](#container-images)) | Pods cannot pull. |

### Network access

The package ships no NetworkPolicy. If you restrict egress, allow HTTPS:

- from the External Secrets Operator to AWS STS and Secrets Manager;
- from cis-manager and cis-worker to the Bedrock runtime endpoint of your Region, and to STS when they use an IAM role;
- from the services to the Bito hosts listed in `base/infra/platform.env`.

### Pod Security

Every pod and Job runs as a user that is not root (uid 1000; the bundled MySQL as 999), cannot gain privileges and drops every capability, so a namespace that enforces the `restricted` Pod Security level accepts them. To enforce it, label the namespace when you create it ([Deploy](#deploy)).

> [!IMPORTANT]
> No pod runs as root to fix an owner, so the shared volumes must let uid 1000 create its directories ([Configure storage](#configure-storage)). A container or patch you add should keep `runAsNonRoot`, `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]`.

### Node autoscalers (Karpenter)

A cluster autoscaler that consolidates nodes, such as Karpenter, moves pods to other nodes when it removes one. The package marks the two pods that must not move that way with `karpenter.sh/do-not-disrupt: "true"`:

- the bundled MySQL: one replica on a `ReadWriteOnce` volume, which every service uses. While it moves, the services lose their database and restart;
- cis-worker: an indexing run on it would be cut off.

Karpenter still replaces these pods when their node expires or is drained by hand. The Kafka and Redis pods of the plugin services carry no such annotation; add it from your overlay if your autoscaler moves them.

A removed node also takes the pods of finished Jobs with it, and their logs. The package's Jobs therefore keep a copy of their log on the data volume ([Deploy](#deploy), "If the run stops").

## Download the package

Bito publishes one package per release and node architecture, on its CDN and on GitHub. Both carry the same files.

### Download

Pick the architecture of the nodes that run cis-manager and cis-worker.

#### From the CDN

Packages are published under `https://kustomize.bito.ai/bito-ai-architect/<VERSION>/`.

```bash
curl -fLO https://kustomize.bito.ai/bito-ai-architect/<VERSION>/bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz
```

<details>

<summary>Check the signature (optional)</summary>

Download the detached signature and verify the package against it:

```bash
curl -fLO https://kustomize.bito.ai/bito-ai-architect/<VERSION>/bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz.asc
gpg --verify bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz.asc bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz
```

You need Bito's public signing key for this check. Ask Bito for it.

</details>

**OR**

#### From GitHub

Each release of [gitbito/ai-architect](https://github.com/gitbito/ai-architect/releases) carries the packages as assets, tagged with the version. Take the asset whose name contains `kustomize`; `bito-ai-architect-<VERSION>.tar.gz` is a different installer.

```bash
curl -fLO https://github.com/gitbito/ai-architect/releases/download/<VERSION>/bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz
```

<details>

<summary>Why the architecture matters</summary>

Wingman, the agent that cis-manager and cis-worker start, is built per architecture. A package for `<ARCH>` pins `ai-architect-manager` and `ai-architect-worker` to nodes labelled `kubernetes.io/arch=<ARCH>`. All other images are multi-architecture, so the other pods run on either.

</details>

> [!NOTE]
> In release 1.10.22 the arm64 package carries no plugins, so [Install plugins](#install-plugins) applies to the amd64 package only. The plugins come back to arm64 once their images are multi-architecture again.

### Unpack next to your overlay

Keep the package unchanged in your Git repository. An upgrade then replaces one folder.

```bash
mkdir -p aiarchitect && tar -xzf bito-ai-architect-kustomize-<VERSION>-<ARCH>.tar.gz -C aiarchitect
```

```
aiarchitect/
├── bito-ai-architect-kustomize-<VERSION>-<ARCH>/   # the package, never edited
└── overlays/
    └── prod/
        └── kustomization.yaml                      # your overlay (next step)
```

<details>

<summary>What is in the package</summary>

| Path | Contents |
|----|----|
| `base/` | The platform: `infra/` (with the default sizes in `resources.env`), `db/` (schema Jobs), `app/` (five Deployments, Temporal, Services, two Ingresses), `post/` (Temporal post-deploy Job) |
| `components/` | The optional pieces, each with a `README.md` |
| `examples/overlays/eks-prod/` | A working overlay for EKS, with a README |
| `kubectl/` | `apply-stages.sh`, `seed-wingman.sh` (optional, for Argo CD and Flux: see [Choose where Wingman comes from](#choose-where-wingman-comes-from)) and the README |
| `argocd/`, `flux/` | Examples for Argo CD and Flux |
| `validate/` | `validate.sh` and its README |
| `plugins/` | The plugin packages, one folder each, and `get-plugin.sh` ([Install plugins](#install-plugins)) |
| `plugin-services/` | Kafka and Redis for the plugins |
| `bitoarch-cli/` | The commands-only `bitoarch` CLI (preview), ready to run: `bitoarch-cli/scripts/bitoarch.sh` |
| `docs/database-grants.sql` | Databases, accounts and grants for an existing MySQL |
| `contract.yaml` | Known setting keys, credential rule, Secret keys and images; read by the validator |
| `images.yaml` | Every image with its tag and digest |
| `UPGRADE-NOTES.md` | What changed since the previous release |

Every object carries the labels `ai-architect.bito.ai/stage` (`infra`, `pre`, `db`, `app`, `post`) and `app.kubernetes.io/version`. Job names include the version, for example `ai-architect-db-migrate-1-10-22`.

</details>

## Create the overlay

The overlay is the only file you edit. It points at the package, lists your components, and collects the patches from the following steps.

### Copy the example overlay

```bash
mkdir -p aiarchitect/overlays/prod
cp aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/examples/overlays/eks-prod/kustomization.yaml aiarchitect/overlays/prod/
```

In the package, the example sits in `examples/overlays/eks-prod/`, so its paths start with `../../../`: three folders up, to the package root. Your copy sits in `aiarchitect/overlays/prod/`, next to the package, so its paths must point into the package folder instead:

```yaml
# In the copied file
- ../../../base
# becomes
- ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/base
```

This command changes every such prefix in the copy (macOS and Linux `sed`):

```bash
sed -i.bak 's#\.\./\.\./\.\./#../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/#g' aiarchitect/overlays/prod/kustomization.yaml && rm aiarchitect/overlays/prod/kustomization.yaml.bak
```

Then edit the copy:

1.  Set `namespace: ai-architect` (or your namespace).
2.  Do not set `namePrefix` or `nameSuffix`.

### List your components

Keep this order and remove the lines you do not use.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/bundled-mysql          # bundled database only; before storage
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/reloader
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-community-nginx   # or byo-ingress-f5-nginx, or byo-ingress-alb
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/irsa                    # or pod-identity, or web-identity; optional
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/storage-eks             # or storage-eks-static
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/wingman-image           # Wingman from the bundle image; Argo CD and Flux
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/resources               # CPU, memory and volume sizes
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/preflight
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/shared-settings         # after any component of yours that changes bitoarch-env-all
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/ordering-argocd         # Argo CD only; always last
```

> [!NOTE]
> A component patches only what the base and the components listed before it contain. That is why `bundled-mysql` comes before `storage-eks`, and `preflight` and the F5 component come before `ordering-argocd`.

### Choose where Wingman comes from

cis-manager and cis-worker run Wingman from the volume `bitoarch-wingman`. The Wingman seed Job `ai-architect-wingman-seed-<release>` fills it in stage `infra`, from one of two sources:

#### From the package (default)

Leave `wingman-image` out of `components:`.

The package carries Wingman for its architecture in `wingman/<ARCH>/`. The seed Job runs busybox and waits up to ten minutes for that copy; `kubectl/apply-stages.sh` streams it in after stage `infra`, through `kubectl exec`. No other image is pulled, so the bundle image needs no copy to your registry.

**You need:** the right to exec into pods in the namespace (`pods/exec`) for whoever runs `apply-stages.sh`.

<details>

<summary>With Argo CD or Flux</summary>

Neither tool streams the copy. After each sync that creates a new seed Job, run this from the package folder:

```bash
bash kubectl/seed-wingman.sh ../overlays/prod ai-architect
```

It does nothing when the seed Job has already completed. A seed Job that gets no copy within ten minutes fails; delete it and run the command again. The bundle image avoids this step.

</details>

**OR**

#### From the bundle image

Add the component. The seed Job then runs the bundle image `docker.io/bitoai/ai-architect-wingman-bundle`, which holds the same Wingman build, and nothing is streamed. Use it when Argo CD or Flux applies the overlay.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  # ... your other components
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/wingman-image
```

**You need:** the bundle image pullable by the cluster. Its entry in `images.yaml` carries `component: components/wingman-image`; copy it to your registry with the other images ([Container images](#container-images)). One tag holds amd64 and arm64; the seed Job runs on the package's architecture, as cis-manager and cis-worker do.

<details>

<summary>Switch the source later</summary>

Add or remove the one line. Both sources copy the same Wingman build, so a switch changes nothing already on the volume. It takes effect at the next release, whose seed Job has a new name. To switch within a release, delete its seed Job before you apply:

```bash
kubectl -n ai-architect delete job ai-architect-wingman-seed-<release>
```

</details>

### Where your changes go

| Change | Where in the overlay | Guide |
|----|----|----|
| Role ARNs, Region, host names, volume ids | `patches:` | The following steps give each patch. |
| Platform settings (license, console, log level, …) | `configMapGenerator` entry `bitoarch-env-all` | [Configuration settings](#configuration-settings) |
| CPU and memory of a service, size of a volume | `configMapGenerator` entry `bitoarch-resources` | [Resources](#resources) |
| Image registry | `images:` | [Container images](#container-images) |
| Credentials | Never in the overlay | [Provide secrets](#provide-secrets) |

A finished overlay is shown in [Complete overlay example](#complete-overlay-example).

### Create the namespace

The secrets, the TLS Secret and the pull secret of the next steps go into the namespace, so create it now:

```bash
kubectl create namespace ai-architect
```

<details>

<summary>Optional: enforce the restricted Pod Security level</summary>

Every pod of the package meets the `restricted` level, the plugins' pods included. Run the label with `--dry-run=server` first; it names every running pod that would not pass. Then label the namespace:

```bash
kubectl label --dry-run=server namespace ai-architect pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
kubectl label namespace ai-architect pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
```

Pods you add to the namespace yourself, sidecars or init containers a service mesh injects, and debug pods must meet it as well. A pod the namespace refuses is never created, so the wait for its rollout or Job stops only at the stage's time limit and names no pod; `kubectl -n ai-architect get events` shows the refusal.

</details>

## Provide secrets

The pods read one Kubernetes Secret, `bitoarch-secrets`. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`. The steps to create the secret, the role or the policies are collapsed under each setup, for when you need them.

> [!IMPORTANT]
> The four AWS Secrets Manager setups need the **External Secrets Operator 0.16.0 or later** in the cluster. Only **Create the Secret yourself** works without it.

<details>

<summary>Check or install the External Secrets Operator</summary>

Check that it runs and serves the `v1` API:

```bash
kubectl get pods -A -l app.kubernetes.io/name=external-secrets
kubectl get crd secretstores.external-secrets.io -o jsonpath='{.spec.versions[*].name}{"\n"}'
```

The second command must list `v1`. To install it with Helm:

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets --namespace external-secrets --create-namespace
```

See [Getting started](https://external-secrets.io/latest/introduction/getting-started/) in the operator's documentation for other options.

</details>

### Choose your setup

| Your environment | Setup |
|----|----|
| The secret is named `ai-architect/platform`, in the cluster's AWS account. The operator reads it with an IAM role. | **Secret by name** |
| The secret has another name, or you want to reference it by its ARN. Same account. | **Secret by ARN or custom name** |
| The secret is in a different AWS account. | **Secret in another account** |
| The cluster has no IAM OIDC provider (for example EKS Pod Identity only). The operator signs in with its own AWS credentials. | **No IAM OIDC provider** |
| You manage `bitoarch-secrets` yourself, with Vault, Sealed Secrets or `kubectl`. | **Create the Secret yourself** |

### Add it to your overlay

#### Secret by name

Component `external-secrets` reads the secret `ai-architect/platform` with an IAM role and writes `bitoarch-secrets`.

**You need:** the External Secrets Operator 0.16.0 or later in the cluster, the ARN of the role the operator uses, and the secret's Region.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets

patches:
  # The IAM role the operator assumes to read the secret
  - target:
      kind: ServiceAccount
      name: bitoarch-external-secrets
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  # The Region of the secret
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
```

##### With the bundled MySQL, also add

Only when `bundled-mysql` is in `components:`. It maps the root password, which the component does not map by default.

Add these entries to the lists your overlay already has: don't start a second `patches:` key, or the parser keeps only one list.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      group: external-secrets.io
      kind: ExternalSecret
      name: bitoarch-secrets
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: ai-architect/platform
            property: mysql-root-password
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1|<[A-Z_]+>'
```

No output means the package's placeholder role and Region are replaced, and no `<PLACEHOLDER>` from this guide is left. If your Region is `us-east-1`, read the matching lines instead.

<details>

<summary>Create the secret</summary>

The package's script writes the secret document. By default it prepares it for the bundled MySQL; add `--external-db` for your own MySQL server. Run with `--help` for all options.

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets/example-secret
bash generate-platform-secret.sh --output ~/platform-secret.json
```

Replace every `REPLACE_ME` in `~/platform-secret.json`, then create the secret and delete the file:

```bash
aws secretsmanager create-secret --region <REGION> --name ai-architect/platform --secret-string "file://$HOME/platform-secret.json"
rm -f ~/platform-secret.json ~/platform-secret.json.backup-*
```

The keys the secret must hold are listed in the **Secret keys** table under [Reference](#reference) in this step.

</details>

<details>

<summary>Create the IAM role</summary>

1.  Find the cluster's OIDC issuer. If the cluster has no IAM OIDC provider yet, create one for it, for example with `eksctl utils associate-iam-oidc-provider --cluster <CLUSTER> --region <REGION> --approve`.

```bash
aws eks describe-cluster --name <CLUSTER> --region <REGION> --query "cluster.identity.oidc.issuer" --output text
```

2.  Create `<SECRETS_READER_ROLE>` with this trust policy:

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:ai-architect:bitoarch-external-secrets",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy. If the secret uses a customer-managed KMS key, also allow `kms:Decrypt` on that key.

*File:* `permission-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:ai-architect/platform-??????"
  }]
}
```

</details>

<details>

<summary>If the SecretStore is not ready</summary>

Without the role, its trust policy or a network path to AWS, the SecretStore never becomes ready, `bitoarch-secrets` is not created, and no pod starts. Check:

- The subject in the trust policy names namespace `ai-architect` and ServiceAccount `bitoarch-external-secrets` exactly.
- The token's `iss` equals the IAM OIDC provider's URL exactly, and the provider's audiences include `sts.amazonaws.com`.
- The SecretStore's Region is the secret's Region.

```bash
kubectl -n ai-architect describe secretstore bitoarch-secrets-store
```

</details>

**OR**

#### Secret by ARN or custom name

Component `external-secrets` reads your secret, by its name or its full ARN, with an IAM role and writes `bitoarch-secrets`.

**You need:** the External Secrets Operator 0.16.0 or later in the cluster, the ARN of the role the operator uses, the secret's Region, and the secret's name or ARN (`<SECRET_REF>`).

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets

patches:
  # The IAM role the operator assumes to read the secret
  - target:
      kind: ServiceAccount
      name: bitoarch-external-secrets
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  # The Region of the secret
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>

# The secret to read: its name or full ARN
configMapGenerator:
  - name: platform-secret-ref
    literals:
      - key=<SECRET_REF>
    options:
      disableNameSuffixHash: true
      annotations:
        config.kubernetes.io/local-config: "true"   # build only, never applied

replacements:
  - source:
      kind: ConfigMap
      name: platform-secret-ref
      fieldPath: data.key
    targets:
      - select:
          group: external-secrets.io
          kind: ExternalSecret
          name: bitoarch-secrets
        fieldPaths:
          - spec.data.*.remoteRef.key
```

The `replacements` block writes `<SECRET_REF>` into `remoteRef.key` of every entry of the ExternalSecret. If your overlay already has `patches:`, `configMapGenerator:` or `replacements:`, add these entries to the existing lists.

##### With the bundled MySQL, also add

Only when `bundled-mysql` is in `components:`. The `replacements` block above also sets this entry's `key`.

Add these entries to the lists your overlay already has: don't start a second `patches:` key, or the parser keeps only one list.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      group: external-secrets.io
      kind: ExternalSecret
      name: bitoarch-secrets
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: <SECRET_REF>
            property: mysql-root-password
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1|<[A-Z_]+>'
kubectl kustomize aiarchitect/overlays/prod | grep -c 'key: ai-architect/platform'
```

The first prints nothing, the second prints `0`: every entry reads your secret.

<details>

<summary>Create the secret</summary>

The package's script writes the secret document. By default it prepares it for the bundled MySQL; add `--external-db` for your own MySQL server. Run with `--help` for all options.

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets/example-secret
bash generate-platform-secret.sh --output ~/platform-secret.json
```

Replace every `REPLACE_ME` in `~/platform-secret.json`, then create the secret under your name and delete the file. `create-secret` prints the secret's ARN.

```bash
aws secretsmanager create-secret --region <REGION> --name <SECRET_NAME> --secret-string "file://$HOME/platform-secret.json"
rm -f ~/platform-secret.json ~/platform-secret.json.backup-*
```

To read the ARN of an existing secret:

```bash
aws secretsmanager describe-secret --region <REGION> --secret-id <SECRET_NAME> --query ARN --output text
```

</details>

<details>

<summary>Create the IAM role</summary>

1.  Find the cluster's OIDC issuer. If the cluster has no IAM OIDC provider yet, create one for it, for example with `eksctl utils associate-iam-oidc-provider --cluster <CLUSTER> --region <REGION> --approve`.

```bash
aws eks describe-cluster --name <CLUSTER> --region <REGION> --query "cluster.identity.oidc.issuer" --output text
```

2.  Create `<SECRETS_READER_ROLE>` with this trust policy:

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:ai-architect:bitoarch-external-secrets",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy, with your secret's ARN. If the secret uses a customer-managed KMS key, also allow `kms:Decrypt` on that key.

*File:* `permission-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "<SECRET_ARN>"
  }]
}
```

</details>

<details>

<summary>Several installs in one AWS account</summary>

Give each install its own secret, so each has its own `encryption-key`, service keys and database passwords.

1.  Run the script once per install with its own file, for example `--output ~/team-a.json`, and create one secret per install, for example `ai-architect/team-a/platform`.
2.  In each install's overlay, set `<SECRET_REF>` to that install's secret.
3.  Give each install its own role: the trust policy's subject in that install's namespace, the permission policy limited to that install's secret.

</details>

<details>

<summary>If the SecretStore is not ready</summary>

Without the role, its trust policy or a network path to AWS, the SecretStore never becomes ready, `bitoarch-secrets` is not created, and no pod starts. Check:

- The subject in the trust policy names namespace `ai-architect` and ServiceAccount `bitoarch-external-secrets` exactly.
- The token's `iss` equals the IAM OIDC provider's URL exactly, and the provider's audiences include `sts.amazonaws.com`.
- The SecretStore's Region is the secret's Region, also when `<SECRET_REF>` is an ARN.
- The role's permission policy names the same secret as `<SECRET_REF>`.

```bash
kubectl -n ai-architect describe secretstore bitoarch-secrets-store
```

</details>

**OR**

#### Secret in another account

Component `external-secrets` reads a secret held in another AWS account, `<SECRET_ACCOUNT_ID>`, with an IAM role of the cluster's account. A name only resolves in the role's own account, so the secret is referenced by its full ARN.

**You need:** the External Secrets Operator 0.16.0 or later in the cluster, the ARN of the role the operator uses, the secret's full ARN, and the secret's Region.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets

patches:
  # The IAM role the operator assumes to read the secret
  - target:
      kind: ServiceAccount
      name: bitoarch-external-secrets
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  # The Region of the secret
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>

# The secret to read: its full ARN
configMapGenerator:
  - name: platform-secret-ref
    literals:
      - key=<SECRET_ARN>
    options:
      disableNameSuffixHash: true
      annotations:
        config.kubernetes.io/local-config: "true"   # build only, never applied

replacements:
  - source:
      kind: ConfigMap
      name: platform-secret-ref
      fieldPath: data.key
    targets:
      - select:
          group: external-secrets.io
          kind: ExternalSecret
          name: bitoarch-secrets
        fieldPaths:
          - spec.data.*.remoteRef.key
```

If your overlay already has `patches:`, `configMapGenerator:` or `replacements:`, add these entries to the existing lists.

##### With the bundled MySQL, also add

Only when `bundled-mysql` is in `components:`. The `replacements` block above also sets this entry's `key`.

Add these entries to the lists your overlay already has: don't start a second `patches:` key, or the parser keeps only one list.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      group: external-secrets.io
      kind: ExternalSecret
      name: bitoarch-secrets
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: <SECRET_ARN>
            property: mysql-root-password
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1|<[A-Z_]+>'
kubectl kustomize aiarchitect/overlays/prod | grep -c 'key: ai-architect/platform'
```

The first prints nothing, the second prints `0`.

<details>

<summary>Set up cross-account access</summary>

Do step 1 first, then create the secret and the IAM role below, then steps 2 and 3: AWS refuses a resource policy or key policy whose principal role does not exist yet.

1.  In the secret's account, encrypt the secret with a customer-managed KMS key `<KMS_KEY_ARN>`. The default key `aws/secretsmanager` cannot be used from another account.
2.  Attach a resource policy to the secret that lets your role read it:

*File:* `secret-resource-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>" },
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "*"
  }]
}
```

```bash
aws secretsmanager put-resource-policy --region <REGION> --secret-id <SECRET_ARN> --resource-policy file://secret-resource-policy.json
```

3.  In the key policy of `<KMS_KEY_ARN>`, allow the same role `kms:Decrypt`.

</details>

<details>

<summary>Create the secret</summary>

The package's script writes the secret document. By default it prepares it for the bundled MySQL; add `--external-db` for your own MySQL server. Run with `--help` for all options.

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets/example-secret
bash generate-platform-secret.sh --output ~/platform-secret.json
```

Replace every `REPLACE_ME` in `~/platform-secret.json`. In the secret's account, create the secret with the customer-managed key, then delete the file. `create-secret` prints the secret's ARN.

```bash
aws secretsmanager create-secret --region <REGION> --name <SECRET_NAME> --kms-key-id <KMS_KEY_ARN> --secret-string "file://$HOME/platform-secret.json"
rm -f ~/platform-secret.json ~/platform-secret.json.backup-*
```

</details>

<details>

<summary>Create the IAM role</summary>

In the cluster's account `<ACCOUNT_ID>`:

1.  Find the cluster's OIDC issuer. If the cluster has no IAM OIDC provider yet, create one for it, for example with `eksctl utils associate-iam-oidc-provider --cluster <CLUSTER> --region <REGION> --approve`.

```bash
aws eks describe-cluster --name <CLUSTER> --region <REGION> --query "cluster.identity.oidc.issuer" --output text
```

2.  Create `<SECRETS_READER_ROLE>` with this trust policy:

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:ai-architect:bitoarch-external-secrets",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy:

*File:* `permission-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "<SECRET_ARN>" },
    { "Effect": "Allow", "Action": "kms:Decrypt", "Resource": "<KMS_KEY_ARN>" }
  ]
}
```

</details>

<details>

<summary>If the SecretStore is not ready</summary>

Check, in this order: the role's trust policy (subject `system:serviceaccount:ai-architect:bitoarch-external-secrets`), the role's permission policy, the secret's resource policy, the KMS key policy, and that the SecretStore's Region is the secret's Region.

```bash
kubectl -n ai-architect describe secretstore bitoarch-secrets-store
```

</details>

**OR**

#### No IAM OIDC provider

Component `external-secrets` reads the secret with the External Secrets Operator's own AWS credentials, for clusters without an IAM OIDC provider, such as EKS Pod Identity only. No role is set on the package's ServiceAccount.

**You need:** the External Secrets Operator 0.16.0 or later in the cluster, with AWS credentials allowed to read the secret, and the secret's Region.

> [!IMPORTANT]
> The operator's own credentials serve every SecretStore in the cluster that has no `auth` block, not only this namespace's.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets

patches:
  # Sign in with the operator's own credentials
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: remove
        path: /spec/provider/aws/auth
  # No role on the package's ServiceAccount
  - target:
      kind: ServiceAccount
      name: bitoarch-external-secrets
    patch: |-
      - op: remove
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
  # The Region of the secret
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
```

The secret is read as `ai-architect/platform`. For another name or an ARN, also add the `configMapGenerator` and `replacements` blocks of **Secret by ARN or custom name**.

##### With the bundled MySQL, also add

Only when `bundled-mysql` is in `components:`.

Add these entries to the lists your overlay already has: don't start a second `patches:` key, or the parser keeps only one list.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      group: external-secrets.io
      kind: ExternalSecret
      name: bitoarch-secrets
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: ai-architect/platform
            property: mysql-root-password
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1|serviceAccountRef|<[A-Z_]+>'
```

No output means the Region is set and the SecretStore uses the operator's own credentials.

<details>

<summary>Give the operator access to the secret</summary>

The operator runs in its own namespace, usually `external-secrets`, with its own ServiceAccount. Give that ServiceAccount a role with this permission policy, for example with an EKS Pod Identity association. If the secret uses a customer-managed KMS key, also allow `kms:Decrypt` on that key.

*File:* `permission-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:ai-architect/platform-??????"
  }]
}
```

</details>

<details>

<summary>Create the secret</summary>

The package's script writes the secret document. By default it prepares it for the bundled MySQL; add `--external-db` for your own MySQL server. Run with `--help` for all options.

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets/example-secret
bash generate-platform-secret.sh --output ~/platform-secret.json
```

Replace every `REPLACE_ME` in `~/platform-secret.json`, then create the secret and delete the file:

```bash
aws secretsmanager create-secret --region <REGION> --name ai-architect/platform --secret-string "file://$HOME/platform-secret.json"
rm -f ~/platform-secret.json ~/platform-secret.json.backup-*
```

</details>

**OR**

#### Create the Secret yourself

No component. You create `bitoarch-secrets` in the namespace with your own tooling, such as Vault, Sealed Secrets or `kubectl`.

##### Add to your overlay

Nothing. Leave `external-secrets` out of `components:`.

> [!IMPORTANT]
> Do not put the Secret into the overlay. The validator fails any Secret object that carries data (check V6).

##### Before the first apply

Create `bitoarch-secrets` in namespace `ai-architect` with every key listed in the **Secret keys** table under [Reference](#reference) in this step. The seven keys that may be empty must still exist. With the bundled MySQL, also add `mysql-root-password`.

<details>

<summary>Create it with kubectl</summary>

The package's script writes every key into one JSON file, with random values. By default it prepares it for the bundled MySQL; add `--external-db` for your own MySQL server.

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets/example-secret
bash generate-platform-secret.sh --output ~/platform-secret.json
```

Replace every `REPLACE_ME` in `~/platform-secret.json`, then create the Secret from it and delete the files. This needs `jq`.

```bash
(umask 077 && rm -rf ~/platform-secret && mkdir ~/platform-secret && jq -r 'keys[]' ~/platform-secret.json | while read -r k; do jq -j --arg k "$k" '.[$k]' ~/platform-secret.json > ~/platform-secret/"$k"; done)
kubectl -n ai-architect create secret generic bitoarch-secrets --from-file="$HOME/platform-secret/"
rm -rf ~/platform-secret ~/platform-secret.json ~/platform-secret.json.backup-*
```

Each key becomes one file, so a value that spans several lines, such as a `git-app-private-key`, keeps its line breaks.

</details>

### Reference

<details>

<summary>Secret keys</summary>

Every key of `bitoarch-secrets` must exist. Seven may be empty: the five Git keys after `git-provider`, `bito-license-key` and `xmcp-sso-tenant-key`.

| Key | Value |
|----|----|
| `mysql-host`, `mysql-port` | Database host and port. Bundled MySQL: `ai-architect-mysql`, `3306`. |
| `mysql-database` | Must be `code_intelligence`. |
| `mysql-user`, `mysql-password` | Application account. Bundled MySQL: user `cis_user`. |
| `mysql-migrate-user`, `mysql-migrate-password` | Migration account. Bundled MySQL: `root` and the root password. |
| `temporal-mysql-user`, `temporal-mysql-password` | Temporal's account. |
| `bito-api-key` | The Bito API key issued for your workspace. |
| `cis-config-api-key`, `cis-manager-api-key`, `jwt-secret`, `mcp-access-token` | Random values. |
| `encryption-key` | 32 random bytes, URL-safe base64, no padding. **Never change it after the first install.** |
| `git-provider` | `github`, `gitlab`, `bitbucket`, `azure-devops` or `local`. Must not be empty. |
| `git-access-token`, `git-auth-type`, `git-app-id`, `git-installation-id`, `git-app-private-key` | May be empty. |
| `bito-license-key` | Empty, unless Bito issued you an offline license key. |
| `xmcp-sso-tenant-key` | Empty without single sign-on. |
| `mysql-root-password` | Only with the bundled MySQL. |

The script `generate-platform-secret.sh` generates the random values. By hand:

```bash
openssl rand -base64 32 | tr -d '\n'                     # cis-config-api-key, cis-manager-api-key, jwt-secret, mcp-access-token
openssl rand 32 | base64 | tr '+/' '-_' | tr -d '=\n'    # encryption-key
```

`platform-secret.example.json`, next to the script, shows the document with a placeholder for every value.

</details>

<details>

<summary>Which pod reads which key</summary>

- The database host and port: every service, Temporal, both schema Jobs and the preflight.
- `mysql-user`, `mysql-password`: config, manager, provider, tracker and worker.
- The migration account: the two schema Jobs and the preflight.
- `bito-api-key`, `encryption-key`: the five services.
- `cis-config-api-key`: config. `cis-manager-api-key`: manager and worker. `jwt-secret`: provider.
- `mcp-access-token`: the five services, as `BITO_MCP_ACCESS_TOKEN` and `CIS_AUTH_TOKEN`. It is stored once.
- `bito-license-key`: config, manager and worker, as `BITO_LICENSE_KEY`.
- `xmcp-sso-tenant-key`: the provider, as `XMCP_SSO_TENANT_KEY`.

The preflight requires every key to exist and, apart from the seven that may be empty, to hold a value. It refuses a line break in the nine database keys.

</details>

<details>

<summary>Role ARN and secret ARN</summary>

|  | Role ARN | Secret ARN |
|----|----|----|
| Identifies | **Who** reads the secret: the IAM role the operator assumes | **What** is read: the Secrets Manager secret |
| Example | `arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>` | `arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:ai-architect/platform-AbC123` |
| Set in | The annotation `eks.amazonaws.com/role-arn` of the ServiceAccount `bitoarch-external-secrets` | `remoteRef.key` of the ExternalSecret `bitoarch-secrets`, through the `replacements` block |

</details>

<details>

<summary>The optional Secret bitoarch-env-secrets</summary>

The six workloads also load a Secret named `bitoarch-env-secrets` whole, when it exists. The package puts no key in it and does not create it.

Use it for a variable your install has to add as a secret: create the Secret yourself, or add your own ExternalSecret for it to your overlay. A key in it replaces the same key of `bitoarch-env-all`. A variable a service already reads from `bitoarch-secrets` keeps that value.

</details>

## Set up the database

The platform needs MySQL with three databases: `code_intelligence`, `temporal` and `temporal_visibility`. The bundled MySQL is 8.4; your own MySQL can be 8.0 or 8.4. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`. The steps to prepare the database are collapsed under each setup.

### Choose your setup

| Your environment | Setup |
|----|----|
| No database of your own. MySQL runs in the namespace. | **Bundled MySQL** |
| Your own MySQL 8.0 or 8.4, such as Amazon RDS or Aurora, reached without TLS. | **Existing database** |

### Add it to your overlay

#### Bundled MySQL

Component `bundled-mysql` runs MySQL 8.4 in the namespace as `ai-architect-mysql` on port 3306, with a 10Gi `ReadWriteOnce` claim. The image is the official `docker.io/library/mysql:8.4`, run as its `mysql` account (uid and gid 999), not as root. MySQL creates the databases and accounts on the first start of an empty volume.

MySQL cannot go back from 8.4 to 8.0 in place, and no release goes back over a newer schema. Take a dump before every upgrade; it is the way back ([Day-2 operations](#day-2-operations)).

**You need:** a storage class for the claim: the cluster's default, or `gp3` through `storage-eks` ([Configure storage](#configure-storage)).

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/bundled-mysql   # before storage-eks
```

If you use `storage-eks`, list `bundled-mysql` before it, so `storage-eks` can set `gp3` on the MySQL claim.

##### With AWS Secrets Manager, also add

Only when `external-secrets` is in `components:`, and only if you did not already add this patch in [Provide secrets](#provide-secrets): adding it twice gives a duplicate `secretKey`. It maps the root password, which that component does not map by default. Without it, MySQL stays in `CreateContainerConfigError`.

Add these entries to the lists your overlay already has: don't start a second `patches:` key, or the parser keeps only one list.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      group: external-secrets.io
      kind: ExternalSecret
      name: bitoarch-secrets
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: ai-architect/platform
            property: mysql-root-password
```

> [!IMPORTANT]
> MySQL reads the database values only on the first start of an empty volume. Changing a password in the secret later does not change the account in MySQL, and the services then cannot sign in. Backup and restore are not part of the package.

<details>

<summary>Values in your secret</summary>

`generate-platform-secret.sh` writes these values by default, with random passwords ([Provide secrets](#provide-secrets)).

| Property | Value |
|----|----|
| `mysql-host` | `ai-architect-mysql` |
| `mysql-port` | `3306` |
| `mysql-database` | `code_intelligence` (do not change) |
| `mysql-user` | `cis_user` (do not change) |
| `mysql-password`, `temporal-mysql-user`, `temporal-mysql-password`, `mysql-root-password` | Your choice |
| `mysql-migrate-user` | `root` |
| `mysql-migrate-password` | The root password |

</details>

**OR**

#### Existing database

No database component. The services find the database through `mysql-host` and `mysql-port` in `bitoarch-secrets`.

**You need:** the three databases and accounts on your server, and their values in your secret.

##### Add to your overlay

Nothing. Leave `bundled-mysql` out of `components:`.

> [!IMPORTANT]
> TLS to the database is not supported in this release: every pod connects without TLS, so the database must accept non-TLS connections from the pods. A parameter group with `require_secure_transport=ON` refuses them.

<details>

<summary>Create the databases and accounts</summary>

Ask your DBA to run `docs/database-grants.sql` from the package once, as an administrator. Replace each `<placeholder>`, angle brackets included, with a quoted value. Each `<...-host>` is where that account connects from, for example `10.0.%`; with the Amazon VPC CNI, pods use addresses from the VPC subnets.

| Account | Rights |
|----|----|
| `<mysql-user>` | `SELECT, INSERT, UPDATE, DELETE, CREATE` on `code_intelligence` |
| `<mysql-migrate-user>` | `SELECT, INSERT, CREATE, REFERENCES, INDEX, ALTER` on `code_intelligence`; `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER` on `temporal` and `temporal_visibility` |
| `<temporal-mysql-user>` | `SELECT, INSERT, UPDATE, DELETE` on `temporal` and `temporal_visibility` |

</details>

<details>

<summary>Values in your secret</summary>

`generate-platform-secret.sh --external-db` leaves these as `REPLACE_ME` ([Provide secrets](#provide-secrets)).

| Property | Value |
|----|----|
| `mysql-host` | Your server's host name or IP, for example `mydb.abc123.<REGION>.rds.amazonaws.com` |
| `mysql-port` | Your server's port, usually `3306` |
| `mysql-database` | `code_intelligence` |
| `mysql-user`, `mysql-password` | The application account |
| `mysql-migrate-user`, `mysql-migrate-password` | The migration account (not root) |
| `temporal-mysql-user`, `temporal-mysql-password` | Temporal's account |

</details>

### Reference

<details>

<summary>How the schema is created</summary>

In stage `db`, `ai-architect-db-migrate-<release>` applies the platform's SQL files as the migration account and records them in `flyway_schema_history_config` and `flyway_schema_history_manager`. `ai-architect-temporal-schema-<release>` sets up `temporal` and `temporal_visibility`. Both finish before any service starts.

</details>

## Configure storage

The platform keeps its data on two kinds of AWS storage: six shared volume claims on Amazon EFS, and, with the bundled MySQL, one claim on Amazon EBS. Set up EFS first, then EBS when you run the bundled MySQL.

> [!WARNING]
> Choose before the first apply. A claim's storage class and access modes cannot change later; switching components makes `kubectl apply` fail on the claims.

### What needs storage

| Claims | AWS storage | Access mode | Default size | Needed |
|----|----|----|----|----|
| `bitoarch-data`, `bitoarch-wingman`, `bitoarch-backups`, `bitoarch-temp`, `bitoarch-logs`, `bitoarch-insights` | Amazon EFS | `ReadWriteMany` | 20Gi data, 10Gi backups, 5Gi the others | Always |
| `bitoarch-mysql-data` | Amazon EBS (`gp3`) | `ReadWriteOnce` | 10Gi | Only with the bundled MySQL |

### Shared volumes on EFS

| Your environment | Setup |
|----|----|
| The EFS CSI driver creates an access point per claim, through a storage class. | **EFS storage class** |
| You create the EFS access points yourself and bind each claim to one. | **EFS access points** |

#### EFS storage class

Component `storage-eks` sets the storage class `efs-sc` and `ReadWriteMany` on the six claims. It also sets `gp3` on the bundled MySQL's claim; see **MySQL volume on EBS** below.

**You need:** the Amazon EFS CSI driver (`efs.csi.aws.com`); an EFS file system with a mount target in every availability zone your nodes use, and a security group that allows NFS (TCP 2049) from the nodes; and an EFS storage class, `efs-sc` or one you already have.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/storage-eks   # after bundled-mysql
```

With the bundled MySQL, list `storage-eks` after `bundled-mysql`; listed before, the MySQL claim keeps the cluster's default class.

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "PersistentVolumeClaim") | .metadata.name + " " + .spec.storageClassName'
```

The six shared claims show `efs-sc`.

<details>

<summary>Create the EFS storage class</summary>

The package does not create it. Apply once per cluster:

*File:* `storage-class-efs.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: <EFS_ID>
  directoryPerms: "700"
  uid: "1000"
  gid: "1000"
```

```bash
kubectl apply -f storage-class-efs.yaml
```

The class sets no `reclaimPolicy`, so `Delete` applies; what happens to the access point's directory then depends on the EFS CSI driver's settings. Add `reclaimPolicy: Retain` to keep the data.

</details>

<details>

<summary>Use an existing EFS storage class</summary>

Keep `storage-eks` and point the six claims at your class:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: PersistentVolumeClaim
      name: bitoarch-(data|wingman|backups|temp|logs|insights)
    patch: |-
      - op: replace
        path: /spec/storageClassName
        value: <EFS_CLASS>
```

Your class must use the provisioner `efs.csi.aws.com` with `provisioningMode: efs-ap`, and set `uid: "1000"` and `gid: "1000"`. The services run as uid 1000. A class without them gives each access point its own uid, so git refuses the clones and nothing is indexed; the Wingman seed Job and the preflight check P8 stop the install with a message when the owner is wrong. Read your class with `kubectl get storageclass <EFS_CLASS> -o yaml`.

</details>

**OR**

#### EFS access points

Component `storage-eks-static` adds six PersistentVolumes, each bound to one claim and kept on delete (`Retain`).

**You need:** your EFS file system id, `<EFS_ID>`, and six access points on it, one per volume.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
namespace: ai-architect   # required: binds each volume to its claim

components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/storage-eks-static

patches:
  - target:
      kind: PersistentVolume
      name: bitoarch-data-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_DATA>
  - target:
      kind: PersistentVolume
      name: bitoarch-wingman-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_WINGMAN>
  - target:
      kind: PersistentVolume
      name: bitoarch-backups-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_BACKUPS>
  - target:
      kind: PersistentVolume
      name: bitoarch-temp-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_TEMP>
  - target:
      kind: PersistentVolume
      name: bitoarch-logs-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_LOGS>
  - target:
      kind: PersistentVolume
      name: bitoarch-insights-pv
    patch: |-
      - op: replace
        path: /spec/csi/volumeHandle
        value: <EFS_ID>::<AP_INSIGHTS>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE 'fs-0000|fsap-0000'
```

No output means every volume points at your access points.

> [!NOTE]
> Applying needs permission to create PersistentVolumes. Their names are fixed and cluster-wide, so only one install per cluster can use this component.

<details>

<summary>Create the access points</summary>

Create one access point per volume on `<EFS_ID>`: uid and gid 1000, its own root directory, creation owner 1000:1000 with permissions such as 755. For example, for `bitoarch-data`:

```bash
aws efs create-access-point --region <REGION> --file-system-id <EFS_ID> --posix-user Uid=1000,Gid=1000 --root-directory 'Path=/ai-architect/data,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=755}'
```

Repeat for `wingman`, `backups`, `temp`, `logs` and `insights`. Each command prints the access point's id (`fsap-...`).

</details>

### MySQL volume on EBS

Only with the bundled MySQL (component `bundled-mysql`). MySQL keeps its data on the claim `bitoarch-mysql-data`: one `ReadWriteOnce` volume of 10Gi, mounted by the single MySQL pod. With an existing database, skip this section.

| Your environment | Setup |
|----|----|
| The cluster has no EBS class for it yet, or you want the package's `gp3` class. | **gp3 storage class** |
| The cluster already has an EBS storage class you want to use. | **Existing EBS class** |

#### gp3 storage class

**You need:** the Amazon EBS CSI driver (`ebs.csi.aws.com`) and a storage class named `gp3`.

##### Add to your overlay

With `storage-eks`, nothing: the component sets `gp3` on the claim, as long as it is listed after `bundled-mysql`.

With `storage-eks-static`, which leaves the MySQL claim on the cluster's default class, add:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: PersistentVolumeClaim
      name: bitoarch-mysql-data
    patch: |-
      - op: add
        path: /spec/storageClassName
        value: gp3
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "PersistentVolumeClaim" and .metadata.name == "bitoarch-mysql-data") | .spec.storageClassName'
```

The output is `gp3`.

<details>

<summary>Create the gp3 storage class</summary>

The package does not create it. Apply once per cluster:

*File:* `storage-class-gp3.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
```

```bash
kubectl apply -f storage-class-gp3.yaml
```

- `WaitForFirstConsumer` creates the volume in the availability zone where the MySQL pod is scheduled; with the default mode it can land in a zone the pod cannot run in.
- `encrypted: "true"` encrypts the volume with the AWS managed key for EBS; add `kmsKeyId: <KMS_KEY_ARN>` for a key of your own.
- `allowVolumeExpansion: true` lets you grow the volume later with `MYSQL_STORAGE_SIZE`.
- `reclaimPolicy: Retain` keeps the volume, and the database, when the claim is deleted. Without it, `Delete` applies and the data is lost with the claim.

</details>

**OR**

#### Existing EBS class

**You need:** the Amazon EBS CSI driver (`ebs.csi.aws.com`) and your EBS storage class, `<EBS_CLASS>`.

##### Add to your overlay

This works with either storage component:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: PersistentVolumeClaim
      name: bitoarch-mysql-data
    patch: |-
      - op: add
        path: /spec/storageClassName
        value: <EBS_CLASS>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "PersistentVolumeClaim" and .metadata.name == "bitoarch-mysql-data") | .spec.storageClassName'
```

The output is your class. It should use the provisioner `ebs.csi.aws.com` and `volumeBindingMode: WaitForFirstConsumer`; read it with `kubectl get storageclass <EBS_CLASS> -o yaml`.

<details>

<summary>Install the EBS CSI driver</summary>

Install the Amazon EBS CSI driver add-on with an IAM role that has the AWS managed policy `AmazonEBSCSIDriverPolicy`. The role trusts the driver's service account, `kube-system:ebs-csi-controller-sa`, through the cluster's IAM OIDC provider or an EKS Pod Identity association.

```bash
aws eks create-addon --region <REGION> --cluster-name <CLUSTER> --addon-name aws-ebs-csi-driver --service-account-role-arn arn:aws:iam::<ACCOUNT_ID>:role/<EBS_CSI_ROLE>
kubectl get csidriver ebs.csi.aws.com
```

The first command is for an IAM OIDC provider. With EKS Pod Identity, replace `--service-account-role-arn …` with `--pod-identity-associations serviceAccount=ebs-csi-controller-sa,roleArn=arn:aws:iam::<ACCOUNT_ID>:role/<EBS_CSI_ROLE>`.

The second command shows the driver once the add-on is active.

</details>

<details>

<summary>How the MySQL volume behaves</summary>

- An EBS volume lives in one availability zone. After the first start, the MySQL pod runs only on nodes in that zone; keep at least one node there, or MySQL stays `Pending`.
- MySQL runs as uid and gid 999, and the volume takes the pod's group (`fsGroup: 999`), as EBS volumes do.
- The size is `MYSQL_STORAGE_SIZE` of the entry `bitoarch-resources`, 10Gi by default. It can grow later only when the class allows volume expansion.
- The MySQL Deployment stops the old pod before it starts a new one, because one volume serves one pod.

</details>

### Optional changes

<details>

<summary>Larger claims</summary>

Default sizes: `bitoarch-data` 20Gi, `bitoarch-backups` 10Gi, `bitoarch-mysql-data` 10Gi, the others 5Gi. Set a larger one before the first apply, in the entry `bitoarch-resources` ([Resources](#resources)):

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-resources
    behavior: merge
    literals:
      - DATA_STORAGE_SIZE=100Gi
      - MYSQL_STORAGE_SIZE=50Gi
```

After the first apply a claim can only grow, and only when its storage class allows volume expansion. With `storage-eks-static` the same line sets the volume's capacity.

</details>

## Configure ingress

Expose the admin APIs and the MCP endpoint through your NGINX ingress controller or an AWS Application Load Balancer. Pick your controller and add its block to your overlay's `kustomization.yaml`.

The base has no Ingress; the ingress component adds two: `ai-architect-ingress` (`/api/provider`, `/api/manager`, `/api/config`, `/api/tracker`) and `ai-architect-mcp-ingress` (`/mcp`). An NGINX component sets the class `nginx`, the host, TLS on `/mcp` with the Secret `ai-architect-mcp-tls`, and one-hour timeouts on `/mcp`. `byo-ingress-alb` brings its own two, of class `alb`, with TLS on the load balancer.

### Choose your controller

| Your controller | Setup |
|----|----|
| The community ingress-nginx controller (`kubernetes/ingress-nginx`) | **Community ingress-nginx** |
| F5's NGINX Ingress Controller (`nginx/kubernetes-ingress`) | **F5 NGINX Ingress Controller** |
| No NGINX controller; the AWS Load Balancer Controller on EKS | **AWS Application Load Balancer** |

### Add it to your overlay

#### Community ingress-nginx

Component `byo-ingress-community-nginx`.

**You need:** your host name, `<YOUR_HOST>`.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-community-nginx

patches:
  # The host on both Ingresses
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
  # The host in the TLS entry of /mcp
  - target:
      kind: Ingress
      name: ai-architect-mcp-ingress
    patch: |-
      - op: replace
        path: /spec/tls/0/hosts/0
        value: <YOUR_HOST>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'example\.com'
```

No output means your host is set everywhere.

<details>

<summary>Controller, DNS and certificate</summary>

1.  The community ingress-nginx controller and an IngressClass named `nginx`.
2.  A DNS record for `<YOUR_HOST>` that points at the controller's load balancer.
3.  The TLS Secret `ai-architect-mcp-tls` in the namespace, with a certificate for your host (for example from cert-manager). The package does not create it.

</details>

<details>

<summary>TLS ends at a load balancer in front of the controller</summary>

Turn on the controller's `use-forwarded-headers` setting. Without it, redirects can loop and the provider builds `http` sign-in addresses.

</details>

**OR**

#### F5 NGINX Ingress Controller

Component `byo-ingress-f5-nginx`. It adds a third Ingress, `ai-architect-f5-master`, which holds the host and the TLS entry; the other two become its minions.

**You need:** your host name, `<YOUR_HOST>`.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-f5-nginx

patches:
  # The host on all three Ingresses
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress|f5-master)
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
  # The host in the TLS entry of the master
  - target:
      kind: Ingress
      name: ai-architect-f5-master
    patch: |-
      - op: replace
        path: /spec/tls/0/hosts/0
        value: <YOUR_HOST>
```

With `ordering-argocd`, list this component before it in `components:`.

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'example\.com'
```

No output means your host is set everywhere.

<details>

<summary>Controller, DNS and certificate</summary>

1.  F5's NGINX Ingress Controller and an IngressClass named `nginx` that it serves. F5's Helm chart creates one with that name by default.
2.  A DNS record for `<YOUR_HOST>` that points at the controller's load balancer. Keep one host: an Ingress with more than one host cannot be part of a mergeable set.
3.  The TLS Secret `ai-architect-mcp-tls` in the namespace, with a certificate for your host (for example from cert-manager). The package does not create it.

</details>

<details>

<summary>TLS ends at a load balancer in front of the controller</summary>

Set `nginx.org/redirect-to-https` on `ai-architect-f5-master` or `redirect-to-https` in the controller's ConfigMap, and turn on `use-forwarded-headers` there. A minion cannot carry the redirect annotations. Without these, redirects can loop and the provider builds `http` sign-in addresses.

</details>

<details>

<summary>Do not combine with</summary>

`byo-ingress-community-nginx`. The validator refuses the combination (check V9).

</details>

**OR**

#### AWS Application Load Balancer

Component `byo-ingress-alb` exposes the platform through one Application Load Balancer, managed by the AWS Load Balancer Controller. Use it on EKS when the cluster has no NGINX ingress controller.

| Path on `https://<YOUR_HOST>` | Goes to |
|----|----|
| `/api/config/`, `/api/manager/`, `/api/provider/`, `/api/tracker/` | The admin API of each service |
| `/mcp` | The MCP endpoint, for MCP clients |

TLS ends at the load balancer with your ACM certificate, and HTTP is redirected to HTTPS.

**You need:**

- The AWS Load Balancer Controller at a release with URL rewrite (`transforms`), such as v3.0.0, and an IngressClass `alb`.
- Your host name, `<YOUR_HOST>`.
- An ACM certificate for that host, `<CERTIFICATE_ARN>`.

##### Add to your overlay

Pick who reaches the load balancer. Both examples set the host and the certificate on both Ingresses; the annotations that shape the load balancer must be the same on both, or the controller refuses the group.

###### Internal

Reachable only from inside the VPC and networks connected to it. This is the package's default scheme. The controller places it in subnets tagged `kubernetes.io/role/internal-elb`.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-alb

patches:
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1certificate-arn
        value: <CERTIFICATE_ARN>
```

**OR**

###### Internet-facing

Reachable from the internet. The controller places it in subnets tagged `kubernetes.io/role/elb`. Limit the source addresses, as here, unless the platform must be open to everyone.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-alb

patches:
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1certificate-arn
        value: <CERTIFICATE_ARN>
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1scheme
        value: internet-facing
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1inbound-cidrs
        value: <ALLOWED_CIDRS>
```

##### More examples

Each block is one more patch in the same `patches:` list. In a JSON patch path, `~1` stands for the `/` in an annotation name.

<details>

<summary>HTTP only, without a certificate</summary>

For a test install on a private network. Requests and tokens travel unencrypted.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # Listen on HTTP 80 only
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: remove
        path: /metadata/annotations/alb.ingress.kubernetes.io~1certificate-arn
      - op: remove
        path: /metadata/annotations/alb.ingress.kubernetes.io~1ssl-redirect
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1listen-ports
        value: '[{"HTTP": 80}]'
```

</details>

<details>

<summary>Use another load balancer group</summary>

Every Ingress of a group shares one load balancer and can add rules to it. Give the install a group of its own, or name an existing group to share its load balancer.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # Join the group <GROUP_NAME>
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1group.name
        value: <GROUP_NAME>
```

</details>

<details>

<summary>Name the subnets</summary>

In place of the subnet tags:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # Place the load balancer in these subnets
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1subnets
        value: subnet-0aaa1111,subnet-0bbb2222
```

</details>

<details>

<summary>Allow only some source addresses</summary>

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # Accept requests only from these networks
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1inbound-cidrs
        value: 10.0.0.0/8,192.168.0.0/16
```

</details>

<details>

<summary>Tag the load balancer</summary>

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # AWS tags on the load balancer
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1tags
        value: Environment=prod,Team=platform
```

</details>

<details>

<summary>Change the idle timeout</summary>

The package sets one hour, so MCP clients can keep a stream open while a tool works. A shorter timeout can cut long MCP calls.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  # Idle timeout of 30 minutes
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /metadata/annotations/alb.ingress.kubernetes.io~1load-balancer-attributes
        value: idle_timeout.timeout_seconds=1800
```

</details>

<details>

<summary>Remove a path</summary>

`ai-architect-ingress` holds the admin paths in this order: 0 `/api/provider`, 1 `/api/manager`, 2 `/api/config`, 3 `/api/tracker`. This patch removes `/api/tracker`; to remove several, remove the highest index first.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Ingress
      name: ai-architect-ingress
    patch: |-
      - op: remove
        path: /spec/rules/0/http/paths/3
```

To keep every admin path off the load balancer, see **Keep the admin APIs off the ingress** under Optional changes.

</details>

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE 'example\.com|111122223333'
```

No output means your host and certificate are set on both Ingresses.

<details>

<summary>Controller, subnets, certificate and DNS</summary>

1.  The AWS Load Balancer Controller, installed before the first apply, at a release that supports `transforms` (v3.0.0 does), and an IngressClass named `alb` that it serves. To use another class name, patch `ingressClassName` on both Ingresses.
2.  Subnets the controller can find: tagged `kubernetes.io/role/internal-elb` for `internal`, or `kubernetes.io/role/elb` for `internet-facing`, or named with `alb.ingress.kubernetes.io/subnets` on both Ingresses.
3.  An ACM certificate for `<YOUR_HOST>`. Without a valid certificate the controller cannot create the HTTPS listener.
4.  After the apply, a DNS record for `<YOUR_HOST>` that points at the load balancer's address, shown by `kubectl -n ai-architect get ingress ai-architect-mcp-ingress`.

</details>

<details>

<summary>How it works</summary>

- The component adds two Ingresses of class `alb`, `ai-architect-ingress` and `ai-architect-mcp-ingress`. Both join one load balancer through the group `ai-architect`.
- The services serve at their root. Each `/api/<service>` path is a `Prefix`, and the controller's URL rewrite (`alb.ingress.kubernetes.io/transforms.<service>`) removes the prefix: `/api/config/health` reaches cis-config as `/health`. `/mcp` goes to the provider unchanged.
- The idle timeout is one hour, so MCP clients can keep a stream open while a tool works.
- The load balancer checks each service's `/health` on the pod's IP and port (`target-type: ip`). No TLS Secret is needed in the namespace.
- Validated on EKS with the AWS Load Balancer Controller v3.0.0 over HTTP on port 80. HTTPS with an ACM certificate, the component's default, is not yet validated ([Known limitations](#known-limitations)).

</details>

<details>

<summary>Things to know</summary>

- No other Ingress in the cluster may use the group name `ai-architect`: every Ingress of a group shares its load balancer and can add rules to it.
- Changing the scheme later makes the controller create a new load balancer with a new address.
- If you stop using this component and apply with plain `kubectl`, delete the two Ingresses yourself: `kubectl apply` removes nothing. The controller deletes the load balancer when the last Ingress of the group is gone.
- The plugins have no ALB ingress component, so their routes cannot go on this load balancer ([Install plugins](#install-plugins)).

</details>

<details>

<summary>Do not combine with</summary>

An NGINX ingress component. Both add Ingresses with the same names, so the overlay does not build; the validator reports it under check V1.

</details>

### MCP sign-in paths

`ai-architect-mcp-ingress` routes `/mcp` to cis-provider, and the provider's sign-in paths at the root of your host, which MCP clients use with SSO ([SSO](#sso)). Every ingress component adds them, so there is nothing to add to your overlay. The provider's internal paths, such as `/v1/internal/sso/setup`, stay inside the cluster.

### Optional changes

<details>

<summary>Keep the admin APIs off the ingress</summary>

Delete `ai-architect-ingress` in your overlay. You then reach cis-config by port-forward ([Configure the platform](#configure-the-platform)).

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Ingress
      name: ai-architect-ingress
    patch: |-
      $patch: delete
      apiVersion: networking.k8s.io/v1
      kind: Ingress
      metadata:
        name: ai-architect-ingress
```

</details>

## Grant Bedrock access

cis-manager and cis-worker call Amazon Bedrock. An identity component gives these two pods an IAM role. This step is optional: pick the setup that matches your cluster and add its block to your overlay's `kustomization.yaml`, or skip it. The steps to create the role are collapsed under each setup.

> [!IMPORTANT]
> Bedrock uses the role these components give the pods only in IAM-role mode, which you set after the install ([Configure the platform](#configure-the-platform)). While an access key pair is configured, Bedrock calls use the keys.

Each component adds the ServiceAccount `bitoarch-bedrock-sa` and moves `ai-architect-manager` and `ai-architect-worker` onto it. All other pods keep `bitoarch-sa`. Use one of them at most.

### Choose your setup

| Your cluster | Setup |
|----|----|
| EKS with an IAM OIDC provider (IAM roles for service accounts) | **IRSA** |
| EKS with the EKS Pod Identity Agent add-on | **EKS Pod Identity** |
| No EKS webhook, such as MicroK8s, kind or another self-managed cluster whose OIDC issuer is registered in IAM | **Without the EKS webhook** |

### Add it to your overlay

#### IRSA

Component `irsa`. The EKS webhook turns the ServiceAccount's annotation into credentials.

**You need:** the ARN of the role for Bedrock.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/irsa

patches:
  # The IAM role cis-manager and cis-worker use for Bedrock
  - target:
      kind: ServiceAccount
      name: bitoarch-bedrock-sa
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n '111122223333'
```

No output means the package's placeholder role is replaced.

<details>

<summary>Create the IAM role</summary>

1.  The cluster needs an IAM OIDC provider; [Provide secrets](#provide-secrets) shows how to find the issuer.
2.  Create `<BEDROCK_ROLE>` with this trust policy:

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:ai-architect:bitoarch-bedrock-sa",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy. Narrow `Resource` to the models or inference profiles you use.

*File:* `bedrock-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/*",
      "arn:aws:bedrock:::foundation-model/*",
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/*"
    ]
  }]
}
```

Without the OIDC provider or the trust policy, the pods start but get no role.

</details>

**OR**

#### EKS Pod Identity

Component `pod-identity`. An EKS Pod Identity association links the role to the ServiceAccount, so nothing in the overlay names the role.

**You need:** the EKS Pod Identity Agent add-on, and an association for `bitoarch-bedrock-sa` before the first apply.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/pod-identity
```

No patch is needed.

<details>

<summary>Create the IAM role and the association</summary>

1.  Create `<BEDROCK_ROLE>` with this trust policy. A trust policy for an OIDC provider does not work here.

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

2.  Attach this permission policy. Narrow `Resource` to the models or inference profiles you use.

*File:* `bedrock-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/*",
      "arn:aws:bedrock:::foundation-model/*",
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/*"
    ]
  }]
}
```

3.  Create the association, before the first apply:

```bash
aws eks create-pod-identity-association --region <REGION> --cluster-name <CLUSTER> --namespace ai-architect --service-account bitoarch-bedrock-sa --role-arn arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
```

If egress is restricted, the two pods must reach the Pod Identity Agent at `169.254.170.23` port 80 (on an IPv6 cluster, `fd00:ec2::23`). Without the add-on, the association or the trust policy, the pods get no role.

</details>

**OR**

#### Without the EKS webhook

Component `web-identity`. It mounts a projected token (audience `sts.amazonaws.com`, valid one hour) at `/var/run/secrets/aws/token` and sets the role and Region as variables in the `manager` and `worker` containers. It does not depend on the webhook, so it also works on EKS.

**You need:** the ARN of the role for Bedrock, and the Region Bedrock is configured for.

##### Add to your overlay

Patch both Deployments. A patch on one leaves the other on the placeholder role, and that pod cannot use the role.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/web-identity

patches:
  # The role and Region for cis-manager
  - target:
      kind: Deployment
      name: ai-architect-manager
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: ai-architect-manager
      spec:
        template:
          spec:
            containers:
              - name: manager
                env:
                  - name: AWS_ROLE_ARN
                    value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
                  - name: AWS_REGION
                    value: <REGION>
  # The role and Region for cis-worker
  - target:
      kind: Deployment
      name: ai-architect-worker
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: ai-architect-worker
      spec:
        template:
          spec:
            containers:
              - name: worker
                env:
                  - name: AWS_ROLE_ARN
                    value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
                  - name: AWS_REGION
                    value: <REGION>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1'
```

No output means both Deployments use your role and Region. If your Region is `us-east-1`, read the matching lines instead.

<details>

<summary>Publish the issuer and create the IAM role</summary>

1.  AWS STS reads the issuer's discovery document and keys over the public internet. On kind and MicroK8s the default issuer is cluster-internal; change it and publish the documents as your distribution's documentation describes. Then create an IAM OIDC provider for that issuer with `sts.amazonaws.com` in its audience list.
2.  Create `<BEDROCK_ROLE>` with this trust policy, with `<OIDC_PROVIDER>` set to your issuer without `https://`:

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:ai-architect:bitoarch-bedrock-sa",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy. Narrow `Resource` to the models or inference profiles you use.

*File:* `bedrock-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/*",
      "arn:aws:bedrock:::foundation-model/*",
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/*"
    ]
  }]
}
```

</details>

<details>

<summary>The five variables the component sets</summary>

| Variable | Default |
|----|----|
| `AWS_ROLE_ARN` | `arn:aws:iam::111122223333:role/ai-architect-bedrock` (placeholder) |
| `AWS_WEB_IDENTITY_TOKEN_FILE` | `/var/run/secrets/aws/token` |
| `AWS_REGION` | `us-east-1` (placeholder) |
| `AWS_STS_REGIONAL_ENDPOINTS` | `regional` |
| `AWS_EC2_METADATA_DISABLED` | `true` |

</details>

### Reference

<details>

<summary>Notes on the role</summary>

- A cross-Region inference profile (`us.`, `global.`) sends requests to other Regions, and Bedrock checks the foundation model in each, so the policy allows the foundation models of every Region (`*`), and `arn:aws:bedrock:::foundation-model/*` for global profiles. To narrow it, list the destination Regions of your profile instead of `*`.
- Anyone who can exec into the two pods, run a pod as `bitoarch-bedrock-sa`, or create a token for it can use the role. Keep the role to model invocation.
- If you add an image pull secret to `bitoarch-sa`, add it to `bitoarch-bedrock-sa` too ([Container images](#container-images)).

</details>

## Configuration settings

Platform settings are `KEY=value` lines in your overlay's `kustomization.yaml`. Each page below covers one area: pick the setup that matches your environment and add its block.

### How settings are applied

Settings go in `literals` of the `configMapGenerator` entry `bitoarch-env-all`, with `behavior: merge`:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - LOG_LEVEL=debug
      - CIS_REPO_SIZE_LIMIT=10737418240
```

- Every workload reads `bitoarch-env-all`. A change gives the ConfigMap a new name, so the workloads restart on the next apply. No Job runs again.
- Keep one `bitoarch-env-all` entry. When you use blocks from several pages, merge their lines into that entry.
- Credentials never go in `literals`; they belong in your secret ([Provide secrets](#provide-secrets)). The validator fails a key listed in `configKeys.credentials` of `contract.yaml`, or one that matches its patterns (`*PASSWORD*`, `*_TOKEN`, `*_KEY`, `*SECRET*` and others).

### Areas

License

Online, through a license server, or with an offline key.

Console

How the AI Architect Console is reached, or turned off.

Resources

CPU and memory requests, the worker's memory limit, volume sizes.

Concurrency

Indexing and LLM activities that run at once.

Indexer memory

cis-worker's memory limit, the indexer's heap and the largest repository indexed.

SSO

Single sign-on for MCP clients.

Indexing

Schedule, repository size and branches.

Proxy

Outbound HTTPS through a proxy.

Logging

Log level of the services and the indexer.

### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "ConfigMap" and (.metadata.name | test("^bitoarch-env-all"))) | .data.LOG_LEVEL'
```

The output is your value.

### Reference

<details>

<summary>Find the valid keys</summary>

| Source | What it lists |
|----|----|
| `base/infra/platform.env` | Every key with its default. Do not edit this file. |
| `contract.yaml`, list `configKeys.known` | Every key this release knows. The validator warns about any other key (check V5). |
| `UPGRADE-NOTES.md` | Keys added, removed or renamed since the previous release. |

</details>

<details>

<summary>Settings that `literals` does not reach</summary>

| You want to change | Why `literals` does not work | Do this instead |
|----|----|----|
| CPU or memory of a pod, size of a volume | `CIS_*_CPU_LIMIT`, `CIS_*_MEMORY_LIMIT`, `TEMPORAL_*_LIMIT` and `MYSQL_*_LIMIT` size nothing, and claim sizes are not read from `platform.env`. | The entry `bitoarch-resources` ([Resources](#resources)) |
| `MYSQL_DATABASE`, `MYSQL_USER` | The Secret's values win over the ConfigMap. | Change `mysql-database` or `mysql-user` in your secret |
| `TEMPORAL_NAMESPACE`, `TEMPORAL_WORKER_*` | The Temporal post-deploy Job carries its own copies. | Keep the package's values |
| Image registry | Images are set in the pod specs. | An `images:` entry ([Container images](#container-images)) |

</details>

<details>

<summary>Read a value from a running pod</summary>

```bash
kubectl -n ai-architect exec deploy/ai-architect-manager -- printenv LOG_LEVEL
```

</details>

## License

The license key comes from Bito, from your license server, or from an offline key that Bito issues. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`. Choose before the first apply.

### Choose your setup

| Your environment | Setup | `BITO_CONNECTIVITY` | `BITO_LICENSE_SERVER_URL` |
|----|----|----|----|
| The cluster reaches Bito. | **Online** | empty (package default) | empty |
| No connection to Bito; a license server holds your license. | **License server** | `offline` | your server |
| No connection to Bito and no license server. | **Offline key** | `offline` | empty |

### Add it to your overlay

#### Online

cis-config fetches the license key from Bito with the Bito API key at its first start, and keeps it in the database.

**You need:** `bito-api-key` in your secret, and HTTPS egress from the `ai-architect-config` pod to Bito.

##### Add to your overlay

Nothing. This is the package's setting.

**OR**

#### License server

cis-config fetches the license key from your license server at its first start, and keeps it in the database. No connection to Bito is made.

**You need:** the license server's address `<LICENSE_SERVER_URL>` (`http://` or `https://`), reachable from the `ai-architect-config` pod; your Bito workspace ID, `<WORKSPACE_ID>` (sign in to [alpha.bito.ai](https://alpha.bito.ai/home/advance-settings), **Advanced settings**); a license for that workspace on the license server; `bito-api-key` in your secret and `bito-license-key` empty.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - BITO_CONNECTIVITY=offline
      - BITO_LICENSE_SERVER_URL=<LICENSE_SERVER_URL>
      - BITO_WORKSPACE_ID=<WORKSPACE_ID>
```

Keep `BITO_WORKSPACE_ID` set for the life of the install: an install that never reaches Bito cannot learn it.

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E 'BITO_(CONNECTIVITY|LICENSE_SERVER_URL|WORKSPACE_ID):'
```

Each key shows your value.

**OR**

#### Offline key

The install starts without a license. Once it runs, send Bito the install's `workspace_id` and `install_id`, then add the key Bito issues to your secret as `bito-license-key`; cis-config, cis-manager and cis-worker read it as `BITO_LICENSE_KEY`. The steps are under **Install the license key** in [Configure the platform](#configure-the-platform).

**You need:** `bito-api-key` in your secret, and your Bito workspace ID, `<WORKSPACE_ID>`. The install never reaches Bito, so it learns the ID only from `BITO_WORKSPACE_ID`.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - BITO_CONNECTIVITY=offline
      - BITO_WORKSPACE_ID=<WORKSPACE_ID>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'BITO_CONNECTIVITY:'
```

The value is `offline`.

### Optional changes

<details>

<summary>Fetch a changed license once a day</summary>

With **Online** or **License server**, the key is fetched only at the first start and on request. To also fetch it with the daily license check, while the install is registered:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - BITO_LICENSE_AUTO_REFRESH=true
```

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `BITO_CONNECTIVITY` | Where the install's license key comes from. With `offline`, AI Architect makes no connection to Bito for its license. **Change it:** before the first apply; an install keeps its mode. | **Type:** String; **Default:** Empty, which means online; **Valid values:** `online`, `offline`; any other value counts as online; **Set in:** `bitoarch-env-all`; **Read by:** cis-config, cis-manager and cis-worker |
| `BITO_LICENSE_SERVER_URL` | Address of your license server. Together with `BITO_CONNECTIVITY=offline` it puts the install in license-server mode; with `online` it is ignored. | **Type:** URL; **Default:** Empty; **Valid values:** An `http://` or `https://` URL reachable from the `ai-architect-config` pod; **Set in:** `bitoarch-env-all`; **Read by:** cis-config, which fetches the key from it |
| `BITO_WORKSPACE_ID` | Your Bito workspace ID, from **Advanced settings** after you sign in to [alpha.bito.ai](https://alpha.bito.ai/home/advance-settings). An install that reaches Bito learns it on its own; an install that does not, needs it set. cis-config also uses it to recognise a rotated Bito API key as this install's own. **Required:** in license-server and offline-key modes; keep it set for the life of the install. | **Type:** Integer; **Default:** Empty; **Valid values:** A number; **Set in:** `bitoarch-env-all` |
| `BITO_LICENSE_AUTO_REFRESH` | Makes the daily license check also fetch the current key, while the install is still registered, so a changed license arrives within a day instead of on request. **Applies to:** online and license-server modes. | **Type:** Boolean; **Default:** `false`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all` |
| `bito-license-key` | The offline key Bito issues for this install. It is a property of your secret, not a `literals` line; the pods read it as `BITO_LICENSE_KEY`. **Applies to:** offline-key mode only; leave it empty in the other modes. | **Type:** String (license key); **Default:** Empty; **Set in:** Your secret, not `literals`; **Read by:** cis-config, cis-manager and cis-worker |

</details>

## Console

The AI Architect Console is cis-config's web interface at `/ui`, and the package turns it on. Pick how it is reached and add its block to your overlay's `kustomization.yaml`.

### Choose your setup

| Your environment | Setup | `CIS_CONFIG_UI_ENABLED` | `CIS_CONFIG_UI_ALLOW_PROXIED` |
|----|----|----|----|
| Operators with cluster access open it through a port-forward. | **Port-forward** | `true` (package default) | `false` (package default) |
| People open it in a browser through the ingress. | **Ingress** | `true` | `true` |
| You configure the platform through the REST API only. | **Disabled** | `false` | not used |

### Add it to your overlay

#### Port-forward

The console answers only direct requests, such as a port-forward to `ai-architect-config`: run `kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-config 8081:8081` and open `http://localhost:8081/ui/`. The first visit asks once for the Bito API key and creates the console account.

##### Add to your overlay

Nothing. This is the package's setting.

**OR**

#### Ingress

The console also answers requests that come through the ingress, at `https://<YOUR_HOST>/api/config/ui/`.

**You need:** an ingress component ([Configure ingress](#configure-ingress)).

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_CONFIG_UI_ALLOW_PROXIED=true
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'CIS_CONFIG_UI_ALLOW_PROXIED:'
```

The value is `"true"`.

> [!IMPORTANT]
> Anyone who reaches the host reaches the sign-in page. Keep the load balancer internal, or restrict who reaches it.

**OR**

#### Disabled

cis-config serves no console; its REST API stays.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_CONFIG_UI_ENABLED=false
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'CIS_CONFIG_UI_ENABLED:'
```

The value is `"false"`.

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `CIS_CONFIG_UI_ENABLED` | Serves the AI Architect Console at `/ui` of cis-config. The REST API is served either way. | **Type:** Boolean; **Default:** `true` in the package; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all`; **Read by:** cis-config |
| `CIS_CONFIG_UI_ALLOW_PROXIED` | Lets the console answer requests that arrive through a proxy or the ingress, and honour their forwarded-host headers. Off, it answers only direct requests such as a port-forward. **Set it:** only when the console must be reachable through the ingress. | **Type:** Boolean; **Default:** `false`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all`; **Read by:** cis-config |

</details>

## Resources

Set the CPU and memory of each service and the size of each volume. Each value is one line in the entry `bitoarch-resources` of your overlay; a key you leave out keeps its default.

### Hardware specifications

From the [hardware specifications](https://docs.bito.ai/ai-architect/installation/install-ai-architect-self-hosted#hardware-specifications). Each tier has ready requests and limits under [Add it to your overlay](#add-it-to-your-overlay-6).

| Tier       | Repositories | vCPU      | Memory  | Storage   |
|------------|--------------|-----------|---------|-----------|
| Minimum    | up to 25     | 12 cores  | 24 GB   | 500 GB    |
| Ideal      | 25 – 100     | 16 cores  | 48 GB   | 1.5 TB    |
| Enterprise | 100+         | 32+ cores | 128+ GB | 2 – 4 TB+ |

### Add the component

The component `resources` copies the lines of `bitoarch-resources` into the pods and volume claims. The example overlay already lists it, with an empty entry. If your overlay does not, add both:

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
components:
  # ... your other components ...
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/resources

configMapGenerator:
  - name: bitoarch-resources
    behavior: merge
    literals: []          # your sizes go here, one KEY=value per line
```

Without the component, the lines change nothing and the validator warns (check V14). To keep the sizes in a file, replace `literals:` with `envs: [resources.env]` and put the `KEY=value` lines in `resources.env` next to `kustomization.yaml`.

<details>

<summary>Every key and its package default</summary>

All keys go in `bitoarch-resources`, except the heap, which goes in `bitoarch-env-all`.

| Key | Sets | Default |
|----|----|----|
| `CONFIG_CPU_REQUEST` | CPU request of cis-config | 250m |
| `CONFIG_MEMORY_REQUEST` | Memory request of cis-config | 256Mi |
| `MANAGER_CPU_REQUEST` | CPU request of cis-manager | 1000m |
| `MANAGER_MEMORY_REQUEST` | Memory request of cis-manager | 1Gi |
| `PROVIDER_CPU_REQUEST` | CPU request of cis-provider, which serves `/mcp` | 1000m |
| `PROVIDER_MEMORY_REQUEST` | Memory request of cis-provider | 1Gi |
| `TRACKER_CPU_REQUEST` | CPU request of cis-tracker | 250m |
| `TRACKER_MEMORY_REQUEST` | Memory request of cis-tracker | 256Mi |
| `WORKER_CPU_REQUEST` | CPU request of cis-worker | 1000m |
| `WORKER_MEMORY_REQUEST` | Memory request of cis-worker | 1Gi |
| `WORKER_MEMORY_LIMIT` | Memory limit of cis-worker, the only limit the package sets | 7Gi |
| `TEMPORAL_CPU_REQUEST` | CPU request of Temporal | 500m |
| `TEMPORAL_MEMORY_REQUEST` | Memory request of Temporal | 1Gi |
| `MYSQL_CPU_REQUEST` | CPU request of the bundled MySQL | 500m |
| `MYSQL_MEMORY_REQUEST` | Memory request of the bundled MySQL | 1Gi |
| `DATA_STORAGE_SIZE` | Claim `bitoarch-data` | 20Gi |
| `WINGMAN_STORAGE_SIZE` | Claim `bitoarch-wingman` | 5Gi |
| `BACKUPS_STORAGE_SIZE` | Claim `bitoarch-backups` | 10Gi |
| `TEMP_STORAGE_SIZE` | Claim `bitoarch-temp` | 5Gi |
| `LOGS_STORAGE_SIZE` | Claim `bitoarch-logs` | 5Gi |
| `INSIGHTS_STORAGE_SIZE` | Claim `bitoarch-insights` | 5Gi |
| `MYSQL_STORAGE_SIZE` | Claim `bitoarch-mysql-data` of the bundled MySQL | 10Gi |
| `CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB` | Heap of the Node.js indexer that cis-worker runs for the basic index of each repository, in MB. Keep it at or below the worker's memory limit less a quarter, at least 1024 MB. | 5120 |

At the defaults, all requests together come to 4 CPU and 4.5Gi, or 4.5 CPU and 5.5Gi with the bundled MySQL; your nodes need that much free, or pods stay `Pending`. Services other than cis-worker have no limit: they may use what their node has free. A limit for one of them is a patch, as under [Limits](#add-it-to-your-overlay-6).

</details>

### Add it to your overlay

Pick your hardware tier in both parts. Merge the entries into your overlay's `configMapGenerator:` and `patches:`.

#### Requests and volume sizes

The entry `bitoarch-resources` holds every request, every volume size and cis-worker's memory limit. Ideal and Enterprise also raise the indexer's heap in `bitoarch-env-all` to match that limit.

##### Minimum

Up to 25 repositories, on 12 vCPU, 24 GB of memory and 500 GB of storage for AI Architect.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-resources
    behavior: merge
    literals:
      - CONFIG_CPU_REQUEST=250m
      - CONFIG_MEMORY_REQUEST=256Mi
      - MANAGER_CPU_REQUEST=1000m
      - MANAGER_MEMORY_REQUEST=1Gi
      - PROVIDER_CPU_REQUEST=2000m
      - PROVIDER_MEMORY_REQUEST=2Gi
      - TRACKER_CPU_REQUEST=250m
      - TRACKER_MEMORY_REQUEST=256Mi
      - WORKER_CPU_REQUEST=4000m
      - WORKER_MEMORY_REQUEST=4Gi
      - WORKER_MEMORY_LIMIT=7Gi
      - TEMPORAL_CPU_REQUEST=500m
      - TEMPORAL_MEMORY_REQUEST=1Gi
      - MYSQL_CPU_REQUEST=1000m        # bundled MySQL only
      - MYSQL_MEMORY_REQUEST=2Gi       # bundled MySQL only
      - DATA_STORAGE_SIZE=300Gi
      - WINGMAN_STORAGE_SIZE=10Gi
      - BACKUPS_STORAGE_SIZE=50Gi
      - TEMP_STORAGE_SIZE=50Gi
      - LOGS_STORAGE_SIZE=20Gi
      - INSIGHTS_STORAGE_SIZE=20Gi
      - MYSQL_STORAGE_SIZE=50Gi        # bundled MySQL only
```

Requests come to 9 CPU and 10.5Gi, or 8 CPU and 8.5Gi without the bundled MySQL. The indexer's heap keeps its default, 5120 MB.

**OR**

##### Ideal

25 to 100 repositories, on 16 vCPU, 48 GB of memory and 1.5 TB of storage for AI Architect.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB=9216   # 12Gi less a quarter
  - name: bitoarch-resources
    behavior: merge
    literals:
      - CONFIG_CPU_REQUEST=500m
      - CONFIG_MEMORY_REQUEST=512Mi
      - MANAGER_CPU_REQUEST=2000m
      - MANAGER_MEMORY_REQUEST=2Gi
      - PROVIDER_CPU_REQUEST=2000m
      - PROVIDER_MEMORY_REQUEST=4Gi
      - TRACKER_CPU_REQUEST=250m
      - TRACKER_MEMORY_REQUEST=512Mi
      - WORKER_CPU_REQUEST=4000m
      - WORKER_MEMORY_REQUEST=8Gi
      - WORKER_MEMORY_LIMIT=12Gi
      - TEMPORAL_CPU_REQUEST=1000m
      - TEMPORAL_MEMORY_REQUEST=2Gi
      - MYSQL_CPU_REQUEST=2000m        # bundled MySQL only
      - MYSQL_MEMORY_REQUEST=2Gi       # bundled MySQL only
      - DATA_STORAGE_SIZE=1000Gi
      - WINGMAN_STORAGE_SIZE=20Gi
      - BACKUPS_STORAGE_SIZE=200Gi
      - TEMP_STORAGE_SIZE=100Gi
      - LOGS_STORAGE_SIZE=50Gi
      - INSIGHTS_STORAGE_SIZE=50Gi
      - MYSQL_STORAGE_SIZE=100Gi       # bundled MySQL only
```

Requests come to 11.75 CPU and 19Gi, or 9.75 CPU and 17Gi without the bundled MySQL.

**OR**

##### Enterprise

More than 100 repositories, on 32 vCPU or more, 128 GB of memory or more and 2 to 4 TB of storage for AI Architect.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB=18432   # 24Gi less a quarter
  - name: bitoarch-resources
    behavior: merge
    literals:
      - CONFIG_CPU_REQUEST=500m
      - CONFIG_MEMORY_REQUEST=1Gi
      - MANAGER_CPU_REQUEST=4000m
      - MANAGER_MEMORY_REQUEST=4Gi
      - PROVIDER_CPU_REQUEST=4000m
      - PROVIDER_MEMORY_REQUEST=12Gi
      - TRACKER_CPU_REQUEST=500m
      - TRACKER_MEMORY_REQUEST=1Gi
      - WORKER_CPU_REQUEST=8000m
      - WORKER_MEMORY_REQUEST=16Gi
      - WORKER_MEMORY_LIMIT=24Gi
      - TEMPORAL_CPU_REQUEST=2000m
      - TEMPORAL_MEMORY_REQUEST=4Gi
      - MYSQL_CPU_REQUEST=2000m        # bundled MySQL only
      - MYSQL_MEMORY_REQUEST=4Gi       # bundled MySQL only
      - DATA_STORAGE_SIZE=1500Gi
      - WINGMAN_STORAGE_SIZE=20Gi
      - BACKUPS_STORAGE_SIZE=300Gi
      - TEMP_STORAGE_SIZE=100Gi
      - LOGS_STORAGE_SIZE=50Gi
      - INSIGHTS_STORAGE_SIZE=100Gi
      - MYSQL_STORAGE_SIZE=200Gi       # bundled MySQL only
```

Requests come to 21 CPU and 42Gi, or 19 CPU and 38Gi without the bundled MySQL. For more storage, raise `DATA_STORAGE_SIZE` first: it holds the repositories and their indexes.

Set the volume sizes before the first apply when you can. A claim can only grow later, and only when its storage class allows volume expansion (`allowVolumeExpansion: true`). With `storage-eks-static`, the same lines also set each volume's capacity.

#### Limits

The entry has one limit, cis-worker's memory (`WORKER_MEMORY_LIMIT`, set with the requests). The other limits are patches.

##### Minimum

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Deployment
      name: ai-architect-config
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "500m", memory: 512Mi}
  - target:
      kind: Deployment
      name: ai-architect-manager
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "2000m", memory: 2Gi}
  - target:
      kind: Deployment
      name: ai-architect-provider
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 3Gi}
  - target:
      kind: Deployment
      name: ai-architect-tracker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "500m", memory: 512Mi}
  - target:
      kind: Deployment
      name: ai-architect-worker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits/cpu
        value: "8000m"          # memory limit: WORKER_MEMORY_LIMIT above
  - target:
      kind: StatefulSet
      name: ai-architect-temporal
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "1000m", memory: 2Gi}
  - target:  # bundled MySQL only
      kind: Deployment
      name: ai-architect-mysql
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "2000m", memory: 3Gi}
```

Memory limits come to 18Gi, or 15Gi without the bundled MySQL, within three quarters of the tier's memory.

**OR**

##### Ideal

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Deployment
      name: ai-architect-config
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "1000m", memory: 1Gi}
  - target:
      kind: Deployment
      name: ai-architect-manager
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 4Gi}
  - target:
      kind: Deployment
      name: ai-architect-provider
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 8Gi}
  - target:
      kind: Deployment
      name: ai-architect-tracker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "500m", memory: 1Gi}
  - target:
      kind: Deployment
      name: ai-architect-worker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits/cpu
        value: "8000m"          # memory limit: WORKER_MEMORY_LIMIT above
  - target:
      kind: StatefulSet
      name: ai-architect-temporal
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "2000m", memory: 4Gi}
  - target:  # bundled MySQL only
      kind: Deployment
      name: ai-architect-mysql
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 4Gi}
```

Memory limits come to 34Gi, or 30Gi without the bundled MySQL, within three quarters of the tier's memory.

**OR**

##### Enterprise

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Deployment
      name: ai-architect-config
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "1000m", memory: 2Gi}
  - target:
      kind: Deployment
      name: ai-architect-manager
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "8000m", memory: 8Gi}
  - target:
      kind: Deployment
      name: ai-architect-provider
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "8000m", memory: 24Gi}
  - target:
      kind: Deployment
      name: ai-architect-tracker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "1000m", memory: 2Gi}
  - target:
      kind: Deployment
      name: ai-architect-worker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits/cpu
        value: "16000m"          # memory limit: WORKER_MEMORY_LIMIT above
  - target:
      kind: StatefulSet
      name: ai-architect-temporal
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 8Gi}
  - target:  # bundled MySQL only
      kind: Deployment
      name: ai-architect-mysql
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits
        value: {cpu: "4000m", memory: 8Gi}
```

Memory limits come to 76Gi, or 68Gi without the bundled MySQL, within three quarters of the tier's memory.

Each limit must be at least its request, or Kubernetes refuses the pod; the validator reports it first (check V14). The bundled MySQL's buffer pool is fixed at 1G in its `my.cnf`, so its limit caps MySQL's memory; it does not give it more cache.

The nodes that run AI Architect need the requests free in total, and one node must also hold cis-worker's memory limit. If a repository is larger than 5 GB, add half again to the memory and storage values, and raise `CIS_REPO_SIZE_LIMIT` ([Indexing](#indexing)).

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "Deployment" or .kind == "StatefulSet") | .metadata.name + " " + (.spec.template.spec.containers[0].resources | tojson)'
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "PersistentVolumeClaim") | .metadata.name + " " + .spec.resources.requests.storage'
kubectl kustomize aiarchitect/overlays/prod | grep -n 'CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB:'
```

Each workload, claim and the heap show your values.

### Reference

<details>

<summary>Value rules</summary>

- Each value is a Kubernetes quantity: `500m` or `2` for CPU, `512Mi` or `4Gi` for memory and storage. `7g` is not one.
- A request above its limit is refused; the validator reports it first (check V14).
- A patch of your overlay runs after the component, so it wins over the entry for the same field.
- `CIS_*_CPU_LIMIT`, `CIS_*_MEMORY_LIMIT` and the other `*_LIMIT` keys of `platform.env` size nothing; use this entry and patches.
- A namespace with a `ResourceQuota` on limits refuses pods without them; give each service a limit with a patch as above.

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `<SERVICE>_CPU_REQUEST` | CPU the scheduler reserves for the service's container. `<SERVICE>` is `CONFIG`, `MANAGER`, `PROVIDER`, `TRACKER`, `WORKER`, `TEMPORAL` or `MYSQL`. By default, no service has a CPU limit, so a service may use more CPU when its node has it free. **Raise it when:** the service is slow under load and `kubectl top pod` shows it at or above its request. | **Type:** CPU quantity; **Default:** 250m (config, tracker), 500m (Temporal, MySQL), 1000m (manager, provider, worker); **Valid values:** A CPU quantity: `500m`, `2`; **Set in:** `bitoarch-resources` |
| `<SERVICE>_MEMORY_REQUEST` | Memory the scheduler reserves for the service's container. By default, only cis-worker has a memory limit; the others may use more when their node has it free. **Raise it when:** the service's steady memory use is above its request, so the scheduler places it on a node with room. | **Type:** Memory quantity; **Default:** 256Mi (config, tracker), 1Gi (all others); **Valid values:** A memory quantity: `512Mi`, `4Gi`; **Set in:** `bitoarch-resources` |
| `WORKER_MEMORY_LIMIT` | Hard memory cap of cis-worker. A worker that goes past it is stopped with `OOMKilled` and restarted. The heap of the worker's Node.js indexer must fit inside it. **Raise it when:** large repositories stop with `JavaScript heap out of memory`, or the worker restarts with `OOMKilled`; raise the heap with it. | **Type:** Memory quantity; **Default:** `7Gi`; **Valid values:** A memory quantity at or above `WORKER_MEMORY_REQUEST`; **Set in:** `bitoarch-resources` |
| `<VOLUME>_STORAGE_SIZE` | Storage request of the claim `bitoarch-<volume>`. `<VOLUME>` is `DATA`, `WINGMAN`, `BACKUPS`, `TEMP`, `LOGS`, `INSIGHTS` or `MYSQL`. With `storage-eks-static` it also sets the volume's capacity. **Change it:** before the first apply when you can; later it can only grow, and only when the storage class allows volume expansion. | **Type:** Storage quantity; **Default:** DATA 20Gi, BACKUPS 10Gi, MYSQL 10Gi, the others 5Gi; **Valid values:** A storage quantity: `100Gi`; **Set in:** `bitoarch-resources` |
| `CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB` | Heap of the Node.js indexer that cis-worker runs for the basic index of each repository, in MB. It goes in `bitoarch-env-all`. The worker lowers a heap above its memory limit less a quarter of it, at least 1024 MB. **Raise it:** together with `WORKER_MEMORY_LIMIT`: 7680 for 10Gi, 9216 for 12Gi, 12288 for 16Gi, 18432 for 24Gi. | **Type:** Integer (MB); **Default:** `5120`; **Valid values:** A whole number above 0; anything else keeps 5120; **Set in:** `bitoarch-env-all` |

</details>

## Concurrency

cis-worker runs indexing as Temporal activities on separate queues: Git operations, code indexing, LLM calls, and bookkeeping. Each queue has its own width per worker pod. Pick the outcome you need and add its block to your overlay's `kustomization.yaml`.

### Choose your setup

| You want | Setup | Trade-off |
|----|----|----|
| Many repositories indexed in less time | **Parallel indexing** | Each parallel indexer holds its own heap, so cis-worker needs a higher memory limit. |
| Shorter AI indexing | **More LLM throughput** | More requests per minute to your LLM provider: watch its rate limits and quota. |
| Fewer rate-limit errors from the LLM provider | **Fewer rate limits** | AI indexing takes longer. |
| Faster cloning and fetching of many repositories | **Faster Git operations** | More load on your Git server, the network and the `bitoarch-data` volume. |

The width applies per cis-worker pod. A change restarts the workloads on the next apply.

### Add it to your overlay

#### Parallel indexing

By default one pod indexes one repository at a time. Two parallel indexing activities let a large batch finish sooner, as long as the worker has the memory: each activity can start its own Node.js indexer with a heap of 5120 MB, so two need a memory limit of about 14Gi. The memory line needs the component `resources` in your overlay.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - TEMPORAL_TASK_QUEUE_INDEXING_CONCURRENCY=2
  - name: bitoarch-resources
    behavior: merge
    literals:
      - WORKER_MEMORY_LIMIT=14Gi
```

For more CPU per indexer, raise `WORKER_CPU_REQUEST` in the same entry.

**OR**

#### More LLM throughput

AI indexing sends its LLM calls through their own queue. A wider queue runs more of those calls at once, and the factor raises the parallel work inside each indexing run. Together they shorten AI indexing until your provider's rate limit is reached; beyond it, requests are throttled and retried, and nothing is gained.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - TEMPORAL_TASK_QUEUE_LLM_CONCURRENCY=4
      - CIS_LLM_CONCURRENCY_FACTOR=2
```

Raise them step by step, and check the provider's quota first, for example the Bedrock tokens-per-minute quota of your model and Region.

**OR**

#### Fewer rate limits

When the provider answers with HTTP 429, or `ThrottlingException` on Bedrock, run fewer calls at once. A factor below 1 reduces the parallel work inside each indexing run.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - TEMPORAL_TASK_QUEUE_LLM_CONCURRENCY=1
      - CIS_LLM_CONCURRENCY_FACTOR=0.5
```

**OR**

#### Faster Git operations

Clones, fetches and branch lookups run on the Git queue. A wider queue clones more repositories at once when you add many in one go. Check that your Git server allows that many parallel connections from one client.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - TEMPORAL_TASK_QUEUE_GIT_CONCURRENCY=16
```

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E 'TEMPORAL_TASK_QUEUE_|CIS_LLM_CONCURRENCY_FACTOR:|TEMPORAL_WORKFLOW_(REPO|CHECKPOINT)|GIT_INSIGHTS_WINGMAN_CONCURRENCY:'
```

Only `TEMPORAL_TASK_QUEUE_INDEXING_CONCURRENCY` and `CIS_LLM_CONCURRENCY_FACTOR` are in the package's `platform.env`. For the other keys on this page the validator warns that they are not keys of this release (check V5); cis-worker reads them all the same.

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `TEMPORAL_TASK_QUEUE_INDEXING_CONCURRENCY` | The number of code-indexing activities one cis-worker pod runs at once: the basic indexer, the code graph and TF-IDF. **Change it when:** many repositories wait to be indexed and the worker has memory for one more indexer per step. | **Type:** Integer; **Default:** `1` in the package; **Valid values:** A whole number; `0` or less removes the cap; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_TASK_QUEUE_LLM_CONCURRENCY` | The number of LLM activities one cis-worker pod runs at once: the AI index steps (repository summary, edges, linking, clustering), ticket insights and custom instructions. **Change it when:** AI indexing is slow and the provider's quota has room, or lower it when the provider throttles. | **Type:** Integer; **Default:** `2`; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `CIS_LLM_CONCURRENCY_FACTOR` | Multiplies the parallel LLM work inside one indexing run: each parallel and sub-agent setting of the indexer becomes the setting times the factor, rounded up. It does not change the width of the LLM queue. **Change it when:** together with the LLM queue width, to raise or lower the load on the LLM provider. | **Type:** Decimal; **Default:** `1`, which leaves the indexer's settings as they are; **Valid values:** A number above 0; fractions such as `0.5` are allowed; above `3` counts as `3`; anything else counts as `1`; **Set in:** `bitoarch-env-all`; **Read by:** cis-manager, which writes the scaled settings for the indexer |
| `TEMPORAL_TASK_QUEUE_GIT_CONCURRENCY` | The number of Git activities one cis-worker pod runs at once: clones, the disk-space check before a clone, branch lookups and the fetches of Git insights. **Change it when:** you add many repositories at once and your Git server accepts more parallel connections. | **Type:** Integer; **Default:** `8`; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_TASK_QUEUE_TRACKING_CONCURRENCY`, `TEMPORAL_TASK_QUEUE_TRACKING_POLLERS` | Width and pollers of the queue for bookkeeping activities: repository metadata, audit records, backups of metadata and analytics events. They are short database calls. **Change it when:** rarely; keep the defaults unless Bito advises otherwise. | **Type:** Integer; **Default:** `75` activities, `5` pollers; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_TASK_QUEUE_CLEANUP_CONCURRENCY`, `TEMPORAL_TASK_QUEUE_CLEANUP_POLLERS` | Width and pollers of the queue that removes checkpoints and workspace folders after a run. **Change it when:** rarely; keep the defaults unless Bito advises otherwise. | **Type:** Integer; **Default:** `75` activities, `5` pollers; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_TASK_QUEUE_WORKFLOW_EXEC_SIZE`, `TEMPORAL_TASK_QUEUE_WORKFLOW_POLLERS` | The number of workflow tasks one cis-worker pod processes at once, and the pollers that fetch them. Workflow tasks only decide the next step; the work itself runs as activities on the queues above. **Change it when:** rarely; keep the defaults unless Bito advises otherwise. | **Type:** Integer; **Default:** `250` tasks, `10` pollers; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_WORKFLOW_REPO_CONCURRENCY` | The number of repository pipelines one workspace run drives at once. Each pipeline still waits for a free slot on the Git, indexing and LLM queues, so those widths decide the real parallelism. **Change it when:** rarely; lower it to spread a very large workspace over a longer time. | **Type:** Integer; **Default:** `50`; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `TEMPORAL_WORKFLOW_CHECKPOINT_CLEANUP` | The number of checkpoint clean-ups that run at once when a workspace run finishes. **Change it when:** rarely; keep the default unless Bito advises otherwise. | **Type:** Integer; **Default:** `20`; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `GIT_INSIGHTS_WINGMAN_CONCURRENCY` | The number of Wingman analyses that Git insights runs at once. **Change it when:** Git insights takes long and the LLM provider's quota has room. | **Type:** Integer; **Default:** `4`; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |

</details>

## Indexer memory

cis-worker indexes each repository with a Node.js indexer, whose heap is kept inside the worker's memory limit, and skips a repository larger than the repository size limit. Size both for the repositories you index and add the blocks to your overlay's `kustomization.yaml`.

### Memory limit and heap

Pick the worker's memory limit; the heap is set to match. Each pair assumes one indexer at a time. With [parallel indexing](#concurrency), every indexer holds its own heap, so size the limit for all of them: memory limit ≥ indexers × heap ÷ 0.75.

**You need:** the component `resources` in your overlay, listed under `components:` as `- ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/resources`.

#### 10Gi

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB=7680
  - name: bitoarch-resources
    behavior: merge
    literals:
      - WORKER_MEMORY_LIMIT=10Gi
```

**OR**

#### 12Gi

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB=9216
  - name: bitoarch-resources
    behavior: merge
    literals:
      - WORKER_MEMORY_LIMIT=12Gi
```

**OR**

#### 16Gi

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB=12288
  - name: bitoarch-resources
    behavior: merge
    literals:
      - WORKER_MEMORY_LIMIT=16Gi
```

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB:'
kubectl kustomize aiarchitect/overlays/prod | yq 'select(.kind == "Deployment" and .metadata.name == "ai-architect-worker") | .spec.template.spec.containers[0].resources.limits.memory'
```

### Repository size limit

cis-manager skips a repository larger than `CIS_REPO_SIZE_LIMIT`, 5 GiB by default, with the reason "Repository size (… bytes) exceeds limit (… bytes)". To index larger repositories, raise the limit, and raise the worker's memory limit and heap above with it: a larger repository needs a larger heap.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_REPO_SIZE_LIMIT=10737418240   # 10 GiB, in bytes; package default 5 GiB
```

The value is in bytes: 10 GiB is `10737418240`, 20 GiB is `21474836480`.

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'CIS_REPO_SIZE_LIMIT:'
```

### Reference

<details>

<summary>Symptoms of too little memory</summary>

| Symptom | Cause |
|----|----|
| `JavaScript heap out of memory` in the worker's log | The heap is too small for the repository. |
| The worker pod restarts with the reason `OOMKilled` | The worker ran past its memory limit. Raise the limit, or lower `TEMPORAL_TASK_QUEUE_INDEXING_CONCURRENCY` so fewer indexers run at once. |
| A repository is skipped with "Repository size (… bytes) exceeds limit (… bytes)" | It is larger than `CIS_REPO_SIZE_LIMIT`. |

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `CIS_MODULE_BASIC_INDEX_NODE_HEAP_MB` | Heap of the Node.js indexer that cis-worker starts for the basic index of each repository, in MB. The worker passes it to the indexer as `--max-old-space-size`, after lowering it to its memory limit less a quarter, at least 1024 MB: at the default limit of 7Gi that ceiling is 5376 MB. Raising only the limit leaves the heap at 5120 MB; raising only the heap stops at the ceiling. **Not the same as:** `NODE_MAX_OLD_SPACE_SIZE`, which does not set the indexer's heap. | **Type:** Integer (MB); **Default:** `5120`; **Valid values:** A whole number above 0; anything else keeps 5120; **Set in:** `bitoarch-env-all`; **Read by:** cis-worker |
| `WORKER_MEMORY_LIMIT` | Hard memory cap of cis-worker, in the entry `bitoarch-resources`. Every indexer the worker runs at once shares it. | **Type:** Memory quantity; **Default:** `7Gi`; **Valid values:** A memory quantity at or above `WORKER_MEMORY_REQUEST`; **Set in:** `bitoarch-resources` |
| `CIS_REPO_SIZE_LIMIT` | The largest repository AI Architect indexes, in bytes. A larger repository is skipped with the reason "Repository size (… bytes) exceeds limit (… bytes)". | **Type:** Integer (bytes); **Default:** `5368709120` (5 GiB); **Valid values:** A whole number of bytes above 0. `0` or less skips every repository; a value that is not a whole number is ignored, and cis-manager then uses its built-in 500 MiB; **Set in:** `bitoarch-env-all`; **Read by:** cis-manager and the `bitoarch` CLI |

</details>

## SSO

Single sign-on lets MCP clients sign in as users instead of with the shared MCP access token. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`.

### Choose your setup

| Your environment | Setup |
|----|----|
| Users sign in with their Bito accounts. | **Bito sign-in** |
| Your workspace signs in through its own identity provider. | **Enterprise identity provider** |
| MCP clients use the shared token. | **Off** |

SSO signs users in through Bito, so the cluster must reach Bito's hosts. An install with `BITO_CONNECTIVITY=offline` cannot use it. MCP clients sign in through your ingress, which routes the provider's sign-in paths ([MCP sign-in paths](#mcp-sign-in-paths)).

### Add it to your overlay

#### Bito sign-in

**You need:** your Bito workspace ID, `<WORKSPACE_ID>`.

##### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - XMCP_SSO_ENABLED=true
      - XMCP_SSO_DEFAULT_PROVIDER=descope
      - XMCP_SSO_DEFAULT_WORKSPACE_ID=<WORKSPACE_ID>
      - MCP_OAUTH_ENABLED=true
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E 'XMCP_SSO_(ENABLED|DEFAULT_PROVIDER|DEFAULT_WORKSPACE_ID):'
```

**OR**

#### Enterprise identity provider

**You need:** a workspace that Bito allows SSO, and the running provider: the tenant is created through it.

##### Add to your overlay

The settings come from the SSO tenant, which is created through the running provider: **Set up SSO** in [Configure the platform](#configure-the-platform) gives the block to add.

**OR**

#### Off

Clients send `Authorization: Bearer <mcp-access-token>`, the `mcp-access-token` of your secret.

##### Add to your overlay

Nothing. This is the package's setting.

### Optional changes

<details>

<summary>Session length and sessions per user</summary>

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - XMCP_SSO_SESSION_DURATION=3600       # seconds; package default 360
      - XMCP_SSO_SESSION_MAX_CONCURRENT=5    # package default 2
```

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `XMCP_SSO_ENABLED` | Turns on single sign-on for MCP clients in cis-provider. Off, clients authenticate with the shared `mcp-access-token`. | **Type:** Boolean; **Default:** `false`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all`; **Read by:** cis-provider |
| `XMCP_SSO_DEFAULT_PROVIDER` | The sign-in service behind SSO. | **Type:** String; **Default:** `descope`; **Valid values:** `descope`, the only one supported; **Set in:** `bitoarch-env-all` |
| `XMCP_SSO_DEFAULT_WORKSPACE_ID` | The Bito workspace whose users sign in. | **Type:** Integer; **Default:** Empty; **Valid values:** Your workspace ID, a number; **Set in:** `bitoarch-env-all` |
| `MCP_OAUTH_ENABLED` | Enables OAuth on the `/mcp` endpoint, which SSO sign-in uses. | **Type:** Boolean; **Default:** `true` in the package; **Valid values:** `true`, `false`; keep `true` with SSO; **Set in:** `bitoarch-env-all` |
| `XMCP_SSO_PROJECT_ID`, `XMCP_SSO_TENANT_ID` | Identify the SSO tenant created for your workspace. Both come from the tenant setup in Configure the platform; you do not choose them. **Applies to:** enterprise identity provider only. | **Type:** String; **Default:** Empty; **Set in:** `bitoarch-env-all` |
| `xmcp-sso-tenant-key` | Management key of the SSO tenant, from the tenant setup. It is a property of your secret, not a `literals` line. **Applies to:** enterprise identity provider only. | **Type:** String; **Default:** Empty; **Set in:** Your secret, not `literals` |
| `XMCP_SSO_SESSION_DURATION` | How long an SSO session lasts before the user signs in again, in seconds. | **Type:** Integer (seconds); **Default:** `360` in the package; **Valid values:** A whole number of seconds; **Set in:** `bitoarch-env-all` |
| `XMCP_SSO_SESSION_MAX_CONCURRENT` | How many SSO sessions one user may hold at once, for example from several MCP clients. | **Type:** Integer; **Default:** `2` in the package; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all` |

</details>

## Indexing

Set when indexing runs, how large a repository may be and which branches are indexed. Pick the area and add its block to your overlay's `kustomization.yaml`.

### Add it to your overlay

#### Schedule

The starting schedule of a new install. A value is a duration (`30m`, `6h`, `1d`, `1w`, `1mo`) or a cron expression.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - SCHEDULER_BASIC_INDEX_INTERVAL=6h      # basic index; package default 1h
      - SCHEDULER_INDEX_INTERVAL=0 2 * * *     # full index at 02:00; package default 1d
```

**OR**

#### Repository size

The largest repository indexed, in bytes.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_REPO_SIZE_LIMIT=10737418240   # 10 GiB; package default 5 GiB
```

**OR**

#### Branches

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - CIS_MODULE_XMCP_MAX_BRANCHES_PER_REPO=10   # package default 50
      - CIS_MODULE_XMCP_ACTIVE_BRANCH_DAYS=30      # package default 60
```

To index only each repository's default branch, set `CIS_MODULE_XMCP_DEFAULT_BRANCH_ONLY=true`.

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E 'SCHEDULER_|CIS_REPO_SIZE_LIMIT:|CIS_MODULE_XMCP_'
```

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `SCHEDULER_BASIC_INDEX_INTERVAL` | How often the basic index of each repository runs: code search and symbols. It sets the starting schedule of a new install; once the schedule is saved, the console's **Schedule** page changes it. | **Type:** Duration or cron; **Default:** `1h` in the package; **Valid values:** A duration (`30m`, `6h`, `1d`, `1w`, `1mo`) or a five-field cron expression; at least one second; **Set in:** `bitoarch-env-all`; **Read by:** cis-config |
| `SCHEDULER_INDEX_INTERVAL` | How often the full index runs, AI index included. Starting schedule only, as above. | **Type:** Duration or cron; **Default:** `1d` in the package; **Valid values:** As above; **Set in:** `bitoarch-env-all` |
| `CIS_SCHEDULER_ENABLED` | Runs the scheduled index runs. With `false`, indexing runs only when started by hand. | **Type:** Boolean; **Default:** `true`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all`; **Read by:** cis-manager |
| `CIS_REPO_SIZE_LIMIT` | The largest repository AI Architect indexes, in bytes. A larger repository is skipped with the reason "Repository size (… bytes) exceeds limit (… bytes)". | **Type:** Integer (bytes); **Default:** `5368709120` (5 GiB); **Valid values:** A whole number of bytes above 0. `0` or less skips every repository; a value that is not a whole number is ignored, and cis-manager then uses its built-in 500 MiB; **Set in:** `bitoarch-env-all`; **Read by:** cis-manager and the `bitoarch` CLI |
| `CIS_MODULE_XMCP_DEFAULT_BRANCH_ONLY` | Indexes only each repository's default branch. It excludes the two branch settings below, and the indexer stops the run if the working tree is on another branch, so turn it on deliberately. | **Type:** Boolean; **Default:** `false`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all` |
| `CIS_MODULE_XMCP_MAX_BRANCHES_PER_REPO` | The most branches indexed per repository. | **Type:** Integer; **Default:** `50`; **Valid values:** A whole number above 0; **Set in:** `bitoarch-env-all` |
| `CIS_MODULE_XMCP_ACTIVE_BRANCH_DAYS` | Indexes only branches with a commit in this many days. | **Type:** Integer (days); **Default:** `60`; **Valid values:** A whole number of days; **Set in:** `bitoarch-env-all` |

</details>

## Proxy

Route the services' outbound HTTPS through your proxy. Add the block to your overlay's `kustomization.yaml`.

### Add it to your overlay

**You need:** the proxy's address, and the hosts that must bypass it.

#### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - HTTPS_PROXY=http://proxy.internal.example:3128
      - HTTP_PROXY=http://proxy.internal.example:3128
      - NO_PROXY=localhost,127.0.0.1,mysql,ai-architect-config,ai-architect-manager,ai-architect-provider,ai-architect-temporal,ai-architect-worker,ai-architect-tracker,ai-architect-mysql,.svc,.cluster.local,169.254.169.254,169.254.170.23
```

`NO_PROXY` replaces the package's value, so it lists every service name, and the two AWS credential addresses: the instance metadata service (`169.254.169.254`) and the EKS Pod Identity Agent (`169.254.170.23`). Without them the AWS SDK sends its credential calls to the proxy, and Bedrock gets no role. Also add your VPC CIDR and the cluster's service CIDR if pods reach other addresses directly, and on an IPv6 cluster the agent's IPv6 address `fd00:ec2::23`. Add your database host when it is outside the cluster, and the license server's host in license-server mode.

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E '(HTTPS?|NO)_PROXY:'
```

### Reference

<details>

<summary>What the proxy does not cover</summary>

The Wingman agent's AWS calls (Bedrock, STS) do not use the proxy. Allow them direct egress to the Bedrock and STS endpoints of your Region.

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `HTTPS_PROXY`, `HTTP_PROXY` | Proxy for the services' outbound HTTPS and HTTP calls. | **Type:** URL; **Default:** Empty: direct connections; **Valid values:** A proxy URL, for example `http://proxy.internal.example:3128`; **Set in:** `bitoarch-env-all` |
| `NO_PROXY` | Hosts reached directly, without the proxy. A line in your overlay replaces the package's list, so it repeats the service names. **Add:** `ai-architect-tracker` and `ai-architect-mysql`, your database host when it is outside the cluster, and the license server's host. | **Type:** Comma-separated list; **Default:** `localhost,127.0.0.1,mysql,ai-architect-config,ai-architect-manager,ai-architect-provider,ai-architect-temporal,ai-architect-worker`; **Valid values:** A comma-separated list of hosts and domain suffixes such as `.svc`; **Set in:** `bitoarch-env-all` |

</details>

## Logging

Raise the log level of the services and the indexer while you investigate a problem. Add the block to your overlay's `kustomization.yaml`, and remove it when you are done: debug output is large.

### Add it to your overlay

#### Add to your overlay

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - LOG_LEVEL=debug
      - CIS_MODULE_XMCP_DEBUG=true
```

#### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n -E 'LOG_LEVEL:|CIS_MODULE_XMCP_DEBUG:'
```

### Reference

<details>

<summary>Read the logs</summary>

```bash
kubectl -n ai-architect logs deploy/ai-architect-manager --since=1h
kubectl -n ai-architect logs deploy/ai-architect-worker --since=1h
kubectl -n ai-architect logs deploy/ai-architect-config --since=1h
```

</details>

<details>

<summary>Glossary</summary>

| Property | Description | Details |
|----|----|----|
| `LOG_LEVEL` | Log level of cis-config, cis-manager and cis-worker. **Set it to `debug`:** while you investigate a problem; debug output is large. | **Type:** String; **Default:** `info`; **Valid values:** `debug` for more detail, `info`; **Set in:** `bitoarch-env-all` |
| `CIS_MODULE_XMCP_DEBUG` | Verbose output of the indexer in the worker's log, including the error text of the tools it runs, which the normal log leaves out. **Turn it on:** when you reproduce an indexing failure. | **Type:** Boolean; **Default:** `false`; **Valid values:** `true`, `false`; **Set in:** `bitoarch-env-all` |

</details>

## Validate the overlay

Check the rendered overlay on your workstation before anything reaches the cluster.

### Check for leftover placeholders

The validator does not detect a placeholder you forgot to replace. Search the build:

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -nE '111122223333|us-east-1|example\.com|fs-0000|fsap-0000|<[A-Z_]+>'
```

No output means no placeholder is left. If your Region is `us-east-1`, read the matching lines instead.

<details>

<summary>Placeholders by component</summary>

| Component | Placeholder | Step |
|----|----|----|
| `external-secrets` | `arn:aws:iam::111122223333:role/ai-architect-secrets-reader`, `us-east-1` | [Provide secrets](#provide-secrets) |
| `irsa` | `arn:aws:iam::111122223333:role/ai-architect-bedrock` | [Grant Bedrock access](#grant-bedrock-access) |
| `web-identity` | The same ARN and `us-east-1`, in two Deployments | [Grant Bedrock access](#grant-bedrock-access) |
| Ingress components | `ai-architect.example.com` | [Configure ingress](#configure-ingress) |
| `byo-ingress-alb` | also `arn:aws:acm:us-east-1:111122223333:certificate/your-certificate-id` | [Configure ingress](#configure-ingress) |
| `storage-eks-static` | `fs-00000000000000000`, `fsap-...` | [Configure storage](#configure-storage) |

</details>

### Run the validator

Run it from the package folder:

```bash
cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>
bash validate/validate.sh --contract contract.yaml --overlay ../overlays/prod
```

| Exit status | Meaning                 |
|-------------|-------------------------|
| `0`         | No errors               |
| `1`         | At least one error      |
| `2`         | A usage or tool problem |

For a CI pipeline, add `--format json`. Each finding names its check; see [Validator checks](#validator-checks).

> [!IMPORTANT]
> An unknown setting key is only a warning, so a typo does not fail the run. Read the warnings; do not rely on the exit status alone.

Example: an overlay with a typo (`LOG_LEVL`) and a credential in the settings (`JIRA_API_TOKEN`) reports:

```
WARN  V5 ConfigMap bitoarch-env-all-9mb28mgc4c: JIRA_API_TOKEN is not a key of this release
WARN  V5 ConfigMap bitoarch-env-all-9mb28mgc4c: LOG_LEVL is not a key of this release
ERROR V6 ConfigMap bitoarch-env-all-9mb28mgc4c: JIRA_API_TOKEN is a credential key; deliver it through a Secret
ERROR V6 ConfigMap bitoarch-env-shared: JIRA_API_TOKEN is a credential key; deliver it through a Secret
```

## Deploy

Apply the overlay in stages with the tool you use, into the namespace you created in [Create the namespace](#create-the-namespace).

### Before you apply

Make sure these are in place: the namespace, the AWS resources, the database, the operators and controllers, the storage classes, the TLS Secret (NGINX components only) and the DNS record.

### Apply

#### kubectl

Run from the package folder, with your overlay and namespace:

```bash
bash kubectl/apply-stages.sh ../overlays/prod ai-architect
```

The script applies the five stages `infra`, `pre`, `db`, `app` and `post`, and waits after each one. When it finishes, it prints:

```
All stages applied
```

> [!NOTE]
> `All stages applied` means every wait succeeded. It does not prove every prerequisite is met: a missing Reloader or a refused Bedrock call does not stop the run. Continue with [Verify the deployment](#verify-the-deployment).

> [!IMPORTANT]
> On a cluster with Cluster Autoscaler, or another that adds nodes on demand, give new nodes five minutes:
>
> ``` bash
> STUCK_SECONDS=300 bash kubectl/apply-stages.sh ../overlays/prod ai-architect
> ```
>
> The script stops a rollout wait early when a pod of the new revision has not been scheduled, or cannot pull its image or create its container, for `STUCK_SECONDS` (two minutes by default), or has restarted three times in a crash loop. A new node can take longer than two minutes.

<details>

<summary>What each stage applies and waits for</summary>

| Stage | Applies | Waits for (timeout) |
|----|----|----|
| `infra` | ServiceAccounts, ConfigMaps, claims, secret objects, the Wingman seed Job, the bundled MySQL | ExternalSecrets Ready (300 s); Wingman streamed into the seed Job, without `wingman-image`; seed Job (600 s); bundled MySQL (600 s) |
| `pre` | The preflight Job (with `preflight`) | Preflight complete (600 s) |
| `db` | The two schema Jobs | Both complete (900 s) |
| `app` | Deployments, Temporal, Services, Ingresses | Rollouts (900 s each) |
| `post` | Temporal post-deploy and post-check Jobs | Both complete (1200 s) |
| (all) | The whole overlay once more |  |

</details>

<details>

<summary>If the run stops</summary>

The script prints a line that starts with `Stopped:`. Earlier stages stay applied. A failed Job stays failed, and a wait on it ends only at its timeout. Read the Job's log, fix the cause, delete the Job and run the same command again:

```bash
kubectl -n ai-architect logs job/ai-architect-preflight-<release>
kubectl -n ai-architect delete job ai-architect-preflight-<release>
```

When a rollout stopped on a pod that cannot start, the `Stopped:` line names the pod and gives the `kubectl describe pod` and `kubectl logs` commands for it.

When a container restarted during the run, the script lists each one at the end with its restarts and last reason. A pod that crashed and came back hides a problem the rollout waits cannot see, for example the database going away while the bundled MySQL moved to another node.

- When all their pods are Ready and stay so, the run ends as usual, after a `Warning:` line. Read the log from before the restart to see why it happened.
- When one of them is not Ready, the run stops with a `Stopped:` line, although every stage was applied. Read the log from before the restart, fix the cause, then run the same command again.

```bash
kubectl -n ai-architect logs <POD> -c <CONTAINER> --previous
```

A Job's pod is gone when its node is removed, and `kubectl logs job/<JOB>` then shows nothing. Each Job also writes its log to the data volume, one file per attempt:

```bash
kubectl -n ai-architect exec deployment/ai-architect-config -c config -- ls -l /opt/bito/ai-architect/job-logs
kubectl -n ai-architect exec deployment/ai-architect-config -c config -- cat /opt/bito/ai-architect/job-logs/<file>
```

</details>

**OR**

#### Argo CD

1.  Add `wingman-image` to `components:` ([Choose where Wingman comes from](#create-the-overlay)). Without it, Argo CD does not stream the Wingman copy: run `bash kubectl/seed-wingman.sh ../overlays/prod ai-architect` from the package folder within ten minutes of each sync that creates a new seed Job, or wave 0 fails.
2.  Add `ordering-argocd` as the **last** entry of `components:`. It maps the five stages to sync waves 0 to 4 and keeps the volume claims on prune and delete.
3.  Copy `argocd/application.yaml` from the package and set `repoURL`, `targetRevision`, `path`, `destination.namespace`, `metadata.namespace` and `project`.
4.  The namespace must exist ([Create the namespace](#create-the-namespace)); the Application does not create it.
5.  Apply the Application:

```bash
kubectl apply -f application.yaml
```

> [!IMPORTANT]
> The ingress controller must publish a load-balancer address in the Ingresses' status, or the `app` wave never completes. The storage classes must bind claims immediately (`efs-sc` does), or wave 0 never completes.

**OR**

#### Flux

1.  Add `wingman-image` to your overlay's `components:` ([Choose where Wingman comes from](#create-the-overlay)). Without it, Flux does not stream the Wingman copy: run `bash kubectl/seed-wingman.sh ../overlays/prod ai-architect` from the package folder within ten minutes of each reconcile that creates a new seed Job, or `ai-architect-infra` fails.
2.  Copy `flux/` from the package into your repository. Do not add `ordering-argocd`.
3.  In each `stages/<stage>/kustomization.yaml`, change `../../../examples/overlays/eks-prod` to the path of your overlay.
4.  In `kustomizations.yaml`, replace `ai-architect-deploy`, `flux-system` and each `path`.
5.  The namespace must exist ([Create the namespace](#create-the-namespace)).

> [!IMPORTANT]
> The five Flux Kustomizations depend on each other. Change them together; never delete, rename or narrow one on its own.

## Verify the deployment

Confirm every Job finished, every pod is ready, and the platform answers on your host.

### Check Jobs and pods

```bash
kubectl -n ai-architect get jobs -l app.kubernetes.io/version=<VERSION>
kubectl -n ai-architect get pods
```

Every Job shows `Complete` and every pod is `Running` and ready.

### Read the checks

```bash
kubectl -n ai-architect logs job/ai-architect-preflight-<release>     # checks P1 to P8 ok
kubectl -n ai-architect logs job/ai-architect-post-check-<release>    # starts with "Post-check passed:"
```

### Call the platform

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://<YOUR_HOST>/api/config/health
```

The command prints the HTTP status code of cis-config's health endpoint through your ingress.

> [!NOTE]
> The post-check shows that the services answer inside the cluster. The platform is not configured yet: it has no LLM provider, Git access or repositories. Continue with [Configure the platform](#configure-the-platform).

<details>

<summary>Workloads rolled out</summary>

```bash
kubectl -n ai-architect wait --for=condition=Available deployment --all --timeout=120s
kubectl -n ai-architect rollout status statefulset/ai-architect-temporal --timeout=120s
kubectl -n ai-architect get deploy,statefulset -o wide
```

Every Deployment reports `condition met`, and Temporal `rolled out`.

</details>

<details>

<summary>Services answer inside the cluster</summary>

Each service answers `200` on `/health` without a key:

```bash
for svc in config:8081 manager:9090 provider:8080 tracker:9920; do
  kubectl -n ai-architect port-forward --address 127.0.0.1 "svc/ai-architect-${svc%%:*}" 18000:"${svc##*:}" > /dev/null 2>&1 & pf=$!
  sleep 2
  printf '%-9s ' "${svc%%:*}"; curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18000/health
  kill "$pf"
done
```

</details>

<details>

<summary>Routes through the ingress</summary>

```bash
for path in config manager provider tracker; do
  printf '%-9s ' "$path"; curl -s -o /dev/null -w '%{http_code}\n' "https://<YOUR_HOST>/api/$path/health"
done
curl -s -o /dev/null -w 'mcp       %{http_code}\n' https://<YOUR_HOST>/mcp
```

The four health paths answer `200`. `/mcp` answers `401` without a token, which shows the route and the certificate work.

</details>

<details>

<summary>Secrets, claims and restarts</summary>

```bash
kubectl -n ai-architect get externalsecret          # READY True (with external-secrets)
kubectl -n ai-architect get pvc                     # every claim Bound
kubectl -n ai-architect get pods -o 'custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[*].ready,RESTARTS:.status.containerStatuses[*].restartCount'
```

Restarts that keep climbing point to a crash loop; see [Troubleshooting](#troubleshooting).

</details>

<details>

<summary>Identity for Bedrock</summary>

```bash
kubectl -n ai-architect get deployment ai-architect-manager ai-architect-worker -o jsonpath='{range .items[*]}{.metadata.name}={.spec.template.spec.serviceAccountName}{"\n"}{end}'
kubectl -n ai-architect get serviceaccount bitoarch-bedrock-sa -o yaml | grep -E 'role-arn|eks.amazonaws.com'
```

With an identity component, both workloads run as `bitoarch-bedrock-sa`, which carries the role.

</details>

<details>

<summary>MCP with the access token</summary>

With the `bitoarch` CLI connected and `BITO_MCP_ACCESS_TOKEN` set to the `mcp-access-token` of your secret:

```bash
bitoarch mcp-test
```

It sends a `tools/list` request to the provider and lists the tools.

</details>

## Configure the platform

After the deployment, open the AI Architect Console, install the license key when the install uses an offline key, set up the `bitoarch` CLI, and finish SSO when you use an identity provider.

### Access the console

The console is cis-config's web interface at `/ui`. Pick how you reach it:

#### Ingress

For people who open the console in a browser without cluster access.

**You need:** `CIS_CONFIG_UI_ALLOW_PROXIED=true` ([Console](#console)); without it the console answers only direct requests.

1.  Open the console:

    ```
    https://<YOUR_HOST>/api/config/ui/
    ```

<details>

<summary>Find the host</summary>

```bash
kubectl -n ai-architect get ingress ai-architect-ingress -o jsonpath='{.spec.rules[0].host}{"\n"}'
```

</details>

**OR**

#### Port-forward

For a workstation with `kubectl` access to the cluster.

1.  Forward a local port to cis-config, and keep the command running:

    ```bash
    kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-config 8081:8081
    ```

2.  Open the console:

    ```
    http://localhost:8081/ui/
    ```

To keep the terminal free, run it in the background and stop it when you are done:

```bash
kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-config 8081:8081 > /dev/null 2>&1 &
```

```bash
kill %1
```

If port 8081 is taken on your workstation, kubectl stops with `address already in use`. Use another local port then, for example `18081:8081`, and open `http://localhost:18081/ui/`. Keep `--address 127.0.0.1`: without it, kubectl listens on the IPv6 loopback alone when another program has the IPv4 port, and your browser reaches that program instead, often with a `404`.

**OR**

#### Port tunnel

For a browser on your laptop when only a bastion host can reach the cluster.

1.  On the bastion, forward the port to cis-config:

    ```bash
    kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-config 8081:8081
    ```

2.  On your laptop, open a tunnel to the bastion's port 8081, and keep it running. Over SSH:

    ```bash
    ssh -N -L 8081:127.0.0.1:8081 <USER>@<BASTION_HOST>
    ```

    If kubectl on the bastion stopped with `address already in use`, a program there already has port 8081. Forward another port on the bastion in step 1, for example `18081:8081`, and tunnel to it: `-L 8081:127.0.0.1:18081`, or `"portNumber":["18081"]` below.

    Or, for an EC2 bastion, through AWS Systems Manager without an open SSH port:

    ```bash
    aws ssm start-session --region <REGION> --target <INSTANCE_ID> --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["8081"],"localPortNumber":["8081"]}'
    ```

3.  Open the console on your laptop:

    ```
    http://localhost:8081/ui/
    ```

#### After the console opens

1.  The first visit asks once for the Bito API key, `bito-api-key` of your secret, and creates the console account. Choose its user name and password.
2.  Sign in with them.
3.  Configure the platform on the console's pages: **LLM providers** (with an identity component, choose **Sign in with: IAM role of the pods**), **Git provider**, **Repositories**, **Schedule** and **License**. **Indexing** shows the progress of each repository.

A session ends after 30 minutes without use, and after 8 hours in any case. Five failed sign-ins within a minute block further tries for that minute. A forgotten password is reset with the Bito API key.

<details>

<summary>Troubleshooting</summary>

Check that cis-config answers on its health endpoint. It needs no key and returns `200`.

Through the port-forward or the tunnel:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/health
```

Through the ingress:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<YOUR_HOST>/api/config/health
```

| Symptom | Cause | Check |
|----|----|----|
| `port-forward` fails, or the health call gets no answer | cis-config is not ready | `kubectl -n ai-architect get pods -l app.kubernetes.io/component=config`, then `kubectl -n ai-architect logs deploy/ai-architect-config` |
| The health call works locally, but nothing answers on the host | DNS, the ingress or the controller | `kubectl -n ai-architect describe ingress ai-architect-ingress` and the DNS record of `<YOUR_HOST>` |
| Health returns `200` through the ingress, but the console does not open there | The console does not answer requests through the ingress | `CIS_CONFIG_UI_ALLOW_PROXIED` is `true`: `kubectl -n ai-architect exec deploy/ai-architect-config -- printenv CIS_CONFIG_UI_ALLOW_PROXIED` |
| Health returns `200`, but `/ui/` is not found anywhere | The console is turned off | `kubectl -n ai-architect exec deploy/ai-architect-config -- printenv CIS_CONFIG_UI_ENABLED` |
| The tunnel says the local port is in use | Another process holds port 8081 on that machine | Use another local port, such as `-L 18081:127.0.0.1:8081` |

</details>

### Install the license key

Only for an install in offline-key mode (`BITO_CONNECTIVITY=offline`, no license server). Online and license-server installs fetch their key at the first start; the console's **License** page shows it.

#### 1. Get the activation code

The activation code tells Bito which install to issue the key for. It contains no secrets.

##### Console

On the **License** page, under **Request a license**, select **Copy activation code**.

**OR**

##### kubectl and curl

1.  Forward a local port to cis-config, and keep it running:

    ```bash
    kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-config 8081:8081
    ```

2.  Put the Bito API key in a file `auth-header` that only you can read, as the one line `Authorization: <the Bito API key>`.

3.  Build the code from the install's license details:

    ```bash
    curl -s -H @auth-header http://127.0.0.1:8081/api/v1/license \
      | jq -c '{workspace_id, install_id, product: "ai-architect", max_major: .library.max_major,
                crit: (.library.crit // []), catalog_versions: .library.catalogs}
              + (if [.license_id, .issued_at, .kid_class] | all(. != null and . != "")
                 then {active_license_id: .license_id, active_issued_at: .issued_at, active_kid_class: .kid_class}
                 else {} end)' \
      | tr -d '\n' | base64 | tr '+/' '-_' | tr -d '=\n' | sed 's/^/BITOACT1./'; echo
    ```

The output starts with `BITOACT1.`. Keep `auth-header` for the calls below.

**OR**

##### CLI

With the CLI connected and the Bito API key in your shell (see **Install the CLI** below):

```bash
bitoarch license request
```

It prints the activation code.

#### 2. Request the key

Send the activation code to Bito support, `support@bito.ai`, or to your Bito account team. Bito returns a license key for this install.

#### 3. Add the key and restart

Add the key to your secret as the property `bito-license-key`. cis-config, cis-manager and cis-worker read it at start-up.

##### AWS Secrets Manager

For the `external-secrets` component. Save the key in a file `license.key`, then add it to the secret's JSON:

```bash
(umask 077 && aws secretsmanager get-secret-value --region <REGION> --secret-id <SECRET_REF> --query SecretString --output text > ~/platform-secret.json \
  && jq --rawfile key license.key '.["bito-license-key"] = ($key | rtrimstr("\n"))' ~/platform-secret.json > ~/platform-secret.new.json)
aws secretsmanager put-secret-value --region <REGION> --secret-id <SECRET_REF> --secret-string "file://$HOME/platform-secret.new.json"
rm -f ~/platform-secret.json ~/platform-secret.new.json license.key
```

Pull the change into the cluster at once; otherwise the ExternalSecret picks it up within the hour:

```bash
kubectl -n ai-architect annotate externalsecret bitoarch-secrets force-sync="$(date +%s)" --overwrite
```

**OR**

##### Kubernetes Secret

For a Secret `bitoarch-secrets` you created yourself. Put the key in a file `license-patch.yaml`:

*File:* `license-patch.yaml`

```yaml
stringData:
  bito-license-key: <the key from Bito>
```

```bash
kubectl -n ai-architect patch secret bitoarch-secrets --type merge --patch-file license-patch.yaml
rm -f license-patch.yaml
```

With the `reloader` component the three services restart on their own. Without it:

```bash
kubectl -n ai-architect rollout restart deployment ai-architect-config ai-architect-manager ai-architect-worker
```

#### 4. Check the license

The console's **License** page shows the installation's active key. From the CLI:

```bash
bitoarch license status
```

If you made `auth-header` for the API steps, delete it once you no longer need the calls below; it holds the Bito API key.

<details>

<summary>Check a key before you install it</summary>

On the **License** page, paste it under **Check a key**. Through the API, put it in `license-key.json` as `{"key": "<the key from Bito>"}`; nothing is stored, and `"ok": true` means the key would activate:

```bash
curl -s -X POST -H @auth-header -H 'Content-Type: application/json' -d @license-key.json http://127.0.0.1:8081/api/v1/license/validate | jq '{ok, state, expires_at}'
```

</details>

<details>

<summary>Fetch the key again (online and license server)</summary>

After the license changed at Bito or on your license server:

```bash
curl -s -X POST -H @auth-header http://127.0.0.1:8081/api/v1/license/refresh
```

A refresh that cannot reach the source keeps the saved key. A clear refusal, such as no license for the workspace, clears it, and the license becomes inactive.

When you are done with these calls, delete `auth-header`.

</details>

### Install the CLI

The package carries the commands-only `bitoarch` CLI in `bitoarch-cli/`. It runs from there, with no install, and works against the running deployment through `kubectl`.

**You need:** `kubectl` with access to the namespace, `jq`, and `curl`.

1.  Make the command available in your shell, from the folder that holds `aiarchitect/`:

    ```bash
    alias bitoarch="$PWD/aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/bitoarch-cli/scripts/bitoarch.sh"
    ```

2.  Connect it to the deployment. It checks `kubectl`, the services and their health, then saves the target as `prod`:

    ```bash
    bitoarch connect prod --namespace ai-architect
    ```

    Add `--context <KUBE_CONTEXT>` to pin a kube context, and `--allow-restart` to allow `bitoarch restart`.

3.  Give the commands that call the services the Bito API key, without it appearing in your shell history:

    ```bash
    read -rs BITO_API_KEY && export BITO_API_KEY
    ```

4.  Check:

    ```bash
    bitoarch health
    bitoarch info
    ```

The CLI is a preview. `self-update` does not update this copy; use the `bitoarch-cli/` folder of a newer package.

<details>

<summary>What the CLI does on this install</summary>

| Group | Commands |
|----|----|
| Work | `status`, `health`, `info`, `logs`, `diagnose`, `troubleshoot`, `license status`, `license request`, `license report`, `index-repos`, `index-status`, `add-repo`, `remove-repo`, `show-config`, `mcp-info`, `mcp-test`, `sso status` |
| Print the change for you to apply | `license install`, `update-api-key`, `rotate-mcp-token`, `config set connectivity`, `sso enable`, `sso disable` |
| Refused | `setup`, `upgrade`, `start`, `stop`, `update`, `uninstall`, `plugin`, `sso setup`, `sso rotate-key` |

`add-repo` and `remove-repo` change the live configuration of the deployment.

</details>

### Set up SSO

Pick the SSO setup the overlay uses:

#### Off or Bito sign-in

Nothing to do. With Bito sign-in, users sign in with their Bito accounts when an MCP client connects.

**OR**

#### Enterprise identity provider

**You need:** a workspace that Bito allows SSO, and the Bito workspace ID, `<WORKSPACE_ID>`. These steps do by hand what the installer's `bitoarch sso setup` does.

1.  Forward a local port to the provider, and keep it running:

    ```bash
    kubectl -n ai-architect port-forward --address 127.0.0.1 svc/ai-architect-provider 8080:8080
    ```

2.  Create the SSO tenant for your workspace. Put the one line `X-Internal-API-Key: <the Bito API key>` in a file `sso-header`:

    ```bash
    (umask 077 && curl -sS -f -X POST -H @sso-header -H 'Content-Type: application/json' \
      -d '{"workspace_id": <WORKSPACE_ID>, "region": "us", "provider": "descope"}' \
      http://127.0.0.1:8080/v1/internal/sso/setup > sso-setup.json)
    jq '.data | {projectId, tenantId, setupUrl}' sso-setup.json
    ```

    `sso-setup.json` also holds `.data.managementKey`, which step 3 needs, so keep the file until then and run the setup only once. If curl reports error 403, either `sso-header` does not hold the right Bito API key, or the workspace is not allowed SSO; check the key, then ask Bito.

3.  Add `.data.managementKey` to your secret as the property `xmcp-sso-tenant-key`, as for the license key above. `jq -r '.data.managementKey' sso-setup.json` prints it. Then delete `sso-setup.json`; keep `sso-header` for step 6.

4.  Add to the `bitoarch-env-all` entry of your overlay, with the `projectId` (`<PROJECT_ID>`) and `tenantId` (`<TENANT_ID>`) of step 2, and apply:

    *File:* `aiarchitect/overlays/prod/kustomization.yaml`

    ```yaml
    configMapGenerator:
      - name: bitoarch-env-all
        behavior: merge
        literals:
          - XMCP_SSO_ENABLED=true
          - XMCP_SSO_DEFAULT_PROVIDER=descope
          - XMCP_SSO_PROJECT_ID=<PROJECT_ID>
          - XMCP_SSO_TENANT_ID=<TENANT_ID>
          - XMCP_SSO_DEFAULT_WORKSPACE_ID=<WORKSPACE_ID>
          - MCP_OAUTH_ENABLED=true
    ```

5.  Open the `setupUrl` of step 2 in a browser and connect your identity provider there. The link expires; ask Bito for a new one if it has.

6.  Check the tenant, then delete `sso-header`:

    ```bash
    curl -s -X POST -H @sso-header -H 'Content-Type: application/json' \
      -d '{"workspace_id": <WORKSPACE_ID>}' \
      http://127.0.0.1:8080/v1/internal/sso/verify-tenant
    ```

With the CLI, `bitoarch sso status` shows whether SSO is on and whether an identity provider is set up.

### Reference

<details>

<summary>API calls on this page</summary>

| Method and path | Service | Purpose |
|----|----|----|
| `GET /health` | cis-config, port 8081 | Health check; no key needed |
| `GET /api/v1/license` | cis-config | License state, mode, days left, workspace ID and install ID |
| `POST /api/v1/license/validate` | cis-config | Check a key without storing it |
| `POST /api/v1/license/refresh` | cis-config | Fetch the key from its source now (online and license server) |
| `POST /v1/internal/sso/setup` | cis-provider, port 8080 | Create the SSO tenant of a workspace |
| `POST /v1/internal/sso/verify-tenant` | cis-provider | Check the SSO tenant |

cis-config takes the Bito API key in `Authorization`; cis-provider takes it in `X-Internal-API-Key`.

</details>

## Connect MCP clients

Coding agents such as Claude Code, Cursor and Windsurf use AI Architect through its MCP endpoint. Reach the endpoint from your developers' machines, choose how clients sign in, and install the connection in their tools.

### Reach the endpoint from outside the cluster

MCP clients connect to cis-provider through the Ingress `ai-architect-mcp-ingress` ([Configure ingress](#configure-ingress)). The MCP URL is:

```
https://<YOUR_HOST>/mcp
```

A client reaches it from any network where `<YOUR_HOST>` resolves to your ingress controller's load balancer and the load balancer accepts the connection. With the internal `byo-ingress-alb` setup, the default, clients need a path into the VPC, such as a VPN or a peered network. The certificate must be valid for `<YOUR_HOST>`.

Check from a developer's machine:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<YOUR_HOST>/mcp
```

It prints `401`, because the call has no token: the route, the certificate and the provider work.

<details>

<summary>Without the ingress</summary>

To try MCP from one machine before the ingress is ready, forward a local port to the provider and use `http://127.0.0.1:18081/mcp` as the MCP URL, with the access token:

```bash
kubectl -n ai-architect port-forward --address 127.0.0.1 service/ai-architect-provider 18081:8080
```

</details>

### Choose how clients sign in

#### Access token

Every client sends the shared token, `mcp-access-token` of `bitoarch-secrets`, as `Authorization: Bearer <token>`. The token works with SSO on or off.

Print it, to paste into the installer or a client's settings:

```bash
kubectl -n ai-architect get secret bitoarch-secrets -o jsonpath='{.data.mcp-access-token}' | base64 -d; echo
```

The token opens everything AI Architect has indexed. Give it only to people who may read that code, and keep it out of repositories.

To test it through the ingress, write it into a header file so that no command line holds it:

```bash
(umask 077 && printf 'Authorization: Bearer %s\n' "$(kubectl -n ai-architect get secret bitoarch-secrets -o jsonpath='{.data.mcp-access-token}' | base64 -d)" > mcp-auth-header)
curl -sS -X POST -H @mcp-auth-header -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}},"id":1}' https://<YOUR_HOST>/mcp
rm -f mcp-auth-header
```

An answer with `serverInfo` shows the token works; `401` means the token is wrong.

**OR**

#### SSO

Users sign in through the browser the first time their tool connects, and the tool needs no token.

**You need:** SSO set up in the overlay ([SSO](#sso)) and, with an enterprise identity provider, its tenant ([Configure the platform](#configure-the-platform), **Set up SSO**).

After you deploy, check from a developer's machine; the answer is JSON that names `https://<YOUR_HOST>/authorize`:

```bash
curl -sS https://<YOUR_HOST>/.well-known/oauth-authorization-server
```

A `404` means `MCP_OAUTH_ENABLED` is not `true`.

### Install in your coding tools

Bito's installer configures every supported tool it finds on the machine: Claude Code, Cursor, Windsurf, VS Code (GitHub Copilot), GitHub Copilot CLI, Junie, Google Antigravity, JetBrains AI Assistant and OpenAI Codex CLI. It also installs Bito's agent skills. Each developer runs it on their own machine, which must reach the MCP URL.

#### macOS or Linux

```bash
curl -fsSL https://mcp-setup.bito.ai/install.sh | bash
```

**OR**

#### Windows

Run in PowerShell, not Command Prompt. Once per user, allow signed scripts:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then run the installer:

```
irm https://mcp-setup.bito.ai/install.ps1 | iex
```

The installer asks for:

| It asks for | Give |
|----|----|
| Bito workspace ID or MCP URL | The full MCP URL, `https://<YOUR_HOST>/mcp`. A workspace ID alone points at Bito's hosted service. |
| Bito MCP access token | The token from [Choose how clients sign in](#choose-how-clients-sign-in). With SSO, leave it empty: the tool signs in through the browser on first use. |
| Email | The developer's email, to identify their usage |

Restart each tool completely afterwards. Check that AI Architect is listed, for example with `claude mcp list` in Claude Code, then ask it "What repositories are available in my organization?".

<details>

<summary>Remove the connection</summary>

```bash
curl -fsSL https://mcp-setup.bito.ai/uninstall.sh | bash
```

On Windows, in PowerShell:

```
irm https://mcp-setup.bito.ai/uninstall.ps1 | iex
```

</details>

Claude Desktop, Claude.ai and ChatGPT need manual setup, as do tools you prefer to configure one by one: see [Quick MCP integration with AI coding agents](https://docs.bito.ai/ai-architect/quick-mcp-integration-with-ai-coding-agents) on docs.bito.ai, with your MCP URL in place of Bito's hosted one.

## Install plugins

The Slack AI Assistant and the Task Analyzer are optional. Each one installs on its own, after the platform, so you can install either one, both, or neither.

### What the package carries

| Plugin | What it does | Folder in the package | Steps |
|----|----|----|----|
| Slack AI Assistant (`ai-assistant`) | Answers questions about your code and architecture in Slack channels | `plugins/ai-assistant/` | [Slack AI Assistant](#install-the-slack-ai-assistant) |
| Task Analyzer (`task-analyzer`) | Analyzes new and updated Jira tickets and posts its findings as comments | `plugins/task-analyzer/` | [Task Analyzer](#install-the-task-analyzer) |

Each folder is a Kustomize package of its own, built for the same architecture as the platform package, with a `README.md`, a `base/`, its components, an example overlay and a validator. `plugins/README.md` gives the version of each plugin. Kafka and Redis, which both plugins need, are in `plugin-services/`. Nothing is downloaded when you install a plugin.

> [!NOTE]
> In release 1.10.22 only the amd64 package carries the plugins. The arm64 package carries none until the plugin images are multi-architecture again.

<details>

<summary>A newer plugin release</summary>

`bash plugins/get-plugin.sh <name>` downloads the newest published package of a plugin for your architecture into `plugins/<name>-<version>/`; `bash plugins/get-plugin.sh <name> <version>` downloads that version. It checks the package's SHA-256, refuses a plugin that needs a later platform, and never writes over a folder. Point your plugin overlay at the new folder, validate and apply it. `bash plugins/get-plugin.sh --help` lists its options, among them `--from=<url>` for a mirror.

</details>

### The order

1.  The platform, with all its stages, verified ([Deploy](#deploy), [Verify the deployment](#verify-the-deployment)).
2.  The plugin services (Kafka and Redis), once, before the first plugin: below on this page.
3.  Each plugin, from an overlay of its own: [Slack AI Assistant](#install-the-slack-ai-assistant), [Task Analyzer](#install-the-task-analyzer).

Each of these has its own overlay next to the platform's, in the platform's namespace. `kubectl/apply-stages.sh` applies the platform only.

```
aiarchitect/
├── bito-ai-architect-kustomize-<VERSION>-<ARCH>/   # the package, never edited
└── overlays/
    ├── prod/                                       # the platform
    ├── plugin-services/                            # Kafka and Redis
    ├── ai-assistant/                               # Slack AI Assistant
    └── task-analyzer/                              # Task Analyzer
```

### What the platform overlay needs

| The platform overlay lists | When |
|----|----|
| `shared-settings` | Always. The plugins read the platform's settings from the ConfigMap `bitoarch-env-shared`, which this component writes. |
| `byo-ingress-community-nginx` or `byo-ingress-f5-nginx` | Always. A plugin's ingress component must be the same kind; its routes go on the platform's host. The plugins have no component for `byo-ingress-alb`, so a platform on an Application Load Balancer cannot expose them. |
| `external-secrets` | You fill a plugin's Secret from AWS Secrets Manager. |
| `irsa` or `pod-identity`, or `web-identity` | Bedrock runs on the pods' IAM role ([Grant Bedrock access](#grant-bedrock-access)). The plugin then lists `bedrock-role`, or `bedrock-web-identity` with `web-identity`. |

The plugins also read keys of `bitoarch-secrets` that the platform already has: `bito-api-key`, `git-access-token` and `mcp-access-token`, and for the Task Analyzer `encryption-key`.

### Deploy the plugin services

`plugin-services/` holds Kafka and Redis: a claim, a Deployment and a Service for each, named `ai-architect-kafka` and `ai-architect-redis`. Both pods run under `bitoarch-sa`, so they get the platform's image pull secret.

#### Write its overlay

*File:* `aiarchitect/overlays/plugin-services/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: ai-architect
resources:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugin-services/base

# Both claims take the cluster's default storage class. To name one:
# patches:
#   - target:
#       kind: PersistentVolumeClaim
#     patch: |-
#       - op: add
#         path: /spec/storageClassName
#         value: gp3
```

#### Apply it

```bash
kubectl kustomize aiarchitect/overlays/plugin-services | grep -c '^kind:'
kubectl apply -k aiarchitect/overlays/plugin-services
kubectl -n ai-architect wait --for=condition=Available deployment/ai-architect-kafka deployment/ai-architect-redis --timeout=5m
```

The first command prints `6`.

<details>

<summary>Storage and access</summary>

- Two `ReadWriteOnce` claims: 5Gi for Kafka and 1Gi for Redis.
- No pod runs as root: Kafka runs as uid 1000 and Redis as 999. The storage class's volumes must take the pod's group, as EBS `gp3` does; otherwise Kafka or Redis cannot write its data and does not start.
- Kafka accepts plaintext connections without a login, and Redis has no password. The package ships no NetworkPolicy ([Known limitations](#known-limitations)).
- One replica each.

</details>

<details>

<summary>Images from your own registry</summary>

The two images of this unit are listed in the package's `images.yaml`, after the platform's images. Give them `images:` entries in this overlay: entries in the platform's overlay do not reach it ([Container images](#container-images)).

</details>

> [!WARNING]
> Do not run the platform's `validate/validate.sh` on this overlay. It is made for the platform's overlay and reports a missing `bitoarch-env-all` and `bitoarch-env-shared`, which do not apply here.

### With Argo CD or Flux

<details>

<summary>Example files</summary>

- Plugin services: `plugin-services/argocd-application.yaml` and `plugin-services/flux-kustomization.yaml`. The Flux example depends on `ai-architect-post`, the platform's last stage.
- Each plugin: `plugins/<name>/examples/argocd-application.yaml` and `plugins/<name>/examples/flux-kustomization.yaml`. The Flux example depends on `ai-architect-post` and `ai-architect-plugin-services`.

Set `repoURL`, `path` and the namespaces as for the platform ([Deploy](#deploy)). With Argo CD, also list the package's `components/ordering-argocd` in the plugin services overlay, so Argo CD neither prunes nor deletes the two claims.

</details>

## Install the Slack AI Assistant

The Slack AI Assistant answers questions about your code in Slack. It runs two Deployments, `ai-architect-slack-bot` and `ai-architect-ai-assistant`, and is reached at `https://<YOUR_HOST>/slack/`.

> [!NOTE]
> Before you start: the platform runs, its overlay meets [What the platform overlay needs](#install-plugins), and the plugin services are ready. You need a Slack workspace where you can create apps, and `https://<YOUR_HOST>` reachable from Slack.

### 1. Create the Slack app

The bot does not start without the app's client id, so the app comes first.

1.  Copy `plugins/ai-assistant/docs/slack-app-manifest.default.yaml` out of the package and replace each `YOUR_PUBLIC_URL` in the copy with `https://<YOUR_HOST>`, without a slash at the end.
2.  Open [api.slack.com/apps](https://api.slack.com/apps), choose **Create New App**, then **From an app manifest**, pick the workspace, paste the edited file and create the app.
3.  In the app, open **Basic Information**, then **App Credentials**. Keep the **Client ID**, **Client Secret** and **Signing Secret** for step 3.

> [!NOTE]
> The comment at the head of the manifest was written for the `setup.sh` installer: where it names `install.yaml` or the install prompt, read the plugin's Secret of step 3.

### 2. Create the database

The plugin needs the database `ai_assistant` and an account `ai_assistant`. Make its password now and keep it for step 3:

```bash
openssl rand -hex 24
```

Copy `plugins/ai-assistant/docs/database-grants.sql` out of the package to `~/ai-assistant-grants.sql`, outside Git, and in the copy replace `<mysql-password>` with the password in single quotes:

```bash
(umask 077 && cp aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/docs/database-grants.sql ~/ai-assistant-grants.sql)
```

Then:

#### Existing MySQL

Replace `<app-host>` with the host the pods connect from, in single quotes, for example `'10.0.%'`. Your DBA runs the copy once, as an administrator. Delete the copy afterwards.

**OR**

#### Bundled MySQL

Replace `<app-host>` with `'%'`. Run the copy inside the MySQL pod, which takes the root password from its own environment, then delete it:

```bash
kubectl -n ai-architect exec -i deployment/ai-architect-mysql -c mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysql -u root' < ~/ai-assistant-grants.sql
```

### 3. Provide the plugin's Secret

The plugin reads the Secret `bitoarch-plugin-ai-assistant-secrets`:

| Key | Value |
|----|----|
| `slack-client-id`, `slack-client-secret`, `slack-signing-secret` | From the Slack app (step 1) |
| `state-secret`, `bot-token-encryption-key` | Each `openssl rand -hex 32` |
| `mysql-host`, `mysql-port` | Your server and port; with `bundled-mysql`, `ai-architect-mysql` and `3306` |
| `mysql-database`, `mysql-user` | `ai_assistant` |
| `mysql-password` | The password of step 2 |

#### AWS Secrets Manager

Component `external-secrets` of the plugin. It reads the secret `ai-architect/plugin-ai-assistant` through the platform's SecretStore. The platform overlay must list `external-secrets`.

*File:* `plugin-ai-assistant-secret.json`

```json
{
  "slack-client-id": "<from the Slack app>",
  "slack-client-secret": "<from the Slack app>",
  "slack-signing-secret": "<from the Slack app>",
  "state-secret": "<openssl rand -hex 32>",
  "bot-token-encryption-key": "<openssl rand -hex 32>",
  "mysql-host": "<your server>",
  "mysql-port": "3306",
  "mysql-database": "ai_assistant",
  "mysql-user": "ai_assistant",
  "mysql-password": "<the password of step 2>"
}
```

```bash
aws secretsmanager create-secret --region <REGION> --name ai-architect/plugin-ai-assistant --secret-string file://plugin-ai-assistant-secret.json
rm plugin-ai-assistant-secret.json
```

Allow the platform's secrets reader role, `<SECRETS_READER_ROLE>`, to read it too: add this resource to its permission policy ([Provide secrets](#provide-secrets)), and `kms:Decrypt` when the secret uses a customer-managed key.

```
arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:ai-architect/plugin-*
```

**OR**

#### Secret you create

Leave `external-secrets` out of the plugin overlay. Write the keys as `<key>=<value>` lines into a file kept out of Git, then create the Secret before the apply:

```bash
kubectl -n ai-architect create secret generic bitoarch-plugin-ai-assistant-secrets --from-env-file=ai-assistant.env
rm ai-assistant.env
```

### 4. Write the plugin overlay

```bash
mkdir -p aiarchitect/overlays/ai-assistant
```

*File:* `aiarchitect/overlays/ai-assistant/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: ai-architect
resources:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/base
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/components/external-secrets             # AWS Secrets Manager only
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/components/reloader
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/components/byo-ingress-community-nginx  # or byo-ingress-f5-nginx, as the platform
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant/components/bedrock-role                 # or bedrock-web-identity; see below
configMapGenerator:
  - name: bitoarch-plugin-ai-assistant-env
    behavior: merge
    literals:
      - PUBLIC_URL=https://<YOUR_HOST>
patches:
  # The platform's host on the plugin's Ingress
  - target:
      kind: Ingress
      name: ai-architect-plugin-ai-assistant-ingress
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
      - op: replace
        path: /spec/tls/0/hosts/0
        value: <YOUR_HOST>
```

The Ingress takes the paths `/slack/` and `/setup` to `ai-architect-slack-bot`. With `byo-ingress-f5-nginx`, drop the second operation of the patch: that Ingress has no TLS entry of its own.

<details>

<summary>The Bedrock component</summary>

| The platform uses | The plugin lists |
|----|----|
| `irsa` or `pod-identity` | `bedrock-role`: `ai-architect-ai-assistant` runs under `bitoarch-bedrock-sa` |
| `web-identity` | `bedrock-web-identity`, plus the patch below with the platform's role and Region |
| Access keys, no identity component | Neither |

*File:* `aiarchitect/overlays/ai-assistant/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Deployment
      name: ai-architect-ai-assistant
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: ai-architect-ai-assistant
      spec:
        template:
          spec:
            containers:
              - name: consumer
                env:
                  - name: AWS_ROLE_ARN
                    value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
                  - name: AWS_REGION
                    value: <REGION>
```

</details>

<details>

<summary>Images from your own registry</summary>

The plugin's images are in `plugins/ai-assistant/images.yaml`. Mirror them and give them `images:` entries in this overlay ([Container images](#container-images)). `ai-architect-ai-assistant` runs only on `<ARCH>` nodes, like cis-manager and cis-worker.

</details>

### 5. Validate and apply

```bash
kubectl kustomize aiarchitect/overlays/ai-assistant | grep -nE 'example\.com|CHANGE-ME|111122223333'
```

No output means every placeholder is replaced. Then run the plugin's validator from its folder, and apply:

```bash
(cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/ai-assistant && bash validate/validate.sh --contract contract.yaml --overlay ../../../overlays/ai-assistant)
kubectl apply -k aiarchitect/overlays/ai-assistant
kubectl -n ai-architect wait --for=condition=Available deployment/ai-architect-slack-bot deployment/ai-architect-ai-assistant --timeout=10m
```

The validator's last line must show `0 errors`. Read its warnings too.

### 6. Finish in Slack

When both Deployments are ready:

1.  Open `https://<YOUR_HOST>/slack/install` and click **Allow**.
2.  In the Slack app's settings, confirm the Events address `https://<YOUR_HOST>/slack/events` and the Interactivity address `https://<YOUR_HOST>/slack/interactivity`.
3.  In each channel where you want Bito, type `/invite @Bito`. If Slack asks, choose **Add apps to this channel**, then **Bito**, then **Add**.

<details>

<summary>Change a setting or remove the plugin</summary>

- A plugin setting: change `literals` of `bitoarch-plugin-ai-assistant-env` in the overlay and apply. The Deployments restart.
- A key of the plugin's Secret, or a platform setting: with `reloader` the Deployments restart on the change; without it, run `kubectl -n ai-architect rollout restart deployment ai-architect-ai-assistant ai-architect-slack-bot`.
- To remove the plugin: `kubectl delete -k aiarchitect/overlays/ai-assistant`. The database, its account, the Secret you created yourself, and the plugin's Kafka topics and Redis keys stay; `plugins/ai-assistant/README.md` lists each with the command that clears it.

</details>

## Install the Task Analyzer

The Task Analyzer analyzes Jira tickets and posts its findings as comments. By default (on-demand) it analyzes a ticket when a comment mentions `@bito` or `/bito`; in auto mode it analyzes every new and updated ticket. It runs two Deployments, `ai-architect-assistant-handler` and `ai-architect-task-analyzer`, and receives Jira's events at `https://<YOUR_HOST>/api/v1/ai/webhook/`.

> [!NOTE]
> Before you start: the platform runs, its overlay meets [What the platform overlay needs](#install-plugins), and the plugin services are ready. You need your Jira site's address, and for Jira Cloud a Jira administrator to create the webhook in step 6.

### 1. Connect Jira to the platform

Set up Jira in the AI Architect Console, on the **Insights** page, card **Jira** ([Configure the platform](#configure-the-platform)). The webhook of step 6 needs it.

### 2. Create the database

The plugin needs the database `task_analyzer_service` and an account `task_analyzer_service`. Make its password now and keep it for step 3:

```bash
openssl rand -hex 24
```

Copy `plugins/task-analyzer/docs/database-grants.sql` out of the package to `~/task-analyzer-grants.sql`, outside Git, and in the copy replace `<mysql-password>` with the password in single quotes:

```bash
(umask 077 && cp aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/docs/database-grants.sql ~/task-analyzer-grants.sql)
```

Then:

#### Existing MySQL

Replace `<app-host>` with the host the pods connect from, in single quotes, for example `'10.0.%'`. Your DBA runs the copy once, as an administrator. Delete the copy afterwards.

**OR**

#### Bundled MySQL

Replace `<app-host>` with `'%'`. Run the copy inside the MySQL pod, which takes the root password from its own environment, then delete it:

```bash
kubectl -n ai-architect exec -i deployment/ai-architect-mysql -c mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysql -u root' < ~/task-analyzer-grants.sql
```

### 3. Provide the plugin's Secret

The plugin reads the Secret `bitoarch-plugin-task-analyzer-secrets`:

| Key | Value |
|----|----|
| `webhook-encryption-key` | `openssl rand -base64 32` |
| `mysql-host`, `mysql-port` | Your server and port; with `bundled-mysql`, `ai-architect-mysql` and `3306` |
| `mysql-database`, `mysql-user` | `task_analyzer_service` |
| `mysql-password` | The password of step 2 |

#### AWS Secrets Manager

Component `external-secrets` of the plugin. It reads the secret `ai-architect/plugin-task-analyzer` through the platform's SecretStore. The platform overlay must list `external-secrets`.

*File:* `plugin-task-analyzer-secret.json`

```json
{
  "webhook-encryption-key": "<openssl rand -base64 32>",
  "mysql-host": "<your server>",
  "mysql-port": "3306",
  "mysql-database": "task_analyzer_service",
  "mysql-user": "task_analyzer_service",
  "mysql-password": "<the password of step 2>"
}
```

```bash
aws secretsmanager create-secret --region <REGION> --name ai-architect/plugin-task-analyzer --secret-string file://plugin-task-analyzer-secret.json
rm plugin-task-analyzer-secret.json
```

Allow the platform's secrets reader role, `<SECRETS_READER_ROLE>`, to read it too: add this resource to its permission policy ([Provide secrets](#provide-secrets)), and `kms:Decrypt` when the secret uses a customer-managed key.

```
arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:ai-architect/plugin-*
```

**OR**

#### Secret you create

Leave `external-secrets` out of the plugin overlay. Write the keys as `<key>=<value>` lines into a file kept out of Git, then create the Secret before the apply:

```bash
kubectl -n ai-architect create secret generic bitoarch-plugin-task-analyzer-secrets --from-env-file=task-analyzer.env
rm task-analyzer.env
```

### 4. Write the plugin overlay

```bash
mkdir -p aiarchitect/overlays/task-analyzer
```

*File:* `aiarchitect/overlays/task-analyzer/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: ai-architect
resources:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/base
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/components/external-secrets             # AWS Secrets Manager only
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/components/reloader
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/components/byo-ingress-community-nginx  # or byo-ingress-f5-nginx, as the platform
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer/components/bedrock-role                 # or bedrock-web-identity; see below
configMapGenerator:
  - name: bitoarch-plugin-task-analyzer-env
    behavior: merge
    literals:
      - PUBLIC_URL=https://<YOUR_HOST>
      - JIRA_DOMAIN=https://<your Jira site>
      - JIRA_IS_SELF_HOSTED=false
      - JIRA_CLOUD_ID=
patches:
  # The platform's host on the plugin's Ingress
  - target:
      kind: Ingress
      name: ai-architect-plugin-task-analyzer-ingress
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
      - op: replace
        path: /spec/tls/0/hosts/0
        value: <YOUR_HOST>
```

| Setting | Value |
|----|----|
| `JIRA_DOMAIN` | The address of the Jira site, without a slash at the end |
| `JIRA_IS_SELF_HOSTED` | `true` for Jira Server or Data Center, `false` for Jira Cloud |
| `JIRA_CLOUD_ID` | With Jira Cloud signed in through OAuth: the `cloudId` that `https://<your Jira site>/_edge/tenant_info` shows. Otherwise leave it empty, as above. |

The Ingress takes the path `/api/v1/ai/webhook/` to `ai-architect-assistant-handler`. With `byo-ingress-f5-nginx`, drop the second operation of the patch: that Ingress has no TLS entry of its own.

<details>

<summary>The Bedrock component</summary>

| The platform uses | The plugin lists |
|----|----|
| `irsa` or `pod-identity` | `bedrock-role`: `ai-architect-task-analyzer` runs under `bitoarch-bedrock-sa` |
| `web-identity` | `bedrock-web-identity`, plus the patch below with the platform's role and Region |
| Access keys, no identity component | Neither |

*File:* `aiarchitect/overlays/task-analyzer/kustomization.yaml`

```yaml
patches:
  - target:
      kind: Deployment
      name: ai-architect-task-analyzer
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: ai-architect-task-analyzer
      spec:
        template:
          spec:
            containers:
              - name: consumer
                env:
                  - name: AWS_ROLE_ARN
                    value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
                  - name: AWS_REGION
                    value: <REGION>
```

</details>

<details>

<summary>Images from your own registry</summary>

The plugin's images are in `plugins/task-analyzer/images.yaml`. Mirror them and give them `images:` entries in this overlay ([Container images](#container-images)). `ai-architect-task-analyzer` runs only on `<ARCH>` nodes, like cis-manager and cis-worker.

</details>

### 5. Validate and apply

```bash
kubectl kustomize aiarchitect/overlays/task-analyzer | grep -nE 'example\.com|CHANGE-ME|111122223333'
```

No output means every placeholder is replaced. Then run the plugin's validator from its folder, and apply:

```bash
(cd aiarchitect/bito-ai-architect-kustomize-<VERSION>-<ARCH>/plugins/task-analyzer && bash validate/validate.sh --contract contract.yaml --overlay ../../../overlays/task-analyzer)
kubectl apply -k aiarchitect/overlays/task-analyzer
kubectl -n ai-architect wait --for=condition=Available deployment/ai-architect-assistant-handler deployment/ai-architect-task-analyzer --timeout=10m
```

The validator's last line must show `0 errors`. Read its warnings too.

### 6. Register the Jira webhook

You register the webhook through the handler's API, with the Bito API key (`bito-api-key` of `bitoarch-secrets`). With Jira Server or Data Center the handler registers the webhook in Jira itself; with Jira Cloud a Jira administrator creates it from an address the handler gives.

In one terminal, forward a free local port to the handler and leave it running:

```bash
kubectl -n ai-architect port-forward --address 127.0.0.1 service/ai-architect-assistant-handler 18080:8080
```

If kubectl stops with `address already in use`, forward another free port and use it in the calls below.

In a second terminal, write the key into a header file that only you can read, so that no command line holds it:

```bash
(umask 077 && printf 'Authorization: %s\n' "$(kubectl -n ai-architect get secret bitoarch-secrets -o jsonpath='{.data.bito-api-key}' | base64 -d)" > auth-header)
```

See what is registered already (read-only):

```bash
curl -H @auth-header http://127.0.0.1:18080/api/v1/webhooks
```

#### Jira Server or Data Center

When the handler starts with Jira set up, it registers the webhook in Jira, and the list shows it with `"is_self_hosted": true`. You are done.

If the list is empty, for example because Jira was set up after the handler started, register it now:

```bash
curl -X POST -H @auth-header http://127.0.0.1:18080/api/v1/webhooks/create
```

The answer's `status` is `created` or `exists`.

**OR**

#### Jira Cloud

The handler cannot create a webhook in Jira Cloud.

1.  Get the webhook's address from the handler:

```bash
curl -X POST -H @auth-header http://127.0.0.1:18080/api/v1/webhooks/create
```

The answer's `status` is `pending`, with a `callback_url` and an `integration_id`. Keep the `callback_url` private: it holds a secret token. Make this call once: each call makes a new token, and an address given to Jira earlier stops working within ten minutes.

2.  A Jira administrator creates the webhook in Jira: **Settings**, **System**, **WebHooks**, **Create a WebHook**. Name it `Bito AI Architect`, paste the `callback_url` as its URL, and under **Events** tick **Issue** and **Comment**: created, updated, deleted. Save.

3.  Record the id Jira shows with the integration:

```bash
curl -X POST -H @auth-header -H 'Content-Type: application/json' -d '{"integration_id": <INTEGRATION_ID>, "webhook_id": "<the id Jira shows>"}' http://127.0.0.1:18080/api/v1/webhooks/add
```

The answer's `status` is `linked`, and the list shows the webhook with that id.

If the list already shows a webhook whose `webhook_id` is `pending`, step 1 was done before. The list does not show the address: use the `callback_url` you kept, or repeat step 1 and give Jira the new address.

When you are done, delete the header file:

```bash
rm -f auth-header
```

### Change the Jira integration

The handler and the Task Analyzer read the Jira integration when they start. After you change it in the AI Architect Console (**Insights** page, card **Jira**), restart both:

```bash
kubectl -n ai-architect rollout restart deployment ai-architect-assistant-handler ai-architect-task-analyzer
```

<details>

<summary>Change a setting or remove the plugin</summary>

- A plugin setting: change `literals` of `bitoarch-plugin-task-analyzer-env` in the overlay and apply. The Deployments restart.
- A key of the plugin's Secret, or a platform setting: with `reloader` the Deployments restart on the change; without it, run `kubectl -n ai-architect rollout restart deployment ai-architect-assistant-handler ai-architect-task-analyzer`.
- To remove the plugin, first delete its webhook through the port-forward and header file of step 6: `curl -X DELETE -H @auth-header http://127.0.0.1:18080/api/v1/webhooks/<INTEGRATION_ID>`, with the `integration_id` the list shows. With Jira Cloud, a Jira administrator also deletes it in Jira. Then `kubectl delete -k aiarchitect/overlays/task-analyzer`. The database, its account, the Secret you created yourself, and the plugin's Kafka topics and Redis keys stay; `plugins/task-analyzer/README.md` lists each with the command that clears it.

</details>

## Container images

Run the package's images from Docker Hub or from your own registry. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`.

### Choose your setup

| Your environment | Setup |
|----|----|
| The nodes pull from Docker Hub. | **Docker Hub** |
| You copy the images to your own registry, such as Amazon ECR, and the nodes can pull from it without credentials. | **Private registry** |
| Your registry needs credentials that the nodes do not have. | **Private registry with a pull secret** |

### Add it to your overlay

#### Docker Hub

The package's images, pinned by digest.

##### Add to your overlay

Nothing.

**OR**

#### Private registry

Every image comes from your registry, `<REGISTRY>`, for example `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com`. With Amazon ECR in the same account, the nodes' IAM role usually pulls without a pull secret.

**You need:** every image copied to `<REGISTRY>` with its digest kept. That includes `docker.io/library/mysql` on every install, an existing database included: the migration Job and the preflight run it. `docker.io/bitoai/ai-architect-wingman-bundle` is needed only with `wingman-image`.

##### Add to your overlay

An entry with `newName` keeps the digest.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
images:
  - name: docker.io/bitoai/cis-config
    newName: <REGISTRY>/bitoai/cis-config
  - name: docker.io/bitoai/cis-manager
    newName: <REGISTRY>/bitoai/cis-manager
  - name: docker.io/bitoai/cis-worker
    newName: <REGISTRY>/bitoai/cis-worker
  - name: docker.io/bitoai/cis-tracking
    newName: <REGISTRY>/bitoai/cis-tracking
  - name: docker.io/bitoai/xmcp
    newName: <REGISTRY>/bitoai/xmcp
  - name: docker.io/bitoai/index-orchestrator
    newName: <REGISTRY>/bitoai/index-orchestrator
  - name: docker.io/library/mysql
    newName: <REGISTRY>/library/mysql
  - name: docker.io/bitoai/ai-architect-wingman-bundle      # with wingman-image only
    newName: <REGISTRY>/bitoai/ai-architect-wingman-bundle
  - name: busybox
    newName: <REGISTRY>/library/busybox
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'image:' | grep -v '<REGISTRY>'
```

Replace `<REGISTRY>` in the command too. No output means every image comes from your registry. The validator still checks each image against this release's digest when the last part of its name stays the same (check V8).

<details>

<summary>Copy the images</summary>

`images.yaml` in the package lists every image with its tag and digest. Copy each one with a tool that keeps the digest, for example `crane copy` or `skopeo copy --all --preserve-digests`, to the same path under `<REGISTRY>`. With Amazon ECR, create each repository first, unless your registry creates them on push, and log in: `aws ecr get-login-password --region <REGION> | crane auth login <REGISTRY> -u AWS --password-stdin`.

</details>

**OR**

#### Private registry with a pull secret

Every image comes from your registry, `<REGISTRY>`, and the pods pull with an image pull secret, `<PULL_SECRET>`.

**You need:** every image copied to `<REGISTRY>` with its digest kept, `docker.io/library/mysql` included on every install (`docker.io/bitoai/ai-architect-wingman-bundle` only with `wingman-image`), and the Secret `<PULL_SECRET>` in the namespace.

##### Add to your overlay

An entry with `newName` keeps the digest. Every pod runs under `bitoarch-sa` or `bitoarch-bedrock-sa`, so the pull secret goes on both.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
images:
  - name: docker.io/bitoai/cis-config
    newName: <REGISTRY>/bitoai/cis-config
  - name: docker.io/bitoai/cis-manager
    newName: <REGISTRY>/bitoai/cis-manager
  - name: docker.io/bitoai/cis-worker
    newName: <REGISTRY>/bitoai/cis-worker
  - name: docker.io/bitoai/cis-tracking
    newName: <REGISTRY>/bitoai/cis-tracking
  - name: docker.io/bitoai/xmcp
    newName: <REGISTRY>/bitoai/xmcp
  - name: docker.io/bitoai/index-orchestrator
    newName: <REGISTRY>/bitoai/index-orchestrator
  - name: docker.io/library/mysql
    newName: <REGISTRY>/library/mysql
  - name: docker.io/bitoai/ai-architect-wingman-bundle      # with wingman-image only
    newName: <REGISTRY>/bitoai/ai-architect-wingman-bundle
  - name: busybox
    newName: <REGISTRY>/library/busybox

patches:
  # The pull secret on both ServiceAccounts
  - target:
      kind: ServiceAccount
      name: bitoarch-(sa|bedrock-sa)
    patch: |-
      - op: add
        path: /imagePullSecrets
        value:
          - name: <PULL_SECRET>
```

##### Check the build

```bash
kubectl kustomize aiarchitect/overlays/prod | grep -n 'image:' | grep -v '<REGISTRY>'
kubectl kustomize aiarchitect/overlays/prod | grep -n -A1 'imagePullSecrets'
```

Replace `<REGISTRY>` in the command too. The first prints nothing; the second shows `<PULL_SECRET>` on each ServiceAccount.

<details>

<summary>Copy the images</summary>

`images.yaml` in the package lists every image with its tag and digest. Copy each one with a tool that keeps the digest, for example `crane copy` or `skopeo copy --all --preserve-digests`, to the same path under `<REGISTRY>`. With Amazon ECR, create each repository first, unless your registry creates them on push, and log in: `aws ecr get-login-password --region <REGION> | crane auth login <REGISTRY> -u AWS --password-stdin`.

</details>

<details>

<summary>Create the pull secret</summary>

The package does not create it, and the validator fails a Secret with data in the overlay (check V6). Create it in the namespace before the first apply:

```bash
read -rs REGISTRY_PASSWORD   # type the password; it is not shown or kept in history
kubectl -n ai-architect create secret docker-registry <PULL_SECRET> --docker-server=<REGISTRY> --docker-username=<USER> --docker-password="$REGISTRY_PASSWORD"
unset REGISTRY_PASSWORD
```

With Amazon ECR, let the nodes pull through their IAM role instead: an ECR token used as a password expires after 12 hours.

</details>

### Reference

<details>

<summary>Images in the package</summary>

`images.yaml` lists every image with its tag and digest:

| Image | Used by |
|----|----|
| `docker.io/bitoai/cis-config` | `ai-architect-config` |
| `docker.io/bitoai/cis-manager` | `ai-architect-manager` |
| `docker.io/bitoai/cis-worker` | `ai-architect-worker` |
| `docker.io/bitoai/cis-tracking` | `ai-architect-tracker` |
| `docker.io/bitoai/xmcp` | `ai-architect-provider` |
| `docker.io/bitoai/index-orchestrator` | `ai-architect-temporal` and its schema and post-deploy Jobs |
| `docker.io/library/mysql` (8.4) | The migration Job and the preflight on every install, an existing database included; the bundled `ai-architect-mysql` |
| `docker.io/bitoai/ai-architect-wingman-bundle` | The Wingman seed Job, with `wingman-image` only |
| `busybox` | Init containers, the post-check Job, and the Wingman seed Job without `wingman-image` |

</details>

### Node architecture

Use the package for the architecture of the nodes that run cis-manager and cis-worker ([Download the package](#download-the-package)). The other pods run on either architecture.

## Validator checks

What each check of `validate/validate.sh` reports, and how to fix it.

| Check | Reports | Fix |
|----|----|----|
| V1 | The overlay does not build. | Run `kubectl kustomize ../overlays/prod` and read the error. |
| V2 | A Job name or a version label does not match this release. | Keep the package's Job names; set `app.kubernetes.io/version` to `<VERSION>` on objects you add. |
| V3 | An object has no namespace. | Set `namespace:` in the overlay. |
| V4 | The env ConfigMap is missing or appears twice. | Keep one `bitoarch-env-all` entry with `behavior: merge`. |
| V5 | A setting key this release does not know (warning), or a renamed key. | Check the key in `contract.yaml` and `UPGRADE-NOTES.md`. |
| V6 | A Secret with data anywhere, or a credential key in a ConfigMap. | Move the value to your secret store. |
| V7 | An ExternalSecret does not map every key its Secret needs. | Add the missing entries, or restore the package's ExternalSecret. |
| V8 | An image is not pinned by this release's digest. | Keep the digest when you copy images. |
| V11 | `bitoarch-env-shared` is missing (warning) or differs from `bitoarch-env-all` (error). | List `shared-settings` after any component of yours that changes `bitoarch-env-all`. |
| V14 | A service has no CPU or memory request, a size is not a Kubernetes quantity, or a request is above its limit (error); the overlay does not list `resources` (warning). | Fix the line in `bitoarch-resources`, or the patch that sets it; list `resources` in the overlay. |

### Options

| Option              | Purpose                        |
|---------------------|--------------------------------|
| `--contract <file>` | The package's `contract.yaml`  |
| `--overlay <dir>`   | Your overlay                   |
| `--format json`     | Machine-readable output for CI |

## Complete overlay example

A full overlay for EKS with IRSA, AWS Secrets Manager, an existing database, EFS and community ingress-nginx, plus two settings. It builds and passes the validator.

*File:* `aiarchitect/overlays/prod/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: ai-architect
resources:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/base
components:
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/external-secrets
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/reloader
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/byo-ingress-community-nginx
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/irsa
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/storage-eks
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/resources
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/preflight
  - ../../bito-ai-architect-kustomize-<VERSION>-<ARCH>/components/shared-settings
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - LOG_LEVEL=debug
  - name: bitoarch-resources
    behavior: merge
    literals: []
patches:
  - target:
      kind: ServiceAccount
      name: bitoarch-external-secrets
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  - target:
      group: external-secrets.io
      kind: SecretStore
      name: bitoarch-secrets-store
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
  - target:
      kind: ServiceAccount
      name: bitoarch-bedrock-sa
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
  - target:
      kind: Ingress
      name: ai-architect-(ingress|mcp-ingress)
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: <YOUR_HOST>
  - target:
      kind: Ingress
      name: ai-architect-mcp-ingress
    patch: |-
      - op: replace
        path: /spec/tls/0/hosts/0
        value: <YOUR_HOST>
```

## Day-2 operations

Change settings, rotate secrets, upgrade and roll back with the same overlay.

### Change a setting

Edit `literals` of `bitoarch-env-all` ([Configuration settings](#configuration-settings)), validate, then apply. The six workloads restart; no Job runs again. With Argo CD or Flux, push the change to the Git repository the tool follows.

A size works the same way, in `literals` of `bitoarch-resources`: only the pods whose size changed restart, and a larger claim grows in place when its storage class allows volume expansion.

```bash
kubectl apply -k aiarchitect/overlays/prod
```

### Rotate a secret

Change the value in AWS Secrets Manager. The ExternalSecret refreshes every hour; to pick up the change at once:

```bash
kubectl -n ai-architect annotate externalsecret bitoarch-secrets force-sync="$(date +%s)" --overwrite
```

With `reloader`, the workloads restart by themselves. Without it:

```bash
kubectl -n ai-architect rollout restart deployment,statefulset -l ai-architect.bito.ai/stage=app
```

The plugins read the same keys. With them installed, restart them too: `kubectl -n ai-architect rollout restart deployment ai-architect-ai-assistant ai-architect-slack-bot` for the Slack AI Assistant, and `kubectl -n ai-architect rollout restart deployment ai-architect-assistant-handler ai-architect-task-analyzer` for the Task Analyzer.

> [!WARNING]
> Never rotate `encryption-key`. With the bundled MySQL, a new database password in the secret does not change the account in MySQL.

### Upgrade

1.  Read every section of the new package's `UPGRADE-NOTES.md` that is newer than your release. From a package without the component `resources`: add it and the entry `bitoarch-resources` to your overlay, and move the sizes of your `resources` patches into the entry. The upgrade gives every service a request and removes the CPU limit of cis-worker and the limits of Temporal and MySQL; a patch of yours that sets them stays in force.
2.  With the bundled MySQL, take a dump and keep it outside the cluster. It is the only way back: the new release changes the schema, and MySQL cannot go back from 8.4 to 8.0 in place. With an existing database, take your usual backup.

```bash
(umask 077 && kubectl -n ai-architect exec deploy/ai-architect-mysql -c mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysqldump -uroot --single-transaction --routines --triggers --events --set-gtid-purged=OFF --databases code_intelligence temporal temporal_visibility' > ai-architect-mysql-before-upgrade.sql)
tail -1 ai-architect-mysql-before-upgrade.sql
```

The last line must read `-- Dump completed`; otherwise the dump is incomplete, so take it again.

With the Slack AI Assistant or the Task Analyzer installed, add `ai_assistant` and `task_analyzer_service` after `temporal_visibility`, so their databases are in the dump too.

3.  Unpack the new package next to the old one and point the overlay's paths at it.
4.  [Validate](#validate-the-overlay), then run the same apply command as for the install.
5.  `kubectl apply` removes nothing. List what the older release left, review it, then delete the old Jobs:

```bash
kubectl -n ai-architect get deployment,statefulset,job,configmap,service,ingress -l 'ai-architect.bito.ai/stage,app.kubernetes.io/version!=<VERSION>'
kubectl -n ai-architect delete job -l 'ai-architect.bito.ai/stage,app.kubernetes.io/version!=<VERSION>'
```

### Roll back

#### Existing database

A rollback does not undo database schema changes. When the older release must not see the newer schema, restore the backup you took before the upgrade, before any pod of the older release starts. `<OLD_VERSION>` is the release you go back to.

1.  If Argo CD or Flux manages the namespace, pause its sync first, or it starts the pods again. Then stop the platform, and the plugins if you installed them, and delete the older release's Jobs if they are still there:

    ```bash
    kubectl -n ai-architect scale deployment,statefulset -l ai-architect.bito.ai/stage=app --replicas=0
    kubectl -n ai-architect scale deployment ai-architect-ai-assistant ai-architect-slack-bot --replicas=0              # Slack AI Assistant, if installed
    kubectl -n ai-architect scale deployment ai-architect-assistant-handler ai-architect-task-analyzer --replicas=0  # Task Analyzer, if installed
    kubectl -n ai-architect delete job -l 'ai-architect.bito.ai/stage,app.kubernetes.io/version=<OLD_VERSION>'
    ```

2.  Restore the backup with your usual tool. Skip this step when the older release can run on the newer schema.
3.  Point the overlay's paths at the older package and apply it the same way as an install. The apply starts the platform only: with the plugins installed, apply each plugin's overlay again ([Install plugins](#install-plugins)), because step 1 stopped them. Then resume the GitOps sync if you paused it.

**OR**

#### Bundled MySQL

Go back from the dump you took before the upgrade. These steps delete MySQL's volume, so the dump is then the only copy of the data. `<OLD_VERSION>` is the release you go back to.

1.  If Argo CD or Flux manages the namespace, pause its sync first, or it starts the pods again. Then stop every pod in the namespace, delete MySQL's claim, and delete the older release's Jobs if they are still there:

```bash
kubectl -n ai-architect scale deployment,statefulset --all --replicas=0
kubectl -n ai-architect delete pvc bitoarch-mysql-data
kubectl -n ai-architect delete job -l 'ai-architect.bito.ai/stage,app.kubernetes.io/version=<OLD_VERSION>'
```

2.  Point the overlay's paths at the older package. From the older package's folder, apply stage `infra` only, which starts MySQL on an empty volume, and wait for it:

```bash
kubectl apply -k ../overlays/prod -l ai-architect.bito.ai/stage=infra
kubectl -n ai-architect rollout status deployment/ai-architect-mysql --timeout=600s
```

3.  Restore the dump:

```bash
kubectl -n ai-architect exec -i deploy/ai-architect-mysql -c mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysql -uroot' < ai-architect-mysql-before-upgrade.sql
```

The dump holds the databases, not the accounts. With the plugins installed, create each plugin's account again, so they can log in: copy the plugin's `docs/database-grants.sql` out of the package again, put in the password from the plugin's Secret, and run it as in step 2 of [Slack AI Assistant](#install-the-slack-ai-assistant) and [Task Analyzer](#install-the-task-analyzer). Delete the copy afterwards.

4.  Run the staged apply of the older package, which starts the other pods again:

```bash
bash kubectl/apply-stages.sh ../overlays/prod ai-architect
```

5.  The staged apply starts the platform only. With the plugins installed, apply each plugin's overlay again ([Install plugins](#install-plugins)): the scale-down in step 1 stopped them, and Kafka and Redis, too. Then resume the GitOps sync if you paused it.

## Troubleshooting

Commands to find out why a deployment or a service fails, then the common symptoms and their causes.

### Debug commands

Pick the situation. `<release>` is the version with dashes, for example `1-10-22`.

#### A pod does not start

```bash
kubectl -n ai-architect get pods -o wide
kubectl -n ai-architect describe pod <POD>                           # Events at the end: scheduling, image pull, volume mount, probes
kubectl -n ai-architect logs <POD> --all-containers --previous       # the crash before the last restart
kubectl -n ai-architect get pod <POD> -o jsonpath='{range .status.containerStatuses[*]}{.name}{" restarts="}{.restartCount}{" last="}{.lastState.terminated.reason}{"\n"}{end}'
```

| Status | Look at |
|----|----|
| `Pending` | `describe pod`: no node with enough CPU or memory, the wrong architecture, or a claim not bound. `kubectl get nodes -L kubernetes.io/arch,topology.kubernetes.io/zone` |
| `Init:…` | The init container's log: `kubectl -n ai-architect logs <POD> -c wait-for-mysql` (also `wait-for-temporal`, `create-directories`) |
| `ImagePullBackOff` | `describe pod`: image name, registry access, pull secret |
| `CrashLoopBackOff` | `logs --previous` |
| `OOMKilled` | The memory limit; for cis-worker, `WORKER_MEMORY_LIMIT` and the indexer heap ([Resources](#resources)) |
| `CreateContainerConfigError` | A Secret or a key in it is missing: `describe pod` names it |

**OR**

#### The deployment stopped

`kubectl/apply-stages.sh` prints `Stopped:` with the failing command. Then:

```bash
kubectl -n ai-architect get events --sort-by=.lastTimestamp | tail -40
kubectl -n ai-architect get deploy,statefulset,job,pvc -l ai-architect.bito.ai/stage=<STAGE>   # infra, pre, db, app or post
kubectl -n ai-architect rollout status deployment/<DEPLOYMENT> --timeout=60s
```

Fix the cause, delete a failed Job of this release if there is one, and run the same command again; stages already applied stay applied.

**OR**

#### A Job failed

```bash
kubectl -n ai-architect get jobs
kubectl -n ai-architect describe job <JOB>
kubectl -n ai-architect logs job/<JOB> --all-containers
kubectl -n ai-architect delete job <JOB>            # after the fix; the next apply runs it again
```

| Job | Stage | Does |
|----|----|----|
| `ai-architect-wingman-seed-<release>` | infra | Copies Wingman to its volume |
| `ai-architect-preflight-<release>` | pre | Checks the Secret, the database and the volumes |
| `ai-architect-db-migrate-<release>` | db | Applies the platform's schema |
| `ai-architect-temporal-schema-<release>` | db | Sets up Temporal's databases |
| `ai-architect-temporal-post-deploy-<release>` | post | Registers Temporal's namespace and worker version |
| `ai-architect-post-check-<release>` | post | Calls every service |

**OR**

#### Secrets

```bash
kubectl -n ai-architect get secretstore,externalsecret
kubectl -n ai-architect describe externalsecret bitoarch-secrets        # the sync error, for example a missing property
kubectl -n ai-architect get secret bitoarch-secrets -o json | jq '.data | keys'   # key names only, never the values
kubectl -n external-secrets logs deploy/external-secrets --tail=100      # the operator, in its default namespace
kubectl -n ai-architect annotate externalsecret bitoarch-secrets force-sync="$(date +%s)" --overwrite
```

**OR**

#### Storage

```bash
kubectl -n ai-architect get pvc
kubectl -n ai-architect describe pvc <CLAIM>         # provisioning errors
kubectl get storageclass
kubectl get csidriver                                # efs.csi.aws.com, ebs.csi.aws.com
kubectl -n kube-system get pods -l app=efs-csi-controller
kubectl -n kube-system get pods -l app=ebs-csi-controller
```

**OR**

#### Ingress and network

```bash
kubectl -n ai-architect get ingress
kubectl -n ai-architect describe ingress ai-architect-ingress           # Events: controller errors
kubectl -n ai-architect get endpoints                                    # every Service has ready pod addresses
kubectl -n kube-system logs deploy/aws-load-balancer-controller --tail=100    # with byo-ingress-alb
kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --tail=100     # with community ingress-nginx
dig +short <YOUR_HOST>
curl -sv -o /dev/null https://<YOUR_HOST>/api/config/health                  # TLS handshake and certificate
```

The controller commands use the controllers' default names and namespaces.

**OR**

#### Database

```bash
kubectl -n ai-architect logs job/ai-architect-preflight-<release>
kubectl -n ai-architect logs job/ai-architect-db-migrate-<release>
kubectl -n ai-architect logs deploy/ai-architect-mysql --tail=100        # bundled MySQL
kubectl -n ai-architect exec deploy/ai-architect-mysql -c mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysqladmin ping -uroot'
```

`mysqladmin ping` answers `mysqld is alive` when the bundled MySQL runs.

**OR**

#### Indexing

```bash
kubectl -n ai-architect logs deploy/ai-architect-worker --tail=300 | grep -i -E 'error|heartbeat|heap|timeout'
kubectl -n ai-architect logs deploy/ai-architect-manager --tail=300 | grep -i error
kubectl -n ai-architect logs statefulset/ai-architect-temporal --tail=100
kubectl -n ai-architect top pod
```

Repositories that end with `activity Heartbeat timeout` usually mean cis-worker ran out of memory and restarted: check its restarts and `OOMKilled`, then raise `WORKER_MEMORY_LIMIT` ([Resources](#resources)).

<details>

<summary>Information for Bito support</summary>

Collect this, and remove anything sensitive before you send it:

```bash
kubectl -n ai-architect get all,pvc,ingress,externalsecret -o wide > status.txt
kubectl -n ai-architect get events --sort-by=.lastTimestamp > events.txt
for p in $(kubectl -n ai-architect get pods -o name); do
  kubectl -n ai-architect logs "$p" --all-containers --tail=500 > "logs-${p#pod/}.txt" 2>&1
done
```

With the `bitoarch` CLI connected, `bitoarch diagnose` collects the deployment's diagnostics in one run.

</details>

### Secrets and start-up

| Symptom | Likely cause | Look at |
|----|----|----|
| The run stops at the ExternalSecret wait | Operator missing or older than 0.16.0; role ARN still a placeholder; wrong trust policy; a property missing; wrong Region; no egress | `kubectl -n ai-architect describe secretstore bitoarch-secrets-store` |
| Pods in `CreateContainerConfigError` | `bitoarch-secrets` or one of its keys is missing | `kubectl -n ai-architect describe pod <POD>` |
| Bundled MySQL in `CreateContainerConfigError` | The `mysql-root-password` patch is missing | [Set up the database](#set-up-the-database) |
| A secret change restarted nothing | Reloader is missing | Restart by hand ([Day-2 operations](#day-2-operations)) |
| A pod is refused by the namespace | A container or patch of yours runs as root, or drops the package's security settings, under the `restricted` level | [Prerequisites](#before-you-begin) |

### Database

| Symptom | Likely cause | Look at |
|----|----|----|
| `wait-for-mysql` loops | Wrong host or port; a security group blocks the pods | `kubectl -n ai-architect logs <POD> -c wait-for-mysql` |
| The preflight Job failed | The log names the check and the fix | The preflight log; delete the Job and run again |
| A schema Job failed | Missing rights for the migration account; `mysql-database` is not `code_intelligence` | `kubectl -n ai-architect logs job/ai-architect-db-migrate-<release>`, or its copy in `/opt/bito/ai-architect/job-logs` ([Deploy](#deploy)) |
| `kubectl logs job/<JOB>` shows nothing | The Job's pod went with its node | The copy in `/opt/bito/ai-architect/job-logs` ([Deploy](#deploy)) |
| The Temporal post-deploy Job fails | The worker does not start | `kubectl -n ai-architect logs deploy/ai-architect-worker` |

### Storage

| Symptom | Likely cause | Look at |
|----|----|----|
| Claims stay `Pending` | Storage class or CSI driver missing | `kubectl -n ai-architect describe pvc <CLAIM>` |
| `ContainerCreating` with a mount error | No EFS mount target in the zone; port 2049 blocked; placeholder ids left | `kubectl -n ai-architect describe pod <POD>` |
| The seed Job or preflight check P8 stops on the files' owner, or indexing fails with `detected dubious ownership` | The EFS access points do not use uid and gid 1000 | The storage class or access points ([Configure storage](#configure-storage)) |
| `kubectl apply` fails on the claims | The storage component changed after the first apply | Keep the first choice |

### Apply, network and images

| Symptom | Likely cause | Look at |
|----|----|----|
| Apply refused on a Job (`field is immutable`) | The Job's pod template changed | Delete the Job of this release and run again |
| The run stops after every stage was applied, naming restarted containers | A pod crashed during the run and came back, for example while the bundled MySQL moved to another node | `kubectl -n ai-architect logs <POD> -c <CONTAINER> --previous` and the namespace's events |
| Nothing answers on the host | No IngressClass `nginx` (`alb` with `byo-ingress-alb`); wrong controller; no DNS record; with ALB, no certificate or no tagged subnets | `kubectl -n ai-architect describe ingress` |
| `/mcp` certificate rejected | `ai-architect-mcp-tls` missing or issued for another name | The Secret |
| Redirect loop or `http` addresses | TLS ends at a load balancer and `use-forwarded-headers` is off | The controller's settings |
| `ImagePullBackOff` | Pull secret not on both ServiceAccounts; digest lost in the copy | [Container images](#container-images) |
| Bedrock calls refused | The key's IAM user may not invoke the model; wrong Region; no egress | Manager and worker logs |

## Known limitations

What this release does not support, and what to do instead.

| Limitation | What to do |
|----|----|
| The `byo-ingress-alb` component is validated over HTTP on port 80; HTTPS with an ACM certificate, its default, is not yet validated | Check HTTPS on a test install before production, or put TLS on an ingress controller instead |
| TLS to an external database is not supported | Use a database that accepts connections without TLS from the pods. |
| The validator does not detect leftover placeholders; an unknown setting is only a warning | Run the placeholder search in [Validate the overlay](#validate-the-overlay) and read the warnings. |
| The `*_CPU_LIMIT` and `*_MEMORY_LIMIT` settings, `MYSQL_DATABASE`, `MYSQL_USER` and the Temporal keys change nothing through `literals` of `bitoarch-env-all` | Set sizes in the entry `bitoarch-resources`, and the others as [Configuration settings](#configuration-settings) says. |
| The entry `bitoarch-resources` sets requests, cis-worker's memory limit and claim sizes only; a claim can only grow | Add a patch for any other limit ([Resources](#resources)). |
| No NetworkPolicy ships with the package; with the plugins, the Kafka and Redis of `plugin-services` accept connections without a login | Write the egress rules yourself ([Prerequisites](#before-you-begin)), and limit who can reach `plugin-services`. |
| A proxy is not supported for `ai-architect-tracker` and `ai-architect-mysql`; the Wingman agent's AWS calls do not use the proxy settings | When you set a proxy, add both names to `NO_PROXY`, and allow Wingman's AWS calls direct egress. |
| The External Secrets Operator documents the token sign-in for EKS | On other clusters, test the SecretStore sign-in first. |
| The plugins have no ALB ingress component | Use an NGINX ingress component if you install the plugins. |
| The bundled MySQL reads passwords only on the first start, and the package has no backup or restore | Do not rotate its passwords in the secret. Take a dump before every upgrade ([Day-2 operations](#day-2-operations)). |
| The commands-only `bitoarch` CLI in `bitoarch-cli/` is a preview: it cannot set up SSO, store Jira or docs connections, run `update-repos`, or change Git credentials or the LLM settings, and `self-update` does not update it | Configure those in the console or through the API ([Configure the platform](#configure-the-platform)). Take a newer CLI from the `bitoarch-cli/` folder of a newer package. |
| Kustomize v5.1.0 or later is needed; an earlier one still builds, but the components do not see your `configMapGenerator` entries, so your sizes and `shared-settings`' copy of your settings would be left out without a warning | Use `kubectl` 1.31 or later, Argo CD 2.8 or later, or Flux v2.2.0 or later. `kubectl` 1.28 to 1.30 report Kustomize v5.0.4 and build the older way. No minimum Kubernetes version is stated. |

© 2026 Bito Inc. All rights reserved. · For help, contact <support@bito.ai>
