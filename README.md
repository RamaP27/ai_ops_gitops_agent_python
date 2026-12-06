# AI Ops GitOps Safety Agent (Python)

A starter implementation for the Day 75 incident scenario: an AI operations agent made a Kubernetes change, the API accepted it, but production became unhealthy.

## Design principle

**The agent is advisory; Git is the source of truth; production changes go through reviewed GitOps.**

This codebase:
- Accepts incident details through FastAPI.
- Runs deterministic signal analysis.
- Optionally enriches the analysis with Gemini on Vertex AI.
- Creates a reviewable JSON remediation proposal.
- Requires a human approval token.
- Explicitly refuses to mutate a Kubernetes cluster directly.

It is a safe starter/demo, not a production-ready autonomous remediation platform. State is in memory, and the GitOps adapter writes a proposal file rather than opening a real pull request.

## Google Cloud services mapping

| Capability | Google product | Role in this use case |
|---|---|---|
| Reasoning and triage | Gemini on Vertex AI | Summarize evidence, suggest likely causes and safe next steps |
| Agent framework | Google ADK for Python | Build multi-step agents and custom tools (optional next step) |
| Agent hosting | Cloud Run | Host the FastAPI agent as a managed service |
| Kubernetes runtime | Google Kubernetes Engine (GKE) | Run the workloads being observed |
| Logs | Cloud Logging | Query application, cluster and agent logs |
| Metrics and alerts | Cloud Monitoring | Track availability, latency, error rates and alert policies |
| Traces | Cloud Trace / OpenTelemetry | Follow requests across services and agent tool calls |
| Audit | Cloud Audit Logs | Track administrative/API activity |
| Event routing | Pub/Sub + Eventarc | Trigger incident workflows from alert events |
| Build | Cloud Build | Test and build the agent container |
| Image storage | Artifact Registry | Store versioned container images |
| Progressive delivery | Cloud Deploy | Manage staged releases and approvals |
| Policy controls | GKE Policy Controller / Config Sync | Enforce policy and reconcile desired configuration |
| Secrets | Secret Manager | Store approval secrets and integration credentials |
| Durable state | Firestore or Cloud SQL | Replace in-memory incident/approval state |
| Analytics | BigQuery | Analyze incident history, agent decisions and SLO trends |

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
