# Jenkins Multibranch Pipeline — Declarative CI/CD Demo

A foundational Jenkins Multibranch Pipeline project demonstrating automated, branch-aware CI/CD pipeline execution using a declarative `Jenkinsfile`.

* **Category:** CI/CD / Jenkins / Pipeline Automation
* **Skill Level:** Beginner to Intermediate DevOps
* **Repository:** `https://github.com/ManojKumar8244/jenkins-multibranch-demo.git`
* **Pipeline File:** `Jenkins/Project-1/Jenkinsfile`

---

## 1. Project Overview & Objectives

### Primary Objectives
* Demonstrate Jenkins Multibranch Pipeline configuration and automatic branch discovery across a Git repository.
* Implement a complete declarative CI/CD pipeline covering standard software delivery stages.
* Establish a reusable `Jenkinsfile` template applicable to real-world projects.

### Technical & Business Value
* **Automated Branch Discovery:** Every branch containing a `Jenkinsfile` (`main`, `feature`, `hotfix`) receives an isolated, automatically managed CI/CD pipeline without manual job creation.
* **Pipeline-as-Code:** Pipeline definitions live in source control alongside application code, enabling version tracking and pull-request reviews.
* **Fail-Fast Quality Gates:** Sequential stages halt immediately on failure so broken code never reaches packaging or deployment.

---

## 2. Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Jenkins (LTS)** | CI/CD automation server hosting and executing the Multibranch Pipeline |
| **Jenkins Multibranch Pipeline** | Job type that auto-discovers repository branches and creates per-branch pipelines |
| **Declarative Pipeline (`Jenkinsfile`)** | Pipeline-as-code syntax defining the agent allocation and 6 sequential stages |
| **Git & GitHub** | Source code management (`main`, `feature`, `hotfix`) and webhook push event trigger |
| **AWS EC2 (Ubuntu Linux)** | Cloud virtual machine hosting the Jenkins server on port `8080` |

---

## 3. Architecture & Execution Flow

### Branch Discovery Flow
```text
GitHub Repository (jenkins-multibranch-demo)
 ├── main branch    ──► contains Jenkins/Project-1/Jenkinsfile ──┐
 ├── feature branch ──► contains Jenkins/Project-1/Jenkinsfile ──┼──► Jenkins Multibranch Scan ──► Isolated Branch Pipelines
 └── hotfix branch  ──► contains Jenkins/Project-1/Jenkinsfile ──┘
```

### 6-Stage Sequential Pipeline Flow (Fail-Fast)
```text
git push ──► GitHub Webhook (/github-webhook/) ──► Jenkins Branch Scan
  │
  ▼
[1. Checkout] ──► [2. Compile] ──► [3. Review] ──► [4. Test] ──► [5. Package application] ──► [6. Deploy application] ──► Pipeline Success
       │                │               │              │                    │                           │
       └────────────────┴───────────────┴──────────────┴────────────────────┴───────────────────────────┴──(on failure)──► Pipeline Aborted
```

---

## 4. Declarative `Jenkinsfile`

Stored at `Jenkins/Project-1/Jenkinsfile` across `main`, `feature`, and `hotfix`:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                sh 'echo Checkout code'
            }
        }
        stage('Compile') {
            steps {
                sh 'echo compile application'
            }
        }
        stage('Review') {
            steps {
                sh 'echo Review application'
            }
        }
        stage('Test') {
            steps {
                sh 'echo Test application'
            }
        }
        stage('Package application') {
            steps {
                sh 'echo package application'
            }
        }
        stage('Deploy application') {
            steps {
                sh 'echo Deployment application'
            }
        }
    }
}
```

> **Design Note:** `agent any` is declared at the top-level `pipeline` block so a single build executor is allocated across all 6 stages, reducing workspace checkout and teardown overhead.

---

## 5. Step-by-Step Implementation Guide

### Step 1: Provision & Install Jenkins on Ubuntu EC2
1. Launch an Ubuntu EC2 instance (`t3.small` or `t2.medium`) with inbound Security Group rules for **SSH (`22`)** and **Custom TCP (`8080`)**.
2. Install Java 21, Git, and Jenkins LTS:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y fontconfig openjdk-21-jdk git

   sudo mkdir -p /etc/apt/keyrings
   sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
     https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

   echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
     sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

   sudo apt update && sudo apt install -y jenkins
   sudo systemctl enable --now jenkins
   ```
3. Retrieve the initial unlock password and complete the setup wizard at `http://<EC2_PUBLIC_IP>:8080` with **Install suggested plugins**:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

### Step 2: Create the Repository & Push Branches
1. Initialize the repository, create `Jenkins/Project-1/Jenkinsfile`, and push `main`, `feature`, and `hotfix`:
   ```bash
   git clone https://github.com/ManojKumar8244/jenkins-multibranch-demo.git
   cd jenkins-multibranch-demo
   mkdir -p Jenkins/Project-1
   # Add Jenkinsfile content to Jenkins/Project-1/Jenkinsfile

   git branch -M main
   git add .
   git commit -m "Add declarative Jenkinsfile with 6 CI/CD stages"
   git push -u origin main

   git checkout -b feature
   git push -u origin feature

   git checkout main
   git checkout -b hotfix
   git push -u origin hotfix
   ```

### Step 3: Configure the Jenkins Multibranch Pipeline Job
1. Open Jenkins Dashboard → **New Item** → name the job `Jenkins-Multibranch-CICD-Demo` → select **Multibranch Pipeline** → click **OK**.
2. Under **Branch Sources**, click **Add source → GitHub** and enter `https://github.com/ManojKumar8244/jenkins-multibranch-demo.git`.
3. Under **Build Configuration**, set **Mode** to `by Jenkinsfile` and **Script Path** to:
   ```text
   Jenkins/Project-1/Jenkinsfile
   ```
4. Under **Scan Multibranch Pipeline Triggers**, enable **Periodically if not otherwise run** (`1 minute`) as a fallback trigger and click **Save**.

### Step 4: Configure GitHub Webhook Automation
1. In GitHub, navigate to **Settings → Webhooks → Add webhook**.
2. Set **Payload URL** to `http://<EC2_PUBLIC_IP>:8080/github-webhook/`.
3. Set **Content type** to `application/json`, select **Just the push event**, mark **Active**, and click **Add webhook**.

---

## 6. Verification & Expected Outcomes

* **Branch Indexing:** Jenkins scanned the repository and automatically created sub-pipelines for `main`, `feature`, and `hotfix`.
* **Stage Execution:** All 6 stages (`Checkout`, `Compile`, `Review`, `Test`, `Package application`, `Deploy application`) executed sequentially and completed with `Finished: SUCCESS`.
* **Webhook Automation:** Pushing commits to any branch delivers a `200 OK` webhook payload to `/github-webhook/`, triggering automatic branch indexing and pipeline execution.

---

## 7. Challenges & Learnings

| Challenge | Root Cause | Resolution |
| :--- | :--- | :--- |
| `Jenkinsfile` not found during branch indexing | Stale Git cache or directory path containing spaces (`Project 1`) | Cleared `/var/lib/jenkins/caches/` and standardized path without spaces (`Jenkins/Project-1/Jenkinsfile`) |
| Webhook returned `200 OK` but scans only ran on timer | Branch source was configured as generic `Git` instead of `GitHub` | Switched Branch Source to **GitHub** so `/github-webhook/` events trigger immediate branch indexing |
| Need for fail-fast pipeline behavior | Explicit `catchError` blocks can mask stage failures | Used default sequential declarative stages without `catchError` so any stage failure immediately aborts deployment |

### Key Takeaways
1. **Multibranch Pipelines** eliminate manual per-branch job maintenance and treat every feature and hotfix branch as a first-class CI/CD citizen.
2. **Real-World Extensibility:** Replacing the `sh 'echo ...'` steps with `mvn`, `npm`, `docker`, and `kubectl` commands turns this template directly into a production CI/CD pipeline.
