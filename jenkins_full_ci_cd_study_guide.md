# Jenkins Tutorial for Beginners – Full Guide to CI/CD

* **Source Video:** [Jenkins Tutorial for Beginners – Full Guide to CI/CD (ProgrammingKnowledge)](https://www.youtube.com/watch?v=ecTqBWP4k88)
* **Duration:** ~2 Hours (Full Course Compilation)
* **Goal:** Master Jenkins fundamentals, installation across operating systems, architecture, Freestyle vs. Pipeline jobs, Git/GitHub integration, automated triggers, and end-to-end CI/CD workflows.

---

## 📑 Table of Contents
1. [Introduction to CI/CD & Jenkins](#1-introduction-to-cicd--jenkins)
2. [Jenkins Architecture](#2-jenkins-architecture)
3. [Prerequisites & Installation Setups](#3-prerequisites--installation-setups)
   - [Step 0: Installing Java (JDK)](#step-0-installing-java-jdk)
   - [Option A: Windows Installation](#option-a-windows-installation)
   - [Option B: macOS Installation](#option-b-macos-installation)
   - [Option C: Linux (Ubuntu/Debian) Installation](#option-c-linux-ubuntudebian-installation)
   - [Option D: Docker Setup (Quick Alternative)](#option-d-docker-setup-quick-alternative)
4. [Initial Unlock & Post-Installation Setup](#4-initial-unlock--post-installation-setup)
5. [Navigating the Jenkins Dashboard & Administration](#5-navigating-the-jenkins-dashboard--administration)
6. [Creating Your First Freestyle Job](#6-creating-your-first-freestyle-job)
7. [Build Triggers & Cron Scheduling](#7-build-triggers--cron-scheduling)
8. [Git & GitHub Integration](#8-git--github-integration)
9. [Jenkins Pipelines & `Jenkinsfile` (Pipeline-as-Code)](#9-jenkins-pipelines--jenkinsfile-pipeline-as-code)
10. [End-to-End CI/CD Workflow Demonstration](#10-end-to-end-cicd-workflow-demonstration)
11. [Best Practices & Troubleshooting Cheat Sheet](#11-best-practices--troubleshooting-cheat-sheet)

---

## 1. Introduction to CI/CD & Jenkins

### What is CI/CD?
* **Continuous Integration (CI):** A development practice where developers merge code changes into a central repository (e.g., GitHub) frequently—often multiple times a day. Each merge triggers an automated build and automated test suite to detect integration bugs early.
* **Continuous Delivery (CD):** Extends CI by automatically preparing and deploying all code changes to a testing/staging environment after the build stage. Production deployment requires manual approval.
* **Continuous Deployment (CD):** Every change that passes all stages of your production pipeline is released automatically to end users with zero human intervention.

### What is Jenkins?
* **Definition:** An open-source automation server written in **Java** (originally forked from the Hudson project).
* **Purpose:** Orchestrates the entire software delivery lifecycle—fetching code, compiling, running unit/integration tests, packaging artifacts (`.jar`, `.war`, Docker images), and deploying to servers/cloud.
* **Why Jenkins?**
  * **1,800+ Plugins:** Integrates with almost every DevOps tool (Git, Maven, Gradle, Docker, Kubernetes, AWS, SonarQube, Slack).
  * **Platform Independent:** Runs anywhere Java runs (Windows, Linux, macOS, Docker).
  * **Free & Open Source:** Massive community support and extensive documentation.

---

## 2. Jenkins Architecture

Jenkins uses a **Controller–Agent** (formerly Master–Slave) distributed architecture to handle workloads efficiently.

```text
+-------------------------------------------------------------------+
|                        JENKINS CONTROLLER                         |
|  - Hosts Web UI (Port 8080) & REST API                            |
|  - Stores configurations, plugins, credentials & build logs       |
|  - Schedules jobs & monitors Agent health                         |
+---------------------------------+---------------------------------+
                                  |
                 (SSH / JNLP / Inbound Agent Connection)
                                  |
        +-------------------------+-------------------------+
        |                                                   |
        v                                                   v
+-------------------------------+   +-------------------------------+
|        JENKINS AGENT 1        |   |        JENKINS AGENT 2        |
|  - OS: Linux (Ubuntu)         |   |  - OS: Windows / macOS        |
|  - Executes build/test steps  |   |  - Executes platform builds   |
|  - Tools: Docker, Maven, JDK  |   |  - Tools: .NET, Xcode, Node   |
+-------------------------------+   +-------------------------------+
```

* **Jenkins Controller:** The brain of the operation. Avoid running heavy builds directly on the controller in production to prevent resource exhaustion and security risks.
* **Jenkins Agents (Nodes):** Worker machines connected to the controller that actually execute the build steps. You can assign jobs to specific agents using **Labels** (e.g., `linux`, `docker`, `windows`).

---

## 3. Prerequisites & Installation Setups

### Step 0: Installing Java (JDK)
Because Jenkins is a Java application, **Java Development Kit (JDK 11, JDK 17, or JDK 21)** is mandatory before installing Jenkins.

* **Verify Java Installation:**
  ```bash
  java -version
  ```
* **Set `JAVA_HOME` Environment Variable:**
  * **Windows:** Search *Edit the system environment variables* $\rightarrow$ *Environment Variables* $\rightarrow$ Add `JAVA_HOME` pointing to `C:\Program Files\Java\jdk-17` and add `%JAVA_HOME%\bin` to `Path`.
  * **Linux/macOS:** Add to `~/.bashrc` or `~/.zshrc`:
    ```bash
    export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    ```

---

### Option A: Windows Installation
1. Go to the official Jenkins download page: [https://www.jenkins.io/download/](https://www.jenkins.io/download/)
2. Under **LTS (Long-Term Support)**, select **Windows** to download the `.msi` installer (`jenkins.msi`).
3. Run the `.msi` installer:
   * **Destination Folder:** Keep default (`C:\Program Files\Jenkins`).
   * **Service Logon Credentials:** Select **Run service as LocalSystem** (for local learning) or specify a dedicated local/domain user account.
   * **Port Selection:** Default is `8080`. Click **Test Port** to ensure no other service (like Tomcat or another web app) is using `8080`.
   * **Java Home Directory:** Browse and select your installed JDK folder (e.g., `C:\Program Files\Java\jdk-17\`).
4. Complete the wizard. Jenkins will automatically install and start as a Windows Background Service (`services.msc` $\rightarrow$ *Jenkins*).

---

### Option B: macOS Installation
Using **Homebrew** is the cleanest method on macOS:
1. Install Jenkins LTS via Homebrew:
   ```bash
   brew install jenkins-lts
   ```
2. Start the Jenkins background service:
   ```bash
   brew services start jenkins-lts
   ```
3. Useful macOS service management commands:
   ```bash
   brew services restart jenkins-lts
   brew services stop jenkins-lts
   brew upgrade jenkins-lts
   ```

---

### Option C: Linux (Ubuntu/Debian) Installation
Run the following commands in your terminal to add the official Jenkins repository and install Jenkins LTS:

```bash
# 1. Update package index and install Java 17
sudo apt update
sudo apt install -y fontconfig openjdk-17-jre
java -version

# 2. Add the Jenkins GPG key and repository
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# 3. Update package list and install Jenkins
sudo apt update
sudo apt install -y jenkins

# 4. Enable and start the Jenkins systemd service
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

---

### Option D: Docker Setup (Quick Alternative)
If you have Docker installed, you can spin up an isolated Jenkins instance in seconds:
```bash
docker run -d \
  --name jenkins-server \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

---

## 4. Initial Unlock & Post-Installation Setup

Once Jenkins is running, follow these exact steps in your browser:

1. **Access the Web UI:** Navigate to `http://localhost:8080` (or `http://<your-server-ip>:8080`).
2. **Unlock Jenkins:** Jenkins generates a one-time initial administrator password stored on disk. Retrieve it based on your OS:
   * **Windows:** Open `C:\Program Files\Jenkins\secrets\initialAdminPassword` in Notepad.
   * **Linux:**
     ```bash
     sudo cat /var/lib/jenkins/secrets/initialAdminPassword
     ```
   * **macOS:**
     ```bash
     cat ~/.jenkins/secrets/initialAdminPassword
     ```
   * **Docker:**
     ```bash
     docker exec jenkins-server cat /var/jenkins_home/secrets/initialAdminPassword
     ```
   * Paste the 32-character alphanumeric string into the **Administrator password** box and click **Continue**.
3. **Customize Jenkins (Plugins):**
   * Click **Install suggested plugins** (installs Git, Pipeline, Folders, Credentials, SSH Build Agents, Timestamper, Workspace Cleanup, etc.).
   * Wait for all plugins to finish downloading and installing.
4. **Create First Admin User:**
   * Fill in **Username**, **Password**, **Full name**, and **E-mail address**.
   * Click **Save and Continue** (avoid continuing as `admin` so you have a dedicated user).
5. **Instance Configuration:**
   * Verify the Jenkins URL (`http://localhost:8080/`) and click **Save and Finish** $\rightarrow$ **Start using Jenkins**.

---

## 5. Navigating the Jenkins Dashboard & Administration

### Key Dashboard Areas
* **New Item:** Create a new job/project (Freestyle, Pipeline, Multi-branch Pipeline, Folder).
* **Build History:** Timeline of past and currently executing builds across all jobs.
* **Manage Jenkins:** Central configuration hub:
  * **System:** Global settings (Executor count, Jenkins URL, Email/SMTP notifications, GitHub servers).
  * **Tools:** Configure paths or auto-installers for JDK, Git, Maven, Gradle, NodeJS, and Docker.
  * **Plugins:** Install, update, or remove plugins (*Available plugins*, *Installed plugins*, *Updates*).
  * **Nodes:** Add and manage remote build agents.
  * **Security & Credentials:** Manage user accounts, role-based permissions, SSH keys, API tokens, and Secret Text.

### Essential Plugins to Verify/Install
1. **Git Plugin** (Usually pre-installed via suggested plugins)
2. **Pipeline** (Workflow Aggregator)
3. **GitHub Integration Plugin**
4. **Blue Ocean** or **Pipeline: Stage View** (Visualizes pipeline stages cleanly)
5. **Maven Integration** / **NodeJS** (Depending on your tech stack)

---

## 6. Creating Your First Freestyle Job

A **Freestyle Project** is a GUI-driven job configuration ideal for simple tasks and learning basic Jenkins mechanics.

### Step-by-Step Setup
1. From the Jenkins Dashboard, click **New Item**.
2. Enter an item name (e.g., `My-First-Freestyle-Job`), select **Freestyle project**, and click **OK**.
3. **General Tab:**
   * Add a clear description (e.g., `"Basic shell/batch execution test job"`).
   * *(Optional)* Check **Discard old builds** and set *Max # of builds to keep* to `10` to save disk space.
4. **Source Code Management (SCM):** Select **None** for this initial test.
5. **Build Steps:**
   * Click **Add build step**:
     * On **Linux/macOS**, select **Execute shell** and enter:
       ```bash
       echo "Hello from Jenkins!"
       date
       whoami
       pwd
       ```
     * On **Windows**, select **Execute Windows batch command** and enter:
       ```bat
       echo Hello from Jenkins!
       date /t
       time /t
       cd
       ```
6. Click **Save**.
7. **Run & Inspect:**
   * Click **Build Now** on the left sidebar.
   * Click the build number (`#1`) under **Build History** $\rightarrow$ **Console Output**.
   * Verify the commands executed and the final line displays `Finished: SUCCESS`.

---

## 7. Build Triggers & Cron Scheduling

Jenkins can start builds automatically without clicking **Build Now**. Under **Configure $\rightarrow$ Triggers**:

| Trigger Type | How It Works | Best Use Case |
| :--- | :--- | :--- |
| **Trigger builds remotely** | Triggers a build via an HTTP GET/POST request with an authentication token. | Custom scripts or external tools. |
| **Build after other projects are built** | Chains jobs together (Upstream $\rightarrow$ Downstream). | Running integration tests after a unit-test job passes. |
| **Build periodically** | Runs on a strict schedule regardless of code changes. | Nightly regression suites, cleanup scripts. |
| **Poll SCM** | Checks Git at set intervals; builds *only* if new commits exist. | Environments behind firewalls where webhooks can't reach Jenkins. |
| **GitHub hook trigger for GITScm polling** | GitHub pushes an instant HTTP POST event to Jenkins on every `git push`. | **Recommended** for instant CI feedback. |

### Jenkins Cron Syntax Reference
Jenkins uses a 5-field cron format: `MINUTE HOUR DOM MONTH DOW`
* `H` (Hash) distributes load evenly across the time window so all jobs don't spike at `:00`.

```text
* * * * *
| | | | |
| | | | +---- Day of Week (0 - 7) (Sunday = 0 or 7)
| | | +------ Month (1 - 12)
| | +-------- Day of Month (1 - 31)
| +---------- Hour (0 - 23)
+------------ Minute (0 - 59)
```

**Common Cron Examples:**
* `H/15 * * * *` — Every 15 minutes
* `H * * * *` — Once every hour
* `H 2 * * *` — Once every day around 2:00 AM
* `H 9 * * 1-5` — Every weekday (Mon–Fri) around 9:00 AM

---

## 8. Git & GitHub Integration

### Step 1: Ensure Git is Configured in Jenkins
1. Install Git on the machine running Jenkins (`git --version`).
2. Go to **Manage Jenkins $\rightarrow$ Tools $\rightarrow$ Git installations**.
3. Ensure **Path to Git executable** is set to `git` (or full path like `/usr/bin/git` or `C:\Program Files\Git\bin\git.exe`) and click **Save**.

### Step 2: Connect a Public or Private GitHub Repo
1. Open your job configuration $\rightarrow$ **Source Code Management** $\rightarrow$ Select **Git**.
2. Paste your **Repository URL** (e.g., `https://github.com/username/my-app.git`).
3. **For Private Repositories:**
   * Generate a **Personal Access Token (PAT)** in GitHub (*Settings $\rightarrow$ Developer settings $\rightarrow$ Personal access tokens*).
   * In Jenkins under **Credentials**, click **Add $\rightarrow$ Jenkins**.
   * Kind: **Username with password** $\rightarrow$ Enter your GitHub username and paste the PAT as the Password.
   * Select the newly created credential from the dropdown.
4. **Branch Specifier:** Change `*/master` to `*/main` (matching your default GitHub branch).

### Step 3: Setting Up GitHub Webhooks (Instant Auto-Builds)
> *Note: GitHub must be able to reach your Jenkins URL over the internet. If running locally (`localhost:8080`), use a tunneling tool like **ngrok** (`ngrok http 8080`) to get a public HTTPS URL.*

1. **In Jenkins Job Configuration:**
   * Under **Triggers**, check **GitHub hook trigger for GITScm polling** and click **Save**.
2. **In GitHub Repository:**
   * Go to **Settings $\rightarrow$ Webhooks $\rightarrow$ Add webhook**.
   * **Payload URL:** `http://<your-jenkins-public-url>/github-webhook/` *(trailing slash is mandatory!)*.
   * **Content type:** `application/json`.
   * **Which events would you like to trigger this webhook?** Select **Just the push event**.
   * Check **Active** and click **Add webhook**.
3. **Test It:** Push a commit to your GitHub repository; Jenkins will trigger a build within seconds.

---

## 9. Jenkins Pipelines & `Jenkinsfile` (Pipeline-as-Code)

Instead of clicking through GUI menus in Freestyle jobs, modern CI/CD uses **Declarative Pipelines** stored directly inside your source code repository in a file named `Jenkinsfile`.

### Why Use Pipelines?
* **Version Controlled:** Pipeline changes are tracked in Git alongside application code.
* **Durable:** Survives Jenkins controller restarts.
* **Complex Workflows:** Supports parallel stages, conditional execution (`when`), retries, timeouts, and manual approval gates (`input`).

### Anatomy of a Declarative `Jenkinsfile`

```groovy
pipeline {
    // 1. Define where the pipeline runs ('any' uses any available executor)
    agent any

    // 2. Optional: Tools configured in Manage Jenkins -> Tools
    tools {
        // maven 'Maven-3.9'
        // jdk 'JDK-17'
    }

    // 3. Optional: Environment variables available to all stages
    environment {
        APP_NAME = 'demo-ci-cd-app'
        BUILD_ENV = 'staging'
    }

    // 4. Define the sequential workflow stages
    stages {
        stage('Checkout') {
            steps {
                echo "Checking out source code for ${APP_NAME}..."
                // checkout scm (Automatically pulls repo when using Pipeline from SCM)
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                // Example Maven build: sh 'mvn clean compile'
                // Example Node build:  sh 'npm install && npm run build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated unit tests...'
                // Example Maven test:  sh 'mvn test'
                // Example Node test:   sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${APP_NAME} to ${BUILD_ENV} environment..."
            }
        }
    }

    // 5. Post-build actions based on pipeline outcome
    post {
        always {
            echo 'Cleaning up workspace...'
        }
        success {
            echo 'Pipeline succeeded! Sending notification...'
        }
        failure {
            echo 'Pipeline failed! Alerting developers...'
        }
    }
}
```

### Creating a Pipeline Job from GitHub SCM
1. Commit the `Jenkinsfile` above to the root directory of your GitHub repository.
2. In Jenkins, click **New Item** $\rightarrow$ Enter a name $\rightarrow$ Select **Pipeline** $\rightarrow$ Click **OK**.
3. Scroll down to the **Pipeline** section:
   * **Definition:** Select **Pipeline script from SCM**.
   * **SCM:** Select **Git**.
   * **Repository URL:** Paste your GitHub repository URL.
   * **Branch Specifier:** `*/main`.
   * **Script Path:** `Jenkinsfile` (default).
4. Click **Save** and click **Build Now**.
5. View the **Stage View** on the job dashboard to inspect timing and logs for each individual stage (`Checkout` $\rightarrow$ `Build` $\rightarrow$ `Test` $\rightarrow$ `Deploy`).

---

## 10. End-to-End CI/CD Workflow Demonstration

Here is how all components fit together in a complete real-world CI/CD cycle demonstrated in the tutorial:

```text
[Developer]
     │
     ├─ 1. Writes code & updates Jenkinsfile
     ├─ 2. Commits & pushes to GitHub (`git push origin main`)
     ▼
[GitHub Repository]
     │
     ├─ 3. Fires Webhook POST to `http://<jenkins-url>/github-webhook/`
     ▼
[Jenkins Server]
     │
     ├─ 4. Clones latest repository commit into Workspace
     ├─ 5. Stage 1 (Build): Compiles source code & resolves dependencies
     ├─ 6. Stage 2 (Test): Executes unit/integration tests
     │       └─ ❌ If tests fail -> Stops pipeline, marks RED, notifies dev
     │       └─ ✅ If tests pass -> Continues to next stage
     ├─ 7. Stage 3 (Package): Bundles artifact (.jar / .zip / Docker image)
     └─ 8. Stage 4 (Deploy): Deploys artifact to target server/environment
```

---

## 11. Best Practices & Troubleshooting Cheat Sheet

### Best Practices for Beginners
1. **Keep Plugins Minimal:** Only install plugins you actively need. Unused plugins bloat memory, slow down startup, and introduce security vulnerabilities.
2. **Never Hardcode Secrets:** Never put passwords, API keys, or tokens inside a `Jenkinsfile` or shell script. Always store them in **Manage Jenkins $\rightarrow$ Credentials** and inject them using the `withCredentials` block.
3. **Discard Old Builds:** Enable build log rotation (`Discard old builds`) on every job so build artifacts and logs don't fill up your hard drive.
4. **Back Up `JENKINS_HOME`:** All jobs, plugins, user accounts, and configurations live inside the `JENKINS_HOME` directory (`/var/lib/jenkins` on Linux, `C:\Program Files\Jenkins` on Windows). Back up this folder regularly (or use the **ThinBackup** plugin).
5. **Prefer Declarative Pipelines over Freestyle Jobs:** Use `Jenkinsfile` for any real project so your CI/CD logic is version-controlled and reproducible.

### Common Troubleshooting Quick Fixes
* **Port `8080` Already in Use:**
  * *Linux:* Edit `/lib/systemd/system/jenkins.service` and change `Environment="JENKINS_PORT=8080"` to `8081`, then run `sudo systemctl daemon-reload && sudo systemctl restart jenkins`.
  * *Windows:* Edit `C:\Program Files\Jenkins\jenkins.xml`, change `--httpPort=8080` to `--httpPort=8081`, and restart the Jenkins service.
* **Permission Denied on Linux (`docker` or file paths):**
  * Add the `jenkins` user to the required group (e.g., `sudo usermod -aG docker jenkins`) and restart Jenkins (`sudo systemctl restart jenkins`).
* **GitHub Webhook Returns `403` or Timeout:**
  * Ensure your URL ends with `/github-webhook/`.
  * Confirm Jenkins is accessible externally (not just `localhost`) and firewall rules allow inbound traffic on port `8080`.