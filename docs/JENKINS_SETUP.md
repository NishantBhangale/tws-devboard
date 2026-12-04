# Jenkins Setup Guide — DevBoard CI

This guide sets up the pipeline defined in the [`Jenkinsfile`](../Jenkinsfile) from scratch: one **controller (master)** node and one **build agent** node labelled `dev`.

![Jenkins pipeline stage view](images/jenkins-pipeline.png)

## Contents

1. [How it fits together](#1-how-it-fits-together)
2. [Prerequisites](#2-prerequisites)
3. [Install Jenkins on the controller](#3-install-jenkins-on-the-controller)
4. [Install plugins](#4-install-plugins)
5. [Prepare the `dev` agent](#5-prepare-the-dev-agent)
6. [Connect the agent to Jenkins](#6-connect-the-agent-to-jenkins)
7. [Configure tools](#7-configure-tools)
8. [Configure credentials](#8-configure-credentials)
9. [SonarCloud setup](#9-sonarcloud-setup)
10. [Docker Hub setup](#10-docker-hub-setup)
11. [Create the pipeline job](#11-create-the-pipeline-job)
12. [GitHub webhook](#12-github-webhook)
13. [Run and verify](#13-run-and-verify)
14. [Reports and artifacts](#14-reports-and-artifacts)
15. [Troubleshooting](#troubleshooting)
16. [Security notes](#security-notes)
17. [Setup checklist](#setup-checklist)

---

## 1. How it fits together

```mermaid
flowchart LR
    GH["GitHub<br/>tws-devboard"] -- "push webhook" --> M["Jenkins controller<br/>(master)"]
    M -- "SSH, label: dev" --> A["Jenkins agent<br/>dev"]
    A --> SC["SonarCloud"]
    A --> DH["Docker Hub"]
    A --> GH
```

| Node | Role |
|------|------|
| **Controller (master)** | Hosts the Jenkins UI, plugins, credentials and job configuration. Schedules builds but does not run them. |
| **Agent `dev`** | Runs every stage: Go, Node, Docker, Trivy, Gitleaks, Hadolint, SonarCloud scanner. The pipeline selects it with `agent { label "dev" }`. |

## 2. Prerequisites

| Item | Where | Notes |
|------|-------|-------|
| Two Linux machines (Ubuntu 22.04 or 24.04) | controller and agent | Agent needs enough disk for Docker images (20 GB or more is comfortable). |
| Java 17 or 21 | both | Use a version supported by your Jenkins release. |
| Network access | agent | Docker Hub, `dhi.io`, SonarCloud, GitHub and `proxy.golang.org`. |
| Open port 8080 | controller | If it is an AWS EC2 instance, add it to the Security Group inbound rules. |
| Open port 22 | agent | From the controller, for SSH. |
| Accounts | n/a | GitHub, Docker Hub, SonarCloud. |

## 3. Install Jenkins on the controller

Skip this step if Jenkins is already running.

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install -y fontconfig openjdk-21-jre jenkins
sudo systemctl enable --now jenkins
```

1. Open `http://<controller-ip>:8080`.
2. Unlock with the initial password: `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`.
3. Choose **Install suggested plugins**, create the admin user and confirm the Jenkins URL.

**Recommended:** go to **Manage Jenkins → Nodes → Built-In Node → Configure** and set **Number of executors** to `0`, so all builds run on the `dev` agent.

## 4. Install plugins

Go to **Manage Jenkins → Plugins → Available plugins**, search for each plugin, tick it and click **Install** (then restart Jenkins if asked).

| Plugin (name in the list) | Needed for |
|---------------------------|------------|
| **Pipeline** | Declarative pipelines (`pipeline { ... }`) |
| **Pipeline: Stage View** | The stage view shown in the screenshot above |
| **Git** | `git url: ...` and **Pipeline script from SCM** |
| **GitHub** | Webhook trigger and the **GitHub Hook Log** page |
| **Credentials Binding** | `withCredentials([...])` |
| **SSH Build Agents** | Connecting the `dev` agent over SSH |
| **Go** | The `go 'go-1.26.11'` tool in the `tools { }` block |
| **NodeJS** | The `nodejs 'node-24'` tool in the `tools { }` block |
| **SonarQube Scanner** | The `tool 'Sonarqube-scan-8.5.0'` installer for SonarScanner |

`archiveArtifacts` (used to save the reports) and `fingerprint` come with the core Pipeline plugins, so nothing extra is needed.

After installing, restart safely with `http://<controller-ip>:8080/safeRestart`.

## 5. Prepare the `dev` agent

Run these on the **agent** machine. The examples use the `ubuntu` user. The agent's work folder in this setup is `/home/ubuntu/jenkins_workspace`.

### 5.1 Base packages and Java

```bash
sudo apt-get update
sudo apt-get install -y git curl wget gnupg zip unzip fontconfig openjdk-21-jre
java -version
```

`zip` is required by the **Archive Previous Reports** stage.

### 5.2 Docker

Install Docker Engine by following the official guide for Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>. Then let the agent user run Docker without `sudo`:

```bash
sudo usermod -aG docker ubuntu
# log out and back in (or restart the agent) so the group change applies
docker version
docker run --rm hello-world
```

Docker is used for the image builds and also to run **Hadolint** (`hadolint/hadolint:v2.14.0`), which Jenkins pulls on first use.

### 5.3 Trivy

```bash
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install -y trivy
trivy --version
```

### 5.4 Tools Jenkins installs for you

You do **not** install these by hand. They are downloaded automatically by Jenkins (see [step 7](#7-configure-tools)) or by the pipeline itself:

| Tool | How it arrives |
|------|----------------|
| Go and Node.js | Jenkins tool installers |
| SonarScanner | Jenkins tool installer |
| Gitleaks | `go install` inside the **Secret Scan - Gitleaks** stage (pinned version) |
| govulncheck | `go install` inside the **Dependency Vulnerability Scan** stage (version from `GOVULNCHECK_VERSION`) |
| Hadolint | Docker image |

## 6. Connect the agent to Jenkins

### 6.1 SSH key

On the **controller**, as the user you will connect from (for example `jenkins` or your admin user):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/jenkins_agent -C "jenkins-agent"
cat ~/.ssh/jenkins_agent.pub
```

On the **agent**, add the public key:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "<paste the public key here>" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
mkdir -p /home/ubuntu/jenkins_workspace
```

### 6.2 Add the SSH credential in Jenkins

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

| Field | Value |
|-------|-------|
| Kind | SSH Username with private key |
| ID | `dev-agent-ssh` |
| Username | `ubuntu` |
| Private Key | **Enter directly**, paste the contents of `~/.ssh/jenkins_agent` (the private key) |

### 6.3 Add the node

**Manage Jenkins → Nodes → New Node**

| Field | Value |
|-------|-------|
| Node name | `dev` |
| Type | Permanent Agent |
| Number of executors | `1` or `2` |
| Remote root directory | `/home/ubuntu/jenkins_workspace` |
| Labels | `dev` |
| Usage | Only build jobs with label expressions matching this node |
| Launch method | Launch agents via SSH |
| Host | the agent's IP or DNS name |
| Credentials | `dev-agent-ssh` |
| Host Key Verification Strategy | Known hosts file verification (or Manually trusted key verification) |

Save, then open the node page and click **Launch agent**. The log should end with **Agent successfully connected and online**.

> The label `dev` must match exactly. The pipeline uses `agent { label "dev" }`, so if the label is different, the build waits forever.

## 7. Configure tools

**Manage Jenkins → Tools.** The names must match the `Jenkinsfile` exactly (they are case-sensitive).

### 7.1 Go

Under **Go installations → Add Go**:

| Field | Value |
|-------|-------|
| Name | `go-1.26.11` |
| Install automatically | Yes, from golang.org |
| Version | Go 1.26.11 |

### 7.2 NodeJS

Under **NodeJS installations → Add NodeJS**:

| Field | Value |
|-------|-------|
| Name | `node-24` |
| Install automatically | Yes, from nodejs.org |
| Version | NodeJS 24.x |

### 7.3 SonarQube Scanner

Under **SonarQube Scanner installations → Add SonarQube Scanner**:

| Field | Value |
|-------|-------|
| Name | `Sonarqube-scan-8.5.0` |
| Install automatically | Yes, from Maven Central |
| Version | the version in the name (`8.5.0`) |

> The `Jenkinsfile` uses `tool 'Sonarqube-scan-8.5.0'` for the scanner, and the `tools { go ...; nodejs ... }` block for Go and Node. If you rename any of them here, change the `Jenkinsfile` too.

## 8. Configure credentials

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials.**

| ID | Kind | Used for | Used in stage |
|----|------|----------|---------------|
| `dockerHubCreds` | Username with password | Docker Hub login, and the `dhi.io` (Docker Hardened Images) registry login | Build and Scan Docker Images, Push Images to Docker Hub |
| `sonarcloud-token` | Secret text | SonarCloud authentication (`SONAR_TOKEN`) | SonarCloud Quality Gate |
| `dev-agent-ssh` | SSH Username with private key | Controller to agent connection | Agent launch (not in the `Jenkinsfile`) |

### 8.1 `dockerHubCreds`

| Field | Value |
|-------|-------|
| Kind | Username with password |
| Scope | Global |
| Username | your Docker Hub username |
| Password | a Docker Hub **access token** (not your account password), see [step 10](#10-docker-hub-setup) |
| ID | `dockerHubCreds` |

### 8.2 `sonarcloud-token`

| Field | Value |
|-------|-------|
| Kind | Secret text |
| Scope | Global |
| Secret | the SonarCloud token, see [step 9](#9-sonarcloud-setup) |
| ID | `sonarcloud-token` |

The IDs are referenced in the `Jenkinsfile` as `credentialsId: "dockerHubCreds"` and `credentialsId: 'sonarcloud-token'`. The ID must match exactly.

## 9. SonarCloud setup

1. Sign in at <https://sonarcloud.io> with GitHub.
2. Create (or choose) your **organization**. The `Jenkinsfile` uses `-Dsonar.organization=nishantbhangale`. Change it if yours differs.
3. Create **two projects**, one per component, with these keys (they must match the `Jenkinsfile`):

   | Project | Key in `Jenkinsfile` |
   |---------|----------------------|
   | Frontend | `nishantbhangale_devboard-frontend` |
   | Backend | `devboard-backend` |

   Open each project in SonarCloud (**Information** page) and confirm that its key is exactly what the `Jenkinsfile` has. SonarCloud usually generates keys as `<organization>_<name>`, so check that the backend key was not meant to have the same prefix.
4. In each project go to **Administration → Analysis Method** and **turn off Automatic Analysis**. A project can use only one analysis method, and CI scans fail while Automatic Analysis is on.
5. Generate the token: **My Account → Security → Generate Tokens**, give it a name, and copy it right away. Store it in Jenkins as `sonarcloud-token` ([step 8.2](#82-sonarcloud-token)).

The pipeline passes `-Dsonar.qualitygate.wait=true`, so a failing **quality gate** fails the build.

## 10. Docker Hub setup

1. Sign in at <https://hub.docker.com>.
2. Create an access token: **Account settings → Personal access tokens → Generate new token**. Give it **Read & Write** permission and copy it.
3. Store it in Jenkins as the password of `dockerHubCreds` ([step 8.1](#81-dockerhubcreds)).
4. You do not have to create the repositories first. Docker Hub creates `devboard-frontend` and `devboard-backend` on the first push.

![Docker Hub repositories](images/docker-hub-repositories.png)

The pipeline also logs in to `dhi.io` with the same Docker Hub credentials. This registry hosts Docker Hardened Images, so the login is needed when a Dockerfile pulls a base image from `dhi.io`.

## 11. Create the pipeline job

1. **Dashboard → New Item**, name it `tws-devboard-ci`, choose **Pipeline**, click **OK**.
2. **Description** (optional): `Build, scan, test and push the DevBoard Go and Node images to Docker Hub`.
3. **Build Triggers**: tick **GitHub hook trigger for GITScm polling**.
4. **Pipeline** section:

   | Field | Value |
   |-------|-------|
   | Definition | Pipeline script from SCM |
   | SCM | Git |
   | Repository URL | `https://github.com/NishantBhangale/tws-devboard.git` |
   | Credentials | none (public repository). For a private repository, add a GitHub token credential. |
   | Branch Specifier | `*/main` |
   | Script Path | `Jenkinsfile` |

5. **Gitleaks scans the git history**, so make sure the clone is not shallow. If you add **Additional Behaviours → Advanced clone behaviours**, leave **Shallow clone** unticked.
6. Save.

## 12. GitHub webhook

This starts a build on every push.

1. In GitHub open the repository: **Settings → Webhooks → Add webhook**.
2. Fill in:

   | Field | Value |
   |-------|-------|
   | Payload URL | `http://<controller-ip>:8080/github-webhook/` (keep the trailing slash) |
   | Content type | `application/json` |
   | Events | Just the push event |

3. Save. GitHub sends a test ping, so check for a green tick under **Recent Deliveries**.
4. In Jenkins, the **GitHub Hook Log** page of the job shows every webhook it received.

The controller must be reachable from the internet on port 8080 (EC2 Security Group and any firewall).

## 13. Run and verify

1. Click **Build Now** once to test the whole setup.
2. Open the build's **Pipeline Overview** or **Console Output** and watch the stages go green.
3. A successful run has these results:
   - The build is named `#<number> - <12-character sha>`.
   - Every stage in the stage view is green, as in the screenshot at the top.
   - **Last Successful Artifacts** lists the report files.
   - Docker Hub shows `devboard-frontend` and `devboard-backend` with the new tag and `latest`.

## 14. Reports and artifacts

| Location | Content | Lifetime |
|----------|---------|----------|
| Build page → **Build Artifacts** | Reports of that build (`reports/**`) | Kept by Jenkins with the build |
| `<workspace>/reports/` on the agent | Reports of the most recent build | Zipped and emptied at the start of the next build |
| `<workspace>/reports_archive/` on the agent | `reports_<YYYY-MM-DD>_<HH-MM-SS>.zip` of earlier builds (IST) | Stays on the agent until you delete it |

The timestamp in a zip name is when the zip was created, which is the start of the next build, not when the old build ran.

To keep only the last 30 days of zips, add this line to the **Archive Previous Reports** stage:

```bash
find "$REPORTS_ARCHIVE_DIR" -name '*.zip' -mtime +30 -delete
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build stuck on "Waiting for next available executor" | No online node with label `dev` | Check the node is online and its label is exactly `dev` |
| `Invalid tool ID go-1.26.11` or `node-24` | Tool name or plugin missing | Install the Go and NodeJS plugins and use the exact names ([step 7](#7-configure-tools)) |
| `zip: command not found` | `zip` missing on the agent | `sudo apt-get install -y zip` |
| `permission denied ... /var/run/docker.sock` | Agent user is not in the `docker` group | `sudo usermod -aG docker ubuntu`, then reconnect the agent |
| `trivy: command not found` | Trivy not installed on the agent | Follow [step 5.3](#53-trivy) |
| `malformed import path` in the Gitleaks stage | The `go install` URL is damaged (for example, `https://` was pasted into it) | Use `go install github.com/zricethezav/gitleaks/v8@<version>` with no `https://` |
| Gitleaks stage fails | A secret was found in the history | Open `gitleaks_report.json`, rotate the secret, then clean the history |
| `npm audit` stage fails | Known vulnerabilities in npm packages | Run `npm audit fix` or update the packages (`--audit-level=high` limits it to serious ones) |
| SonarCloud: "You are running CI analysis while Automatic Analysis is enabled" | Automatic Analysis is on | Turn it off in the project's **Administration → Analysis Method** |
| SonarCloud: project not found or access denied | Wrong project key, organization or token | Compare the keys in the `Jenkinsfile` with the SonarCloud project |
| Quality gate failed | New code does not meet the gate | Open the SonarCloud project and fix the issues |
| `docker login` fails with unauthorized | Wrong or expired Docker Hub token | Create a new token and update `dockerHubCreds` |
| Webhook shows a red cross in GitHub | Jenkins not reachable, or URL missing the trailing slash | Open port 8080 and use `/github-webhook/` |
| Push stage skipped | An earlier stage failed | Fix the failing stage. By design, nothing is pushed when tests or scans fail. |

## Security notes

- Use a Docker Hub **access token**, not your account password, and rotate it regularly.
- Credentials are masked in the console log, but never `echo` them.
- The **Push Images to Docker Hub** stage should log in the same way as the build stage, with `echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin` inside a `'''` block. Avoid `docker login -p`, which can expose the password in the process list and logs.
- Keep the controller's executors at `0` so untrusted build steps never run on the controller.
- Restrict port 8080 and port 22 in your firewall or Security Group to the addresses that need them, and put Jenkins behind HTTPS when possible.
- Scans run with `--redact` for Gitleaks, so leaked values are not printed in the log.

## Setup checklist

- [ ] Controller installed, executors set to `0`
- [ ] Plugins: Pipeline, Stage View, Git, GitHub, Credentials Binding, SSH Build Agents, Go, NodeJS, SonarQube Scanner
- [ ] Agent has Java, Git, Docker (user in `docker` group), `zip`, Trivy
- [ ] Node `dev` is online with label `dev`
- [ ] Tools: `go-1.26.11`, `node-24`, `Sonarqube-scan-8.5.0`
- [ ] Credentials: `dockerHubCreds`, `sonarcloud-token`, `dev-agent-ssh`
- [ ] SonarCloud: organization, 2 projects, Automatic Analysis off, token created
- [ ] Docker Hub access token created
- [ ] Job `tws-devboard-ci` created (Pipeline script from SCM, `main`, `Jenkinsfile`)
- [ ] GitHub webhook added and delivering
- [ ] First build is green and the images appear on Docker Hub
