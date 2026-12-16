# STO | Tidbits | Complex Orchestration — Multi-Service Security Scanning with Environment-Specific Policies

> **Bite-sized how-to** | ~30 min setup

---

## What is Harness Security Testing Orchestration?

Harness **Security Testing Orchestration (STO)** integrates security scanning directly into your CI/CD pipelines. Instead of running security scans as a separate process after deployment, STO embeds the scan as a pipeline step and uses **OPA governance policies** to gate the pipeline based on the vulnerability findings.

This means security becomes a first-class citizen in your delivery pipeline — not an afterthought.

**How the security gate works:**

1. The pipeline builds the container image.
2. A **Trivy scan step** runs against each service image in parallel.
3. An **OPA policy** evaluates the scan results against the configured severity threshold.
4. The policy action **tightens progressively** across environments — Dev warns (findings visible, pipeline continues), QA blocks Critical and above, Prod blocks High and above.
5. If any scan violates the policy threshold — the stage fails and the deployment is blocked.

---

## What does this Tidbit demonstrate?

A multi-service security scanning pipeline with environment-specific OPA governance policies — shown in two runs.

1. **Set up connectors** — GitHub, Docker Hub, and Kubernetes connectors.
2. **Create environments and infrastructure** — Dev, QA, and Prod environments backed by Kubernetes namespaces.
3. **Import and run the pipeline (first run)** — All seven stages succeed. App deploys to all three environments. But the Security Tests tab shows Critical and High CVEs across all three images — the pipeline is green, but vulnerable images just shipped to Prod.
4. **Create OPA policies and policy sets** — Warn on Critical for Dev, Error and Exit on Critical for QA, Error and Exit on High and Critical for Prod. Attach them to the pipeline.
5. **Run the pipeline again (second run)** — Dev warns, QA blocks. Same images, same CVEs — now the gate stops the deployment at QA before it reaches Prod.
6. **Failure path** — Change the QA policy action to Warn — the pipeline proceeds to Prod where the Prod gate activates on High and Critical CVEs.

---

## How the security gate works technically

Each deployment stage (Dev, QA, Prod) runs three Trivy scan steps in **parallel** before the deploy step:

```
Scan ecommerce-app ─┐
Scan postgres      ─┼─ (parallel) ─→ K8s Deploy
Scan nginx         ─┘
```

Each scan step has `fail_on_severity: none` — the OPA policy set attached to the step governs the gating behavior:

| Environment | Namespace | Policy Action | Behavior |
|---|---|---|---|
| Dev | `dev` | **Warn** on Critical | Findings recorded as warnings, pipeline continues |
| QA | `qa` | **Error and Exit** on Critical | Blocks if any Critical CVE found |
| Prod | `prod` | **Error and Exit** on High + Critical | Blocks if any High or Critical CVE found |

Warnings and policy failures are visible in the **Policy Evaluations** tab of the pipeline execution. If any scan in a stage violates the policy, the stage fails and the subsequent stages are skipped.

---

## Prerequisites

Before you start, make sure you have:

- A Harness account with STO, CD, and CI modules enabled
- A Kubernetes cluster with a Harness Delegate installed
- A Docker Hub account
- A GitHub Personal Access Token with `repo` scope
- A fork of the [sto-tidbits-complex-orchestration](https://github.com/harness-community/sto-tidbits-complex-orchestration) repository — the Harness Community repo is read-only, so fork it to your own GitHub account before you start

---

## About the Application

The pipeline builds and deploys **ecommerce-app** — a Java Spring Boot application with four services: products, cart, orders, and users. The application source, Dockerfile, and pom.xml are available in the repository.

The pipeline scans three container images at each environment stage:

| Image | Role |
|---|---|
| `ecommerce-sto-app` | The application being built and deployed |
| `postgres:16-alpine` | Database dependency |
| `nginx:1.27-alpine` | Web server / reverse proxy |

All three are scanned in parallel before each deployment — the OPA policy gate applies to every image, not just the application image.

---

## Project Structure

```
sto-tidbits-complex-orchestration/
├── .harness/
│   └── pipeline.yaml    — Build + Dev + QA + Prod stages with Trivy scan steps
├── k8s/
│   ├── deployment.yaml  — Kubernetes deployment manifest for ecommerce-app
│   ├── service.yaml     — Kubernetes service manifest
│   └── values.yaml      — Harness artifact image injection
├── src/                 — Java Spring Boot application source (products, cart, orders, users)
├── Dockerfile           — Two-stage Docker build: Maven compile → JRE runtime image
├── pom.xml              — Maven build configuration
└── README.md
```

---

## Step 0 — Connectivity: Harness Platform or Harness Delegate?

When creating connectors in Harness, you'll be asked to select a connectivity mode. There are two options:

- **Connect through Harness Platform** — Harness connects directly to your infrastructure. No agent required. Choose this if your services are publicly reachable.
- **Connect through a Harness Delegate** — Harness connects through a lightweight agent you install in your environment. Choose this if your infrastructure sits behind a corporate firewall or is not publicly accessible.

If you select **Connect through a Harness Delegate**, you'll also be asked to choose:
- **Use any available Delegate** — Harness selects an available Delegate at runtime
- **Only use Delegates with all of the following tags** — Select specific Delegates for Harness to use with this connector

Choose whichever fits your setup. If you select **Connect through a Harness Delegate**, install the Delegate before creating any connectors — follow the steps below. If you select **Connect through Harness Platform**, skip to Step 1.

**Installing the Harness Delegate (if needed)**

1. Go to **Project Settings → Delegates → + New Delegate**
2. Select **Kubernetes** and provide a name (e.g. `sto-delegate`)
3. Select the **Helm Chart** install option
4. The Delegate install page generates all the commands pre-filled with your account-specific values — execute them directly from the page
5. Once all commands have executed successfully, click **Verify** on the install page to complete the installation and confirm the Delegate is connected

---

## Step 1 — Create the Connectors

**GitHub Connector**
1. Go to **Project Settings → Connectors → + New Connector → GitHub**
2. Name: `sto-github-connector`
3. Authentication: **Username and Token** — GitHub username + Personal Access Token with `repo` scope
4. Connectivity Mode: **Connect through Harness Platform** or **Connect through a Harness Delegate** (see Step 0)
5. Test the connection → **Save**

**Docker Hub Connector**
1. Go to **Project Settings → Connectors → + New Connector → Docker Registry**
2. Name: `sto-dockerhub-connector`
3. Provider: **DockerHub**, enter your Docker Hub credentials
4. Connectivity Mode: **Connect through Harness Platform** or **Connect through a Harness Delegate** (see Step 0)
5. Test the connection → **Save**

**Kubernetes Connector**
1. Go to **Project Settings → Connectors → + New Connector → Kubernetes Cluster**
2. Name: `sto-k8s-connector`
3. Connection: **Use the credentials of a specific Harness Delegate** (required for Kubernetes — the Delegate runs inside the cluster)
4. Select your Delegate
5. Test the connection → **Save**

---

## Step 2 — Create Environments and Infrastructure
> **Note:** The infrastructure definition tells Harness which namespace to deploy into, but it does not create that namespace in the cluster. The pipeline handles this — each Deploy stage includes a **Create Namespace** shell step that runs `kubectl create namespace` before the deployment. The namespaces (`dev`, `qa`, `prod`) are created automatically on first run.

**Dev Environment**
1. Go to **Deployments → Environments → + New Environment**
2. Name: `Dev`, Type: **Non-Production**
3. Add Infrastructure → Name: `DevInfra`, Type: **Kubernetes**
4. Select `sto-k8s-connector`, Namespace: `dev`
5. **Save**

**QA Environment**
1. Go to **Deployments → Environments → + New Environment**
2. Name: `QA`, Type: **Non-Production**
3. Add Infrastructure → Name: `QAInfra`, Type: **Kubernetes**
4. Select `sto-k8s-connector`, Namespace: `qa`
5. **Save**

**Prod Environment**
1. Go to **Deployments → Environments → + New Environment**
2. Name: `Prod`, Type: **Production**
3. Add Infrastructure → Name: `ProdInfra`, Type: **Kubernetes**
4. Select `sto-k8s-connector`, Namespace: `prod`
5. **Save**

---

## Step 3 — Create the Harness Service

1. Go to **Deployments → Services → + New Service**
2. Name: `ecommerce-sto-service`
3. Add manifest: GitHub connector → repo `sto-tidbits-complex-orchestration` → paths `k8s/deployment.yaml`, `k8s/service.yaml` → values `k8s/values.yaml`
4. Add artifact: Docker Hub connector → image `YOUR_DOCKER_USERNAME/ecommerce-sto-app` → tag: `<+pipeline.sequenceId>`
5. **Save**

---

## Step 4 — Import the Pipeline

1. Open `.harness/pipeline.yaml` and update the placeholders:
   - `YOUR_PROJECT_ID` → your Harness project identifier
   - `YOUR_ORG_ID` → your Harness org identifier
   - Commit and push to your fork
2. Go to **Deployments → Pipelines → Import from Git**
3. Select `sto-github-connector`, repo: your fork of `sto-tidbits-complex-orchestration`, file: `.harness/pipeline.yaml`
4. Click **Import**
5. Update remaining placeholders in the pipeline:
   - `YOUR_DOCKERHUB_CONNECTOR` → Docker Hub connector identifier
   - `YOUR_DOCKER_USERNAME` → Docker Hub username
   - `YOUR_SERVICE_REF` → `ecommerce-sto-service`
   - `YOUR_DEV_ENV_REF` / `YOUR_QA_ENV_REF` / `YOUR_PROD_ENV_REF` → environment identifiers
   - `YOUR_DEV_INFRA_REF` / `YOUR_QA_INFRA_REF` / `YOUR_PROD_INFRA_REF` → infrastructure identifiers
6. **Save**

---

## Step 5 — First Run: Show the Problem

1. Go to **Deployments → Pipelines → STO Complex Orchestration Pipeline → Run**
2. Watch all seven stages complete — Build, Scan Dev, Deploy Dev, Scan QA, Deploy QA, Scan Prod, Deploy Prod
3. The pipeline succeeds. The app is deployed to all three environments.
4. Once the pipeline completes, go to the **Security Tests** tab on the pipeline execution
5. Look at the findings — Critical and High CVEs across all three images. The pipeline is green, but vulnerable images just shipped to Prod.
6. This is the problem. A passing scan without a policy gate is not a security gate — it's just visibility.

---

## Step 6 — Create OPA Policies and Policy Sets

Now add the gate. You need three policies and three policy sets — one per environment.

**Create the policies**

1. Go to **Security and Governance → Policies → New Policy**
2. Select the **Security Tests - Severity** sample from the Policy Library → click **Use this sample**
3. Create three policies with the following `deny_list` configuration:

**sto-dev-warn** — warn on Critical:
```rego
deny_list := fill_defaults([
  {
    "severity": {"value": "Critical", "operator": "=="}
  }
])
```

**sto-qa-block** — block on Critical:
```rego
deny_list := fill_defaults([
  {
    "severity": {"value": "Critical", "operator": "=="}
  }
])
```

**sto-prod-block** — block on High and Critical:
```rego
deny_list := fill_defaults([
  {
    "severity": {"value": "Critical", "operator": "=="}
  },
  {
    "severity": {"value": "High", "operator": "=="}
  }
])
```

Leave everything below `#### DO NOT CHANGE THE FOLLOWING SCRIPT ####` unchanged. Save each policy.

**Create the policy sets**

Go to **Security and Governance → Policies → Policy Sets → New Policy Set** and create three policy sets:

| Policy Set Name | Entity Type | Event | Policy | Action |
|---|---|---|---|---|
| `sto-dev-policy-set` | Security Tests | On Step | `sto-dev-warn` | **Warn** |
| `sto-qa-policy-set` | Security Tests | On Step | `sto-qa-block` | **Error and Exit** |
| `sto-prod-policy-set` | Security Tests | On Step | `sto-prod-block` | **Error and Exit** |

Enable **Enforced** for each policy set after creating it.

---

## Step 7 — Attach Policy Sets to the Pipeline

1. Open the pipeline → go to the **Scan - Dev** stage
2. Click **Scan ecommerce-app - Dev** → go to **Advanced** → under **Policy Enforcement**, add `sto-dev-policy-set`
3. Repeat for **Scan postgres - Dev** and **Scan nginx - Dev**
4. Go to the **Scan - QA** stage → add `sto-qa-policy-set` to all three scan steps
5. Go to the **Scan - Prod** stage → add `sto-prod-policy-set` to all three scan steps
6. **Save**

---

## Step 8 — Second Run: The Gate Activates

1. Run the pipeline again
2. Watch the execution:
   - **Scan - Dev** — Three Trivy scans run. Critical CVEs found — the `sto-dev-policy-set` records a **warning**, pipeline continues
   - **Deploy to Dev** — App deploys to `dev` namespace
   - **Scan - QA** — Three Trivy scans run. Critical CVEs found — the `sto-qa-policy-set` **blocks** the stage
   - Deploy QA and all Prod stages are skipped
3. Open the **Policy Evaluations** tab — three warnings for Dev, three failures for QA
4. Same images. Same CVEs. First run: everything deployed. Second run: stopped at QA. That's the OPA policy gate working.

---

## Step 9 — Observe the Failure Path (Gate Activates at Prod)

To demonstrate the Prod gate specifically, change the QA policy set action from **Error and Exit** to **Warn** so the pipeline proceeds past QA:

1. Go to **Security and Governance → Policies → Policy Sets → sto-qa-policy-set**
2. Edit the policy set → change the action from **Error and Exit** to **Warn** → **Save**
3. Run the pipeline again
4. Watch the execution:
   - **Scan - Dev** — warnings recorded, pipeline continues
   - **Deploy to Dev** — app deploys to Dev
   - **Scan - QA** — warnings recorded (Critical found), pipeline continues
   - **Deploy to QA** — app deploys to QA
   - **Scan - Prod** — the `sto-prod-policy-set` **blocks** on High and Critical CVEs
   - Deploy to Prod is skipped
5. Open the **Policy Evaluations** tab — warnings for Dev and QA, failures for Prod
6. Reset the QA policy set action back to **Error and Exit** when done

---

## Resources

- [Harness STO Overview](https://developer.harness.io/docs/security-testing-orchestration)
- [Aqua Trivy scanner reference](https://developer.harness.io/docs/security-testing-orchestration/sto-techref-category/trivy/aqua-trivy-scanner-reference)
- [Create OPA policies for STO](https://developer.harness.io/security-testing-orchestration/use-sto/enforce-sto-policies-for-governance/create-opa-policies)
