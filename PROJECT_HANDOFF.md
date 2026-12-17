# GitOps Demo Project Handoff

Use this file as context when continuing work in a new session. It records project state and avoids needing to repeat the setup history. Do not add credentials or secret values here.

## Project

- Repository: <https://github.com/sanjaytech67-dotcom/gitops-demo>
- Local path: `C:\gitops-demo`
- Branch: `main`
- Topic: GitOps CI/CD demo using GitHub Actions, Docker Hub, Kubernetes (kind), and Argo CD.
- Student is preparing a midterm demonstration.

## Current verified state

Last checked on 2026-11-14:

- Local branch was clean and aligned with `origin/main`, except for the untracked `gitops-midterm-handbook.html`.
- Latest repository commit: `aa4868a` — CI-generated deployment manifest update.
- App source change: `faa4751` — added a visible “Live update” line to `index.html`.
- Current deployed image: `sanju9067/gitops-demo:faa4751b0681881ee7cacbd54aa92344780863c0`.
- Argo CD Application `gitops-demo` in namespace `argocd`: `Synced` and `Healthy`, revision `aa4868a2a202414dfff175de55917b6b9e56fe57`.
- Kubernetes Deployment `gitops-demo` in namespace `default`: 1/1 available; app Pod was Running/Ready.
- The app page and `/health` endpoint were checked through a port-forward; `/health` returned `ok`.
- The GitHub Actions run for the homepage update succeeded: <https://github.com/sanjaytech67-dotcom/gitops-demo/actions/runs/43561972513>.

Cluster state can change. Recheck it before reporting it as current:

```powershell
kubectl get application gitops-demo -n argocd -o wide
kubectl get deployment gitops-demo -n default -o wide
kubectl get pods -l app=gitops-demo -n default
```

## How the pipeline works

1. A source change pushed to `main` triggers `.github/workflows/ci.yml`.
2. CI builds the container and runs it to check `/health`.
3. On a push (not a pull request), CI authenticates to Docker Hub using repository Actions secrets and publishes `latest` and a commit-SHA tag.
4. CI changes `deployment.yaml` to use the commit-SHA image and pushes a bot-authored manifest commit.
5. Pushes that change only `deployment.yaml` are ignored by the build workflow, avoiding a rebuild loop.
6. Argo CD watches the repository and automatically syncs the desired state to Kubernetes.
7. Kubernetes rolls out the image; readiness, liveness, and startup probes check `/health`.

Required GitHub repository secrets are named `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. Never record their values here. A Docker Hub PAT was previously pasted into chat; the user said they handled the exposure. Do not request or repeat its value.

## Useful project files

- `.github/workflows/ci.yml` — CI build, smoke test, image publish, and manifest update.
- `Dockerfile` — Nginx image for the static app.
- `index.html` — demo application page.
- `deployment.yaml` and `service.yaml` — Kubernetes app resources.
- `argocd/application.yaml` — Argo CD Application configured for this GitHub repository.
- `monitoring/` — Prometheus and Grafana prototype manifests.
- `MIDTERM_REPORT.md` — midterm report draft.
- `GITOPS_PRESENTATION_GUIDE.md` and `single-presentation.html` — presentation material.
- `gitops-midterm-handbook.html` — detailed local rehearsal handbook; currently untracked and not pushed.

## Demo quick commands (PowerShell)

```powershell
cd C:\gitops-demo
git status --short --branch
kubectl get nodes
kubectl get pods -A
kubectl get application gitops-demo -n argocd -o wide
kubectl get deployment,service -n default
kubectl port-forward svc/gitops-demo 8080:80
```

Leave the port-forward running. In another terminal:

```powershell
curl.exe http://localhost:8080/health
```

Open `http://localhost:8080` in a browser. Stop port-forwarding with `Ctrl+C`.

## Known limitations and presentation wording

- Automated rollback is **not implemented**; present it as future work.
- Monitoring is a prototype. Do not claim alerting or production-ready dashboards unless verified.
- The demo uses a local kind cluster and a simple static Nginx application.
- Formal comparison and recovery-time evaluation remain future work.
- Describe the verified workflow as: code push → CI health check/build → Docker Hub image → Git manifest update → Argo CD sync → Kubernetes rollout.

## Next-session instructions

Start by reading this handoff, then inspect `git status`, the latest GitHub Actions run, and the current Argo CD/Kubernetes status before making claims or changes. The user asked for a midterm demo guide and end-to-end explanation; avoid re-asking them to repeat project context.
