# Lab: AWX (Ansible Tower) — Enterprise Ansible with RBAC, Credentials, and Job Templates

- **Series:** linux-ops-mastery — RHCE EX294 / Extended Ansible
- **Subjects covered:** Why teams outgrow CLI-only Ansible (audit, RBAC, secret management, scheduling, API), what AWX is (the upstream open-source project of Ansible Automation Platform / Tower), Kubernetes-first deployment, microk8s for single-node labs, the AWX Operator pattern, Projects (link to a git repo), Inventories (static + dynamic + AWX-managed), Credentials (machine, vault, source control), Job Templates (a saved invocation of a playbook + inventory + credentials), launching jobs from the web UI vs. the REST API, surveys, schedules, RBAC roles (admin, executor, auditor), and the audit trail every enterprise demands
- **Career arcs covered:** RHCE+ (Tower is sold as Ansible Automation Platform — knowing AWX is the on-ramp), SRE / Platform (centralized self-service automation for app teams), DevOps (CI/CD pipelines call AWX jobs via REST), Security / Compliance (every playbook execution is logged with who, when, what hosts, what changed), AI/MLOps (data scientists kick off GPU provisioning playbooks through a web UI without touching ansible.cfg)
- **Prerequisite:** Lab 01 (Architecture), Lab 02 (Collections), Lab 03 (Vault) — and a Linux host with Kubernetes (microk8s/minikube/kind) for the install
- **Time Estimate:** 60 to 90 minutes
- **Difficulty arc:** Task 1 install microk8s + AWX Operator · Task 2 deploy AWX and reach the web UI · Task 3 wire a Project + Inventory + Credentials + Job Template · Task 4 capstone — launch from the UI *and* via the REST API, then prove the audit trail captured both runs

---

## Objective

Stop running Ansible from a shared bastion that everyone SSHs into. Stand up AWX — the open-source upstream of Red Hat Ansible Automation Platform / Tower — as the *system of record* for who runs which playbook against which inventory with which credentials. By the end of this lab you can deploy AWX on Kubernetes, register a git-hosted playbook as an AWX Project, create an Inventory and a Credential, save the combination as a Job Template, launch it from the web UI, launch the *same* template via the REST API, and inspect the resulting audit log.

The capstone is the realistic prompt: *"Deploy AWX on a single-node Kubernetes cluster, import a git repo containing a `site.yml`, set up Inventory + Credentials + Job Template, launch it from the UI, then trigger an identical run via `curl` against the API. Both runs must appear in the Jobs list with timestamps, operator, and host fact diff."*

> **Lab safety note:** This lab requires significant resources — at least 4 CPU cores and 8 GB RAM on the host. The microk8s install is fast but the AWX deployment can take 10–15 minutes the first time. Use a fresh VM or cloud instance.

---

## Concept: AWX Is the Web UI / API / Database Layer Over `ansible-playbook`

AWX does **not** replace Ansible. Behind the scenes, AWX still runs `ansible-playbook` — it just adds a web UI, a REST API, a PostgreSQL database for state, RBAC for permissions, a Vault-equivalent for secret storage, scheduling, and a complete audit log.

```
   ┌─────────────────────────────────────────────────────────────────────┐
   │                        AWX (on Kubernetes)                          │
   │                                                                     │
   │   ┌──────────┐    ┌─────────────┐    ┌──────────────┐              │
   │   │   Web    │◄──►│   API       │◄──►│  PostgreSQL  │              │
   │   │ (React)  │    │  (Django)   │    │  (state DB)  │              │
   │   └──────────┘    └─────────────┘    └──────────────┘              │
   │                            │                                        │
   │                            ▼                                        │
   │                   ┌────────────────────┐                            │
   │                   │   Execution Pods   │                            │
   │                   │  (run ansible-     │                            │
   │                   │   playbook in      │                            │
   │                   │   containers)      │                            │
   │                   └────────────────────┘                            │
   └────────────────────────────┬────────────────────────────────────────┘
                                │  SSH / WinRM
                                ▼
                    ┌──────────────────────┐
                    │   MANAGED NODES      │  (your infrastructure)
                    │   (Linux, Windows,   │
                    │    network gear,     │
                    │    cloud APIs)       │
                    └──────────────────────┘
```

Every job spins up a short-lived execution pod that runs the playbook, streams stdout back to the AWX database, then exits. The result is a record in the Jobs table — searchable, replayable, exportable.

> **Why this matters:** A team of 20 engineers running Ansible from their laptops has no shared audit trail, leaks credentials onto every machine, and bypasses any RBAC. AWX gives you *one* place credentials live, *one* audit log, *one* place to schedule recurring jobs.

---

## 📜 Why AWX Exists — The Story

Red Hat acquired Ansible in 2015 and immediately faced a customer question: *"This is great for individuals, but how do we run it across a 5,000-engineer enterprise with SOC 2 compliance?"* The answer was **Ansible Tower** — a commercial web UI + API + database wrapper that solved the team-scale problems Ansible CLI alone could not.

In 2017, Red Hat open-sourced the Tower codebase as **AWX**. The deal: AWX is the upstream, gets new features first, but has no SLA. Tower (now rebranded as **Ansible Automation Platform**) is the downstream, slower-moving, supported product. They are the same code with different release cadences and support models — exactly analogous to Fedora ↔ RHEL, or upstream Linux ↔ RHEL kernels.

In 2021, the AWX project moved away from Docker Compose toward a **Kubernetes-only** deployment model via the AWX Operator. This was controversial — many existing users had AWX on Docker — but it aligned AWX with how Tower is sold (deploy AAP into OpenShift / EKS / AKS / GKE).

> **The point of the story:** AWX is the *enterprise wrapper* around Ansible. The Ansible engine is unchanged; AWX adds the team-and-audit layer on top.

---

## 👪 The AWX Object Family — Who Lives Where

### Core AWX entities

| Object | What it is | Real-world analog |
|---|---|---|
| **Organization** | The top-level tenant — separates business units | A GitHub Org |
| **User** | A login (local, LDAP, SAML, OIDC) | Self-explanatory |
| **Team** | A group of users with shared roles | A GitHub Team |
| **Project** | A reference to a source code repo containing playbooks | A git clone target |
| **Inventory** | A list of hosts + groups + variables | Your `inventory` file but managed in the DB |
| **Credential** | A named, encrypted secret (SSH key, vault password, AWS creds) | A password manager entry |
| **Job Template** | A saved (Project + Playbook + Inventory + Credentials) recipe | A "run button" for a playbook |
| **Workflow Template** | A graph of Job Templates with success/failure branches | A pipeline |
| **Job** | An execution of a Job Template — has stdout, status, who launched, when | One CI build |
| **Schedule** | A cron-like trigger on a Job Template | systemd timer |
| **Survey** | A form that prompts the user for variables at launch time | A web form |
| **Notification Template** | A hook for Slack / email / webhook on success or failure | Slack incoming webhook |

### Credential types

| Type | What it stores | Used for |
|---|---|---|
| Machine | SSH key + passphrase or password | Connect to managed nodes |
| Vault | Ansible Vault password | Decrypt vault-encrypted vars |
| Source Control | Git SSH key or HTTPS token | Clone the Project repo |
| Network | Network device login + enable password | Lab 13 — Network Automation |
| AWS | Access key + secret key | Lab 12 — Infrastructure Provisioning |
| Azure / GCP / OpenStack | Cloud creds | Same |
| Container Registry | Registry password | Pull custom execution environment images |
| Insights | Red Hat Insights API token | Reporting back to Red Hat |

### RBAC roles (per Inventory, per Project, per Job Template)

| Role | Capabilities |
|---|---|
| Admin | Full control of the object |
| Use | Launch jobs that reference this object |
| Read | View configuration |
| Auditor | Read everything, modify nothing |
| Execute | Launch a Job Template (but not edit it) |

> **The point of the family tree:** AWX *separates concerns*. Devs maintain the Project (a git repo). Operators maintain the Inventory. Security maintains the Credentials. The Job Template glues them together at launch time. No single person needs all four to launch a job.

---

## 🔬 The Anatomy of an AWX Job Run — In One Diagram

```
User → Web UI → "Launch Job Template"
                    │
                    ▼
         AWX API: POST /api/v2/job_templates/<id>/launch/
                    │
                    ▼
         Database row inserted: Job (status=pending)
                    │
                    ▼
         Execution pod scheduled in Kubernetes
                    │
                    ▼
         Pod clones Project from git
         Pod loads Inventory + Credentials from API
         Pod runs `ansible-playbook -i inventory site.yml`
                    │
                    ▼
         stdout streamed back to AWX → DB → Web UI live
                    │
                    ▼
         Job row updated: status=successful (or failed), end_time set
                    │
                    ▼
         Notification fired (Slack, email, webhook)
         Audit log entry written (who, when, what, host changes)
```

> **Reading rule:** Every AWX action ultimately becomes a row in the database and a stdout stream from an `ansible-playbook` run. The UI and API are just facades — `journalctl -u awx` and the Jobs page show you the same thing in different views.

---

## 📚 AWX Reference Table

| Task | Command / URL | Notes |
|---|---|---|
| Install microk8s on Ubuntu | `sudo snap install microk8s --classic` | Smallest viable Kubernetes for an AWX lab |
| Enable required addons | `microk8s enable dns ingress storage` | DNS for in-cluster, ingress for the web UI, storage for PVCs |
| Install AWX Operator | `kubectl apply -f https://github.com/.../awx-operator/releases/download/<ver>/awx-operator.yaml` | Cluster-scoped operator |
| Deploy AWX instance | Create an `AWX` CR (custom resource) and `kubectl apply -f awx.yaml` | Operator reconciles it into Deployments/Services/Pods |
| Get the admin password | `kubectl get secret awx-admin-password -o jsonpath="{.data.password}" \| base64 -d` | Auto-generated at first deploy |
| Reach the UI | `https://<node-ip>` (NodePort or Ingress) | First login: `admin` + the password above |
| AWX REST API base | `https://<awx-host>/api/v2/` | Browsable via Django REST framework |
| Launch a job template via API | `POST /api/v2/job_templates/<id>/launch/` | Token-authenticated |
| Get job status | `GET /api/v2/jobs/<id>/` | Polls until `status=successful` |
| Get job stdout | `GET /api/v2/jobs/<id>/stdout?format=txt` | Same output as the web UI |

> **Rule one of AWX:** Every UI action has a REST API equivalent. Production teams use the API from CI/CD; humans use the UI for ad-hoc work.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCE +** | Ansible Automation Platform is the commercial product Red Hat sells; AWX is the same code. Hands-on AWX is a major resume differentiator. |
| **SRE / Platform** | AWX gives app teams a self-service web UI for "run the deployment playbook," with RBAC ensuring they can only run *their* templates. |
| **DevOps** | GitLab CI / GitHub Actions / Jenkins call AWX's REST API to trigger deployments. AWX becomes the central execution engine. |
| **Security / Compliance** | The audit log answers SOC 2 / ISO 27001 questions: who ran what, when, what changed. CLI Ansible cannot. |
| **AI / MLOps** | Data scientists trigger GPU provisioning via a web form (Survey) without touching SSH keys or `ansible.cfg`. |

---

## 🔧 The 4 Tasks

> Four exam-realistic phases that build the **install → connect → wire → launch (UI + API)** habit.

---

### Task 1 — Install microk8s and the AWX Operator

**Purpose:** Stand up the smallest possible Kubernetes cluster on a single Ubuntu host, then install the cluster-scoped AWX Operator that will manage AWX deployments.

```bash
sudo snap install microk8s --classic
sudo usermod -aG microk8s $USER && newgrp microk8s
microk8s status --wait-ready
microk8s enable dns ingress storage

alias kubectl='microk8s kubectl'
kubectl get nodes
kubectl create namespace awx
kubectl -n awx apply -f https://raw.githubusercontent.com/ansible/awx-operator/2.10.0/deploy/awx-operator.yaml

kubectl -n awx get pods
```

**Human-Readable Breakdown:** `microk8s` is Canonical's single-binary Kubernetes — perfect for a lab. Enable DNS (so pods can resolve each other), ingress (so the AWX UI is reachable from outside), and storage (so PostgreSQL has a PV). Create the `awx` namespace. Deploy the AWX Operator manifest — a Deployment + a CRD called `AWX` — that watches for AWX custom resources and reconciles them.

**Reading it left to right:** `snap install microk8s --classic` installs in confined-then-classic mode so it has root access to kernel features. `usermod -aG microk8s` adds you to the group so you can skip `sudo`. `enable dns ingress storage` runs three setup recipes shipped with microk8s. The `awx-operator.yaml` manifest registers the operator and the `AWX` CRD.

**The story:** This is the modern AWX install path. In 2020 you would have used `docker-compose up`; that path is now deprecated. The Kubernetes Operator pattern means upgrades are `kubectl apply` of a new manifest — no migration scripts, no manual downtime.

**Expected output:**

```text
microk8s (1.28/stable) v1.28.3 from Canonical installed
microk8s is running
NAME                       STATUS   ROLES    AGE   VERSION
ubuntu-host                Ready    <none>   2m    v1.28.3
namespace/awx created
customresourcedefinition.apiextensions.k8s.io/awxs.awx.ansible.com created
serviceaccount/awx-operator-controller-manager created
clusterrole.rbac.authorization.k8s.io/awx-operator-manager-role created
clusterrolebinding.rbac.authorization.k8s.io/awx-operator-manager-rolebinding created
deployment.apps/awx-operator-controller-manager created

NAME                                              READY   STATUS    RESTARTS   AGE
awx-operator-controller-manager-58df6dfc9-7rd9j   2/2     Running   0          25s
```

**Switches**

| Token | Meaning |
|---|---|
| `microk8s enable dns` | Install CoreDNS into the cluster |
| `microk8s enable ingress` | Install ingress-nginx |
| `microk8s enable storage` | Install hostpath provisioner (lab-grade PV) |
| `kubectl create namespace awx` | Isolated namespace for AWX objects |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `microk8s: command not found` | snap install hasn't refreshed the PATH; open a new shell |
| Operator pod CrashLoopBackOff | Check CPU/memory headroom; the operator wants ~512 MB |
| Network errors pulling images | Outbound 443 to ghcr.io / docker.io must work |

---

### Task 2 — Deploy AWX itself and reach the web UI

**Purpose:** Create an `AWX` custom resource that the operator will reconcile into running pods, wait for it, fetch the admin password, and log in.

```bash
cat > awx.yaml <<'EOF'
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
  namespace: awx
spec:
  service_type: nodeport
  nodeport_port: 30080
EOF
kubectl -n awx apply -f awx.yaml

kubectl -n awx get pods -w

# Once awx-... pods are Running and Ready, fetch the password:
kubectl -n awx get secret awx-admin-password \
    -o jsonpath="{.data.password}" | base64 -d ; echo

NODE_IP=$(hostname -I | awk '{print $1}')
echo "Open: http://${NODE_IP}:30080  (user: admin)"
```

**Human-Readable Breakdown:** Write a small YAML that declares one AWX instance with a NodePort service on port 30080 (so we can reach it without configuring DNS or ingress for the lab). Apply it. The Operator notices the new `AWX` resource and creates ~6 pods: web, task, EE (execution environment), and PostgreSQL. After 5–10 minutes everything is Ready. The password is auto-generated in a Kubernetes Secret — base64-decode it and log in.

**Reading it left to right:** `apiVersion: awx.ansible.com/v1beta1` is the CRD installed by the Operator. `kind: AWX` is the type. The Operator's reconciler reads the spec, creates the PostgreSQL StatefulSet, the AWX Deployment, the Service, the Secret containing the admin password, then waits for everything to be Ready.

**The story:** This is the entire AWX install. Three minutes of typing, ten minutes of waiting. In production, you would replace `nodeport` with an `Ingress` + a real domain + a real TLS cert, but for a lab the NodePort lets you reach the UI on `http://<host-ip>:30080`.

**Expected output:**

```text
awx.awx.ansible.com/awx created

NAME                                              READY   STATUS    RESTARTS   AGE
awx-operator-controller-manager-58df6dfc9-7rd9j   2/2     Running   0          5m
awx-postgres-13-0                                 1/1     Running   0          3m
awx-65bf68dd6c-2dx8t                              4/4     Running   0          2m

S0meStR0ngRand0mPasswordHere123==
Open: http://192.168.1.42:30080  (user: admin)
```

**Switches**

| Token | Meaning |
|---|---|
| `service_type: nodeport` | Expose AWX on every node's IP via the same port |
| `nodeport_port: 30080` | The port (must be in 30000-32767) |
| `awx-admin-password` Secret | Auto-generated by the Operator on first deploy |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Pods stuck in `Pending` | Not enough CPU/RAM; check `kubectl describe pod` |
| Pod stuck in `Init` | PostgreSQL PVC failed to bind; `microk8s enable storage` again |
| UI shows 502 Bad Gateway | The task pod is still starting; wait 60 seconds |
| Cannot reach NodePort externally | Cloud firewall blocks 30080; open it or use ingress |

---

### Task 3 — Wire a Project + Inventory + Credentials + Job Template

**Purpose:** Connect a real git repo as a Project, define an Inventory, store an SSH credential, then save the whole assembly as a launchable Job Template — all from the UI.

```text
1. Log in at http://<NODE_IP>:30080 as admin / <password from Task 2>

2. Resources → Projects → Add:
     Name:         demo-project
     Organization: Default
     SCM Type:     Git
     SCM URL:      https://github.com/ansible/ansible-tower-samples.git
     SCM Branch:   master
   → Save. AWX clones the repo into a project directory.

3. Resources → Inventories → Add → Add inventory:
     Name:         lab-inventory
     Organization: Default
   → Save. Then on the new inventory page:
     Hosts tab → Add → Host:
       Name: localhost
       Variables (YAML):
         ansible_connection: local
   → Save.

4. Resources → Credentials → Add:
     Name:            machine-localhost
     Credential Type: Machine
     Username:        $(whoami)   ← your linux user
   → Save (no SSH key needed because the demo plays use localhost).

5. Resources → Templates → Add → Add job template:
     Name:         demo-job
     Job Type:     Run
     Inventory:    lab-inventory
     Project:      demo-project
     Playbook:     hello_world.yml
     Credentials:  machine-localhost
   → Save.

6. Click the rocket icon → "Launch" → watch the live stdout.
```

**Human-Readable Breakdown:** A Project is a *link* to a git repo containing playbooks. An Inventory is a database-backed hosts file. A Credential is an encrypted secret (here, just an SSH user). A Job Template is the *combination* — a named recipe. Click Launch → AWX spins up an execution pod, clones the project, runs the playbook against the inventory with the credentials, streams stdout to the UI.

**The story:** *This is the entire enterprise Ansible workflow.* Devs push to git, Ops point Projects at it, Security manages Credentials, app teams click Launch (or call the API in CI). No one SSHes into a bastion. No one keeps a `~/.vault_pw` file on a laptop. Everything is logged.

**Expected output (in the Job's stdout pane):**

```text
PLAY [Hello World Sample] ****************************************************

TASK [Gathering Facts] *******************************************************
ok: [localhost]

TASK [Hello Message] *********************************************************
ok: [localhost] => {
    "msg": "Hello World!"
}

PLAY RECAP *******************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=0
```

**Switches** (UI fields, not CLI tokens — but listing for parity)

| Field | Meaning |
|---|---|
| Project SCM Type | `Git`, `Subversion`, `Mercurial`, or `Manual` (filesystem) |
| Credential Type | `Machine`, `Vault`, `Source Control`, `AWS`, etc. |
| Job Template Job Type | `Run` (execute the play) or `Check` (`--check` mode) |
| Inventory | The database-backed equivalent of `-i inventory` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Project sync fails | Wrong SCM URL or no internet from the cluster; check Project → "Sync" output |
| Job fails with "no module Python interpreter" | Set `ansible_python_interpreter` in the host vars |
| Credential prompts for password | You set "Prompt on launch" — uncheck to use stored value |
| Playbook not visible in dropdown | Re-sync the Project; the playbook list is cached |

---

### Task 4 — Capstone: Launch from UI *and* from REST API, then audit

**Task statement:** *"Take the `demo-job` Job Template from Task 3. Launch it once from the web UI. Then issue an identical launch via `curl` against the AWX REST API using a personal token. Inspect the Jobs list and confirm both runs appear with timestamps, the launching user (admin in both cases), and identical stdout."*

**Purpose:** Prove the equivalence of UI and API operations, generate two audit-log entries, and understand how a CI system would integrate with AWX.

```bash
AWX_HOST="http://<NODE_IP>:30080"
AWX_USER="admin"
AWX_PASS="<paste password from Task 2>"

curl -sk -u "${AWX_USER}:${AWX_PASS}" \
    -H "Content-Type: application/json" \
    -d '{"description": "personal access token", "scope": "write"}' \
    "${AWX_HOST}/api/v2/users/1/personal_tokens/" | tee token.json
TOKEN=$(jq -r .token token.json)

JT_ID=$(curl -sk -H "Authorization: Bearer ${TOKEN}" \
    "${AWX_HOST}/api/v2/job_templates/?name=demo-job" | jq -r '.results[0].id')
echo "Job Template ID: $JT_ID"

LAUNCH=$(curl -sk -X POST \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Content-Type: application/json" \
    -d '{}' \
    "${AWX_HOST}/api/v2/job_templates/${JT_ID}/launch/")
JOB_ID=$(echo "$LAUNCH" | jq -r .job)
echo "Launched job ID: $JOB_ID"

while true; do
    STATUS=$(curl -sk -H "Authorization: Bearer ${TOKEN}" \
        "${AWX_HOST}/api/v2/jobs/${JOB_ID}/" | jq -r .status)
    echo "Status: $STATUS"
    [[ "$STATUS" == "successful" || "$STATUS" == "failed" ]] && break
    sleep 2
done

curl -sk -H "Authorization: Bearer ${TOKEN}" \
    "${AWX_HOST}/api/v2/jobs/${JOB_ID}/stdout?format=txt"
```

**Human-Readable Breakdown:** Generate a personal access token via basic auth (one-time cost). Use that token from now on as a bearer token. Look up the Job Template's numeric ID. POST to its `/launch/` endpoint with an empty JSON body. Poll the job until terminal state. Fetch the stdout. Open the AWX UI's Jobs page — both runs (UI + API) appear side by side with timestamps and `admin` as the launching user.

**Layer stack you built:**

```text
Single-node Kubernetes (microk8s)
  └── awx namespace
        ├── awx-operator (reconciler)
        ├── awx-postgres-13 (state DB)
        └── awx (web + task + EE pods)
              ├── Project:    demo-project (git-linked)
              ├── Inventory:  lab-inventory (1 host: localhost)
              ├── Credential: machine-localhost (SSH user)
              └── Job Template: demo-job
                    ├── UI launch  → Job #1 → status=successful
                    └── API launch → Job #2 → status=successful
```

**The story:** This is the production pattern. CI/CD pipelines never call `ansible-playbook` directly anymore — they call `curl POST /api/v2/job_templates/<id>/launch/` against AWX. AWX handles credentials, audit, and scheduling. The pipeline only needs the AWX URL and a token.

**Expected output (truncated):**

```text
Job Template ID: 7
Launched job ID: 12
Status: pending
Status: waiting
Status: running
Status: running
Status: successful

PLAY [Hello World Sample] ****************************************************
TASK [Gathering Facts] *******************************************************
ok: [localhost]
TASK [Hello Message] *********************************************************
ok: [localhost] => { "msg": "Hello World!" }
PLAY RECAP *******************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=0
```

**Cleanup**

```bash
kubectl -n awx delete awx awx
kubectl delete namespace awx
# To remove microk8s entirely:
# sudo snap remove microk8s --purge
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `401 Unauthorized` from API | Token expired or wrong; regenerate |
| `404` on `/api/v2/job_templates/<id>/launch/` | Wrong ID; use the `?name=` filter to look it up |
| Polling never sees `successful` | Pod failed to schedule; check `kubectl -n awx get pods` |
| Stdout endpoint returns HTML | Add `?format=txt` query string |

---

## 🔍 AWX Decision Guide

```
Should I use CLI Ansible, or AWX/Tower?
  │
  ├── "Solo engineer, scripts in git, occasional manual runs"
  │       └── ✅ CLI Ansible
  │
  ├── "Team of 5+, need to share inventory and credentials"
  │       └── ✅ AWX (or Tower for paid support)
  │
  ├── "Compliance asks who ran what when"
  │       └── ✅ AWX — every job is an audit record
  │
  ├── "Need scheduled / recurring runs"
  │       └── ✅ AWX Schedules (or systemd timers + CLI)
  │
  ├── "Need to expose self-service to non-Ansible users"
  │       └── ✅ AWX Surveys + RBAC
  │
  └── "Need CI/CD to trigger Ansible"
          └── ✅ AWX REST API from your CI pipeline
```

---

## ✅ Lab Checklist (4 Tasks)

- [ ] 01 Install microk8s, enable `dns ingress storage`, deploy the AWX Operator
- [ ] 02 Create the `AWX` CR, wait for pods to be Ready, fetch the admin password, log in to the UI
- [ ] 03 Create a Project (git), Inventory (localhost), Credential (machine), and Job Template — launch it from the UI
- [ ] 04 Generate a personal token, launch the same Job Template via `curl`, poll until done, fetch stdout — confirm both runs in the Jobs list

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Tried to install AWX via Docker Compose | Outdated docs; install fails | Use the Kubernetes Operator path |
| Single-node K8s but under-provisioned VM | Pods OOMKilled or pending | At least 4 CPU + 8 GB RAM for the lab |
| Skipped the `storage` addon | PostgreSQL PVC stuck | `microk8s enable storage` |
| Used a non-NodePort service_type without ingress | Cannot reach UI | Use NodePort for labs |
| Hard-coded admin password | Won't work — auto-generated | Read from the Secret |
| Embedded creds in playbook | Defeats the point of AWX | Move them to Credentials |
| Skipped RBAC | Every user is admin | Configure roles per object |
| Used the API without HTTPS in prod | Token over the wire | Always TLS in prod |
| Forgot to "Sync" the Project after a git push | Job uses old playbook | Set Update on Launch on the Project |
| Logged stdout containing secrets | Secrets in the audit log | Always `no_log: true` on secret-handling tasks |

---

## 🎯 Career & Interview Strategy

**RHCE → Ansible Engineer**
- "I've deployed AWX on Kubernetes via the Operator, wired Projects to git, defined RBAC roles for the app teams, and integrated launch via REST API from our GitLab CI runners."

**SRE / Platform interview**
- "How does AWX add value over CLI Ansible?" → "Centralized credentials (no laptop-stored SSH keys), full audit log (compliance friendly), RBAC (app teams only see their templates), web UI (low-skill self-service), REST API (CI/CD integration), scheduling (replaces cron + bastion)."

**DevOps**
- "Our CI pipelines call AWX's `/api/v2/job_templates/<id>/launch/` instead of running Ansible locally. AWX is the system of record for who deployed what when."

**Security / Compliance**
- "Every Ansible execution is a row in the AWX Jobs database with launch user, timestamp, host changes, and full stdout. SOC 2 auditors love it."

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 01 — Ansible Architecture | The same playbooks AWX runs |
| Lab 02 — Collections | AWX Execution Environments bundle collections (custom EE images) |
| Lab 03 — Vault | AWX has its own Credential type for Vault passwords |
| Lab 08 — Roles | Job Templates reference roles via Project |
| Lab 11 — Rolling Deployments | AWX Workflow Templates orchestrate multi-stage rollouts |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
