
# Northbridge Digital Solutions
## Automated Website Delivery Challenge

**Student ID:** 202310644  
**Role:** Junior DevOps Engineer  
**Project:** Dockerized Website with CI and Manual Deployment

---

## 1. Project Overview

This project demonstrates an automated website delivery process for Northbridge Digital Solutions.

The website is built using Docker and Nginx, with GitHub Actions used for continuous integration and manual deployment preparation.

The website includes:
- Company name: Northbridge Digital Solutions
- Services section
- Contact information
- Release version marker (v1 and v2)

The final deployed website displays Release v2.

## 2. Repository Structure

```text
northbridge-cicd-202310644/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── site/
│   └── index.html
├── .gitignore
├── Dockerfile
├── compose.yaml
└── README.md
```

## 3. Technology Stack

- Kali Linux: Development and deployment control machine.
- Ubuntu Server 24.04.5 LTS: Deployment server.
- Git and GitHub: Version control and source management.
- GitHub Actions: CI automation and manual deployment preparation.
- Docker: Container image creation and execution.
- Docker Compose: Container management.
- Nginx Alpine: Web server.

## 4. Application Architecture

The project uses the following architecture:

1. Website source code is developed on Kali Linux.
2. Changes are pushed to the GitHub repository.
3. GitHub Actions validates the source and builds a Docker image.
4. Approved changes are merged into the main branch.
5. For the supervised LAN deployment, files are securely transferred from Kali to Ubuntu using SSH/SCP.
6. Docker Compose builds and runs the website on Ubuntu.
7. The website is verified using curl and a web browser.

### Network Information

| Component | Configuration |
|---|---|
| Development machine | Kali Linux |
| Deployment server | Ubuntu Server |
| Server IP | 192.168.136.130 |
| Application port | 8083 |
| Container port | 80 |
| Web server | Nginx |

The website is accessible on the local training network at:

http://192.168.136.130:8083

## 5. Docker Configuration

### Dockerfile

The Dockerfile uses the official Nginx Alpine image and copies the website files into the Nginx web directory.

### Docker Compose

The Compose configuration:
- Builds the image from the project Dockerfile.
- Maps host port 8083 to container port 80.
- Uses the restart policy `unless-stopped`.

## 6. Continuous Integration (CI)

The CI workflow is defined in:

`.github/workflows/ci.yml`

### Triggers

- Pull requests targeting main.
- Pushes to main.

### Validation Steps

The workflow:
1. Checks out the repository.
2. Verifies that required website and Docker files exist.
3. Checks for the company name.
4. Checks for Services and Contact sections.
5. Validates the release marker format.
6. Builds the Docker image.

### CI Testing

An intentional validation failure was introduced by temporarily changing the expected Services text.

The CI workflow correctly failed.

The validation condition was then restored, committed, and pushed.

A subsequent CI run completed successfully.

## 7. Manual Deployment Workflow

The manual workflow is defined in:

`.github/workflows/deploy.yml`

### Configuration

- Trigger: `workflow_dispatch`
- Branch restriction: main only
- GitHub Environment: `northbridge-production`
- Repository permission: `contents: read`

### Workflow Steps

1. Checks out the main branch.
2. Validates the required deployment files.
3. Verifies the Northbridge company name.
4. Verifies Release v2.
5. Builds a Docker image.

The workflow was manually triggered from GitHub Actions and completed successfully.

**Deployment boundary:** This workflow prepares and validates the deployment image on a GitHub-hosted runner. It does not establish an SSH connection to the Ubuntu server or deploy to it directly.

## 8. LAN Deployment Procedure

The Ubuntu server uses a private network address (192.168.136.130).

GitHub-hosted runners cannot directly reach this private training network.

To avoid exposing the server to the public internet, a supervised LAN-only deployment procedure was used.

### Secure File Transfer

Files were transferred from Kali to Ubuntu using SCP over SSH:

- Dockerfile
- compose.yaml
- site/

A dedicated Ed25519 SSH key was generated for the deployment connection.

The public key was added to the Ubuntu deployer's authorized_keys file.

The private key was kept on Kali and was not committed to GitHub.

### Deployment Commands

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
```

### Deployment Verification

The application was verified using:

```bash
curl http://localhost:8083
```

The response confirmed:
- Northbridge Digital Solutions
- Services section
- Contact section
- Release: v2

The website was also opened successfully in a browser using:

http://192.168.136.130:8083

## 9. Security Considerations

The project follows these security practices:

- SSH key-based authentication for LAN deployment.
- No GitHub repository credentials are stored on the Ubuntu server; deployment files are transferred from Kali using SCP.
- A dedicated deployment SSH key.
- Private SSH keys are not committed to the repository.
- GitHub Actions uses read-only repository permissions.
- The deployment workflow is restricted to main.
- The GitHub Environment is named `northbridge-production`.
- The Ubuntu server remains on the private training network.
- No public SSH exposure or firewall weakening was used.
- Existing training containers were preserved.

### Trust Boundaries

**GitHub Actions Runner:**
Validates the source and builds the deployment image. It does not directly access the private Ubuntu server.

**Kali Linux:**
Acts as the supervised deployment controller and transfers approved files over SSH.

**Ubuntu Server:**
Runs Docker Compose and hosts the Nginx website.

**GitHub Repository:**
Stores the source code and workflow definitions.

## 10. Incident Report

### Incident: Intentional CI Validation Failure

**Description:**

During CI testing, the Services validation condition was temporarily changed to an incorrect expected value.

**Impact:**

The CI workflow failed as expected because the website validation condition was not satisfied.

**Resolution:**

The incorrect validation string was restored to the correct value.

A new commit was created and pushed to GitHub.

**Result:**

The subsequent CI run completed successfully.

**Lesson Learned:**

Automated validation helps detect incorrect website changes before they are merged into the main branch.

## 11. Final Deployment Status

The final website release was successfully deployed to the Ubuntu training server.

- [x] Website created.
- [x] Docker image built.
- [x] Docker Compose configuration validated.
- [x] CI workflow tested successfully.
- [x] Intentional CI failure demonstrated.
- [x] CI failure corrected.
- [x] Pull request merged into main.
- [x] Manual deployment workflow executed successfully.
- [x] GitHub Environment configured.
- [x] SSH key-based LAN connection verified.
- [x] Docker container running.
- [x] Release v2 verified using curl.
- [x] Website verified in browser.

**Final Release: v2**

**Deployment Server:** Ubuntu Server 24.04.5 LTS  
**Web Server:** Nginx  
**Deployment Port:** 8083

