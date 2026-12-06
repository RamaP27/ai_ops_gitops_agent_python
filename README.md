# ai_ops_gitops_agent_python
ai_ops_gitops_agent_python

For GitOps, Argo CD or Flux can also be used on GKE. Keep the Git repository as the desired-state authority. Do not give the reasoning agent broad cluster-admin credentials.

## Architecture

```text
Cloud Monitoring alert / Pub/Sub
              |
              v
       FastAPI / ADK agent
              |
       Gemini on Vertex AI
              |
   Logging + metrics + evidence
              |
       Remediation proposal
              |
     Human approval / policy
              |
      Git pull request (PR)
              |
      Cloud Build validation
              |
    GitOps controller (Argo CD,
       Flux or Config Sync)
              |
             GKE
              |
      Monitoring / SLO checks
              |
       rollback / escalation
```

## Run locally

Python 3.11+ is recommended.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs`.

### Test the workflow

1. Analyze the sample incident:

```bash
curl -X POST http://127.0.0.1:8000/incidents/analyze \\
  -H "Content-Type: application/json" \\
  --data @sample_incident.json
```

2. Create a proposal:

```bash
curl -X POST http://127.0.0.1:8000/incidents/INC-2026-075/propose
```

3. Approve the proposal (demo token is `change-me`; change it before use):

```bash
curl -X POST http://127.0.0.1:8000/incidents/approve \\
  -H "Content-Type: application/json" \\
  -d '{"incident_id":"INC-2026-075","approver":"sre-oncall","token":"change-me"}'
```

4. Request handoff:

```bash
curl -X POST http://127.0.0.1:8000/incidents/INC-2026-075/execute \\
  -H "Content-Type: application/json" \\
  -d '{"incident_id":"INC-2026-075","approved_by":"sre-oncall"}'
```

The last endpoint deliberately does not execute `kubectl`. It returns a handoff message for the reviewed GitOps pipeline.

Run tests:

```bash
pytest -q
```

## Enable Gemini on Vertex AI

1. Set up a Google Cloud project and enable Vertex AI.
2. Authenticate locally using Application Default Credentials:

```bash
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

3. Edit `.env`:

```env
GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID
GOOGLE_CLOUD_LOCATION=global
GEMINI_MODEL=gemini-2.5-flash
USE_VERTEX_AI=true
```

4. Start the API again. The Gemini integration is advisory and falls back to deterministic diagnostics if the model call fails.

The runtime identity needs the minimum Vertex AI permissions required to call the model (commonly `roles/aiplatform.user`). Do not embed service-account keys in the image.

## Deploy to Cloud Run

Enable APIs:

```bash
gcloud services enable run.googleapis.com aiplatform.googleapis.com \\
  cloudbuild.googleapis.com artifactregistry.googleapis.com
```

Deploy from source:

```bash
gcloud run deploy ai-ops-gitops-agent \\
  --source . \\
  --region asia-south1 \\
  --no-allow-unauthenticated \\
  --set-env-vars USE_VERTEX_AI=true,GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID,GOOGLE_CLOUD_LOCATION=global
```

Configure a dedicated runtime service account with least-privilege permissions. Grant it Vertex AI access; add only the specific Logging/Monitoring read permissions needed by your integrations.

## Production hardening checklist

- Replace in-memory `STATE` with Firestore or Cloud SQL.
- Put the API behind authenticated IAM / Identity-Aware Proxy or an authenticated gateway.
- Store secrets in Secret Manager; rotate the approval credential.
- Integrate Cloud Logging and Cloud Monitoring query clients with narrowly scoped read-only access.
- Add Pub/Sub/Eventarc alert ingestion with deduplication and idempotency keys.
- Replace the JSON proposal adapter with a GitHub/GitLab/Cloud Source Repositories-compatible PR workflow.
- Run unit, integration, policy and canary checks in Cloud Build / Cloud Deploy.
- Use Policy Controller / Gatekeeper or Kyverno to enforce Kubernetes admission policy.
- Configure SLO-based rollback and an emergency kill switch.
- Add durable audit records and Vertex AI evaluation datasets for agent quality.
- Treat logs and incident payloads as untrusted input; redact secrets and personal data before sending to a model.

## Safety boundaries

This starter does not:
- run shell commands supplied by the model;
- execute `kubectl`;
- patch or delete Kubernetes resources;
- merge Git changes;
- bypass human review.

These are intentional safeguards. Add production integrations only behind explicit policy checks and independently authenticated approvals.
''',
"cloudbuild.yaml": r'''
steps:
  - name: python:3.11
    entrypoint: bash
    args: ["-c", "pip install -r requirements.txt && pytest -q"]
  - name: gcr.io/cloud-builders/docker
    args: ["build", "-t", "$_IMAGE", "."]
images:
  - "$_IMAGE"
substitutions:
  _IMAGE: "asia-south1-docker.pkg.dev/$PROJECT_ID/ai-ops/agent:latest"
''',
}

for name, content in files.items():
    (root / name).write_text(textwrap.dedent(content).lstrip(), encoding="utf-8")

zip_path = Path("/mnt/data/ai_ops_gitops_agent_python.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))

print(f"Created: {zip_path}")
print(f"Files: {sum(1 for p in root.rglob('*') if p.is_file())}")
Created: /mnt/data/ai_ops_gitops_agent_python.zip
Files: 15
Google Cloud implementation: AI-powered autonomous operations agent
For the Day 75 scenario, I recommend building a Gemini-powered AI SRE Agent with GitOps governance and human-in-the-loop remediation.

The solution should automatically detect production incidents, investigate Kubernetes workloads, correlate logs and metrics, identify configuration drift, recommend remediation and initiate a controlled GitOps workflow.

The key architectural principle:

AI investigates. Gemini reasons. Policy validates. Humans approve. GitOps deploys. Monitoring verifies.

1. Google tools and services required
Here is the Google Cloud technology stack I recommend.

Layer

Google tool / service

How it will be used

AI reasoning

Gemini on Vertex AI

Analyze incidents, correlate symptoms and recommend remediation

Agent framework

Google ADK (Python)

Build multi-step AI agents with custom tools

Agent hosting

Cloud Run

Host the Python AI operations service

Kubernetes

Google Kubernetes Engine (GKE)

Manage and monitor production workloads

Log analysis

Cloud Logging

Collect application, deployment and infrastructure logs

Monitoring

Cloud Monitoring

Detect unhealthy workloads, latency and request failures

Distributed tracing

Cloud Trace

Trace requests across microservices

Event orchestration

Pub/Sub + Eventarc

Trigger the agent when production alerts occur

CI/CD

Cloud Build

Build, test and validate remediation changes

Container registry

Artifact Registry

Store agent and application container images

Deployment governance

Cloud Deploy

Manage staged deployment and approval workflows

Kubernetes policy

GKE Policy Controller

Enforce security and deployment policies

Configuration management

Config Sync

Maintain Git-based desired-state configuration

Secret management

Secret Manager

Securely store credentials and approval secrets

Persistent state

Firestore

Store incident history, approvals and agent execution records

Analytics

BigQuery

Analyze incident patterns and AI agent performance

My recommended Google architecture
1. Incident Detection

Cloud Monitoring · Cloud Logging · Pub/Sub

2. AI Operations Agent

Python · Google ADK · Gemini on Vertex AI

Log Analysis

Cloud Logging

Metric Analysis

Cloud Monitoring

Root Cause Analysis

Gemini

Policy Validation

Policy Controller

3. Human Approval

Risk assessment · Approval · Audit trail

4. GitOps Deployment

Git PR · Cloud Build · Cloud Deploy · Config Sync

5. Production Health Verification

GKE · Cloud Monitoring · Automated rollback

Google's documentation provides Python ADK deployment paths for Cloud Run and GKE, including Gemini integration through Vertex AI. 

Google Cloud Documentation
+2

2. Python codebase
AI Ops GitOps Safety Agent

Python source code · 15 files · ZIP archive

Created
Download the complete codebase

Download AI Ops GitOps Agent – Python ZIP⁠

What's implemented in the codebase?
Component

Implementation

Incident API

FastAPI endpoints

AI reasoning

Gemini / Vertex AI integration (optional)

Diagnostics

Python-based incident signal analysis

Risk assessment

Remediation risk classification

GitOps

Generates remediation proposal files

Human approval

Approval-token validation

Audit logging

Structured execution audit events

Safety controls

Blocks direct production mutations

Testing

Pytest safety tests

Deployment

Dockerfile and Cloud Build configuration

Important: This is a working starter implementation, not a fully connected production platform. Cloud Logging and Monitoring integrations, live GKE diagnostics and Git pull-request creation are extension points. The included implementation uses the Gemini SDK directly; ADK can be added as the orchestration layer.

3. Run the project locally
After downloading and extracting the ZIP:
cd ai_ops_gitops_agent

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

uvicorn app.main:app --reload

Open:

http://localhost:8000/docs

You can test the incident workflow interactively using Swagger UI.
4. Enable Google Cloud services

gcloud services enable \
  aiplatform.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  logging.googleapis.com \
  monitoring.googleapis.com \
  container.googleapis.com \
  artifactregistry.googleapis.com \
  pubsub.googleapis.com

  Authenticate and configure your project:

  gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID

gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID

Set USE_VERTEX_AI=true in your environment and configure your project and model.
5. Deploy on Google Cloud Run
gcloud run deploy ai-ops-gitops-agent \
  --source . \
  --region asia-south1 \
  --no-allow-unauthenticated

  gcloud run deploy ai-ops-gitops-agent \
  --source . \
  --region asia-south1 \
  --no-allow-unauthenticated
  Configure the Cloud Run service identity with the necessary Vertex AI permissions.

6. Suggested next-level enhancements
For a more advanced implementation, I would extend this into a multi-agent architecture:
Agent	Responsibility	Google technology
Monitoring Agent	Detect production anomalies	Cloud Monitoring
Log Intelligence Agent	Analyze application logs	Cloud Logging + Gemini
RCA Agent	Identify root causes	Gemini + ADK
Remediation Agent	Generate corrective proposals	Gemini + Python
Governance Agent	Validate policies and approvals	Policy Controller
Deployment Agent	Coordinate controlled deployment	Cloud Build + Cloud Deploy
Verification Agent	Verify recovery and SLOs	Cloud Monitoring + BigQuery

My final recommendation: Build this as an ADK-based multi-agent system with Gemini on Vertex AI, deployed on Cloud Run, with GKE as the target infrastructure.

That would demonstrate a meaningful real-world application of Agentic AI, cloud architecture, Kubernetes, DevOps automation, observability and responsible AI
