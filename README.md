# AccuKnox – Solution Engineer Trainee Technical Assessment

**Technical Assessment Submission | Kubernetes Security & Container Runtime Protection**

**Candidate:** Syed Umar  
**Position:** Solution Engineer Trainee  
**Organization:** AccuKnox  
**GitHub:** [TheSyedUmar](https://github.com/TheSyedUmar)

---

## 📌 Project Overview

This repository contains my technical assessment submission for the **AccuKnox Solution Engineer Trainee** position, covering two problem statements.

The assessment focuses on Kubernetes security fundamentals, container runtime protection, and practical vulnerability demonstrations using a locally deployed Kubernetes environment.

### Assessment Components

| Problem Statement | Description |
|---|---|
| Problem Statement 1 | Presentation on Kubernetes Security Attack Vectors and Falco vs. KubeArmor |
| Problem Statement 2 | Local Kubernetes deployment using Minikube and DVWA vulnerability demonstrations |

---

## 📂 Repository Structure

```text
accuknox-se-dvwa/
│
├── README.md
│
├── dvwa-k8s.yaml
│
├── Screenshot 2026-12-30 142213.png
├── Screenshot 2026-12-30 142454.png
│
├── 01-sqli.png
├── 02-cmd-injection.png
└── 03-xss.png
```

### File Descriptions

| File | Description |
|---|---|
| `README.md` | Project documentation and assessment details |
| `dvwa-k8s.yaml` | Kubernetes Deployment and Service configuration for DVWA |
| `Screenshot 2026-12-30 142213.png` | Kubernetes deployment evidence |
| `Screenshot 2026-12-30 142454.png` | DVWA setup evidence |
| `01-sqli.png` | SQL Injection demonstration |
| `02-cmd-injection.png` | Command Injection demonstration |
| `03-xss.png` | Reflected Cross-Site Scripting demonstration |

---

# Problem Statement 1 – Technical Presentation

**Duration:** 10 Minutes  
**Topics:** 2  
**Presentation Structure:** 5 minutes per topic

This section covers two important areas of Kubernetes and container security, focusing on common attack vectors and runtime security solutions.

## Topic 1: Top 5 Kubernetes Security Attack Vectors

Kubernetes provides powerful container orchestration capabilities, but misconfigurations and security weaknesses can expose clusters to different types of attacks.

The following are five important Kubernetes security attack vectors.

### 1. Exposed API Server and Weak RBAC

**Description:**

The Kubernetes API Server is the central management interface of a cluster. Weak authentication mechanisms and overly permissive Role-Based Access Control (RBAC) configurations can allow unauthorized users to access or control cluster resources.

**Potential Impact:**
- Unauthorized cluster access.
- Privilege escalation.
- Modification or deletion of workloads.
- Compromise of sensitive cluster resources.

**Recommended Mitigation:**
- Enforce strong authentication.
- Apply the principle of least privilege.
- Regularly audit RBAC permissions.
- Restrict API Server access.

### 2. Container Escapes and Privileged Pods

**Description:**

Running containers with root privileges, privileged mode, or excessive Linux capabilities can increase the risk of container escape and host-level compromise.

**Potential Impact:**
- Unauthorized host access.
- Access to sensitive host resources.
- Privilege escalation.
- Compromise of other workloads.

**Recommended Mitigation:**
- Avoid privileged containers.
- Run containers as non-root users.
- Drop unnecessary Linux capabilities.
- Apply appropriate Pod Security Standards.

### 3. Misconfigured Secrets and ConfigMaps

**Description:**

Kubernetes Secrets and ConfigMaps may contain sensitive application configuration. Improper access controls, exposed credentials, and hardcoded secrets can result in information disclosure.

**Potential Impact:**
- Exposure of database credentials.
- Unauthorized access to applications.
- Leakage of API keys and tokens.

**Recommended Mitigation:**
- Restrict access using RBAC.
- Enable encryption at rest for Secrets.
- Avoid hardcoding credentials in source code.
- Use dedicated secrets management solutions.

### 4. Insecure Pod-to-Pod Networking

**Description:**

Kubernetes workloads can communicate across the cluster. Without appropriate network restrictions, compromised pods may communicate with other workloads unnecessarily.

**Potential Impact:**
- Lateral movement within the cluster.
- Unauthorized service communication.
- Increased attack surface.

**Recommended Mitigation:**
- Implement Kubernetes NetworkPolicies.
- Restrict unnecessary inbound and outbound traffic.
- Apply network segmentation.
- Monitor suspicious network activity.

### 5. Vulnerable and Untrusted Container Images

**Description:**

Using outdated, unverified, or vulnerable container images can introduce known security weaknesses and malicious components into Kubernetes workloads.

**Potential Impact:**
- Exploitation of known CVEs.
- Introduction of malicious software.
- Compromise of application workloads.

**Recommended Mitigation:**
- Scan images for vulnerabilities.
- Use trusted container registries.
- Prefer minimal and updated base images.
- Implement image signing and verification.
- Regularly update container dependencies.

---

## Topic 2: Difference Between Falco and KubeArmor

Falco and KubeArmor are container security solutions designed to improve Kubernetes workload security through runtime visibility and protection.

Although both contribute to runtime security, their primary approaches are different.

### Falco vs. KubeArmor

| Feature | Falco | KubeArmor |
|---|---|---|
| Primary Role | Runtime threat detection and alerting | Runtime security policy enforcement |
| Mechanism | Monitors system events and syscalls using eBPF or kernel module drivers | Uses Linux Security Modules and supported enforcement mechanisms |
| Security Approach | Detects suspicious runtime behavior | Enforces security policies to restrict unauthorized activity |
| Process Monitoring | Detects suspicious process execution | Can restrict unauthorized process execution |
| File Protection | Detects suspicious file activity | Enforces file access restrictions |
| Network Security | Detects suspicious network-related activity | Supports network security policy enforcement |
| Response | Generates alerts for detected threats | Can block policy-violating activities where enforcement is supported |

### Key Differences

**Falco – Runtime Detection**

- Monitors system activity inside the environment.
- Detects suspicious processes and system calls.
- Generates security alerts.
- Helps security teams investigate potential threats.

**KubeArmor – Runtime Enforcement**

- Applies security policies to workloads.
- Restricts unauthorized process execution.
- Controls access to sensitive files and resources.
- Helps prevent policy-violating activities.

### Why Use Both Together?

Falco and KubeArmor can complement each other in a Kubernetes security architecture.

- **Falco:** Provides runtime visibility, threat detection, and security alerts.
- **KubeArmor:** Provides policy-based runtime protection and enforcement.

Using both can improve security visibility and reduce the risk of unauthorized activities within containerized environments.

---

# Problem Statement 2 – Kubernetes Deployment and DVWA Security Demonstration

## Project Overview

This section demonstrates the deployment of **Damn Vulnerable Web Application (DVWA)** inside a local Kubernetes cluster using Minikube and Docker Desktop.

DVWA is an intentionally vulnerable web application designed for learning and demonstrating common web application security vulnerabilities.

The deployment demonstrates three attack surfaces:

1. SQL Injection (SQLi)
2. Command Injection
3. Reflected Cross-Site Scripting (XSS)

The application is deployed locally to provide a controlled environment for security testing.

## 🛠️ Technologies and Tools

| Technology | Version / Purpose |
|---|---|
| Docker Desktop | v4.86.0 |
| Docker Engine | v29.7.2 |
| Minikube | v1.37.0 |
| Kubernetes | Local cluster orchestration |
| kubectl | Kubernetes CLI |
| DVWA | `vulnerables/web-dvwa:latest` |
| YAML | Kubernetes resource configuration |
| KubeArmor | Runtime security enforcement concept |

---

## 📋 Prerequisites

Before starting the deployment, ensure the following tools are installed and configured:

- Docker Desktop
- Minikube
- kubectl
- Git
- Windows PowerShell

Ensure Docker Desktop is running before starting Minikube.

---

## 🚀 Setup and Deployment

The following steps demonstrate how DVWA is deployed and accessed through a local Kubernetes cluster.

### Step 1: Start the Minikube Cluster

Start Minikube using Docker as the container driver.

```powershell
minikube start --driver=docker
```

### Step 2: Verify the Kubernetes Node

Check whether the Kubernetes node is running successfully.

```powershell
kubectl get nodes
```

### Step 3: Deploy DVWA

Apply the Kubernetes configuration file.

```powershell
kubectl apply -f dvwa-k8s.yaml
```

This creates the Kubernetes resources defined in the manifest, including the DVWA Deployment and Service.

### Step 4: Verify Pod Status

Check whether the DVWA pod has been created successfully.

```powershell
kubectl get pods
```

The pod should reach the `Running` state before accessing the application.

### Step 5: Verify the Service

```powershell
kubectl get services
```

Confirm that the DVWA service is available.

### Step 6: Access DVWA Using Port Forwarding

Forward the Kubernetes Service port to the local machine.

```powershell
kubectl port-forward svc/dvwa-service 8080:80
```

Open the application in your browser:

**http://localhost:8080**

Keep the PowerShell port-forwarding session running while accessing DVWA.

---

## 🔐 DVWA Initial Configuration

After accessing the application, complete the following configuration steps.

1. Navigate to the DVWA setup page.
2. Click **Create / Reset Database**.
3. Navigate to the login page.
4. Enter the default credentials.

| Field | Credentials |
|---|---|
| Username | `admin` |
| Password | `password` |

5. Navigate to the **DVWA Security** section.
6. Set the security level to **Low**.
7. Save the configuration.

The DVWA application is now ready for the vulnerability demonstrations.

---

## 📸 Deployment Evidence

The following screenshots document the Kubernetes and DVWA deployment process.

**Kubernetes Deployment Evidence**

![Kubernetes Deployment](Screenshot%202026-12-30%20142213.png)

**DVWA Setup Evidence**

![DVWA Setup](Screenshot%202026-12-30%20142454.png)

---

# 🧪 Attack Surface Demonstrations

Three common web application vulnerabilities were demonstrated using the locally deployed DVWA application.

## 1. SQL Injection (SQLi)

**Attack Category:** Database Security

### Description

SQL Injection is a web application vulnerability that occurs when untrusted user input is incorporated into SQL queries without proper validation or parameterization.

An attacker can manipulate database queries to retrieve or modify information without authorization.

### Demonstration Payload

```sql
%' and 1=0 union select null, concat(user,':',password) from users #
```

### Observed Impact

- Exposes usernames stored in the database.
- Can reveal password hashes.
- Compromises database confidentiality.
- Demonstrates the risks of dynamically constructed SQL queries.

### Recommended Security Measures

- Use parameterized SQL queries.
- Validate and sanitize user input.
- Apply least-privilege database permissions.
- Avoid exposing sensitive database information.

### Demonstration Screenshot

![SQL Injection Demonstration](01-sqli.png)

---

## 2. Command Injection

**Attack Category:** Operating System Security

### Description

Command Injection occurs when an application passes untrusted user input to operating system commands without proper validation.

This vulnerability can allow an attacker to execute additional commands within the application's execution environment.

### Demonstration Payload

```bash
127.0.0.1 && whoami && id
```

### Observed Impact

- Executes additional operating system commands.
- Reveals information about the container execution environment.
- Demonstrates the risks of unsafe shell command execution.
- Can potentially expose the application container to further compromise.

In this demonstration, command execution takes place inside the DVWA Kubernetes pod under the application runtime user, typically `www-data`.

### Runtime Security Consideration

Solutions such as **KubeArmor** can help restrict unauthorized process execution through workload-level security policies.

For example, security policies can be configured to prevent unexpected shell execution inside containers.

### Recommended Security Measures

- Avoid executing shell commands using untrusted input.
- Use safer application APIs instead of shell execution.
- Validate all user-supplied input.
- Apply least-privilege container configurations.
- Enforce runtime security policies.

### Demonstration Screenshot

![Command Injection Demonstration](02-cmd-injection.png)

---

## 3. Reflected Cross-Site Scripting (XSS)

**Attack Category:** Client-Side Security

### Description

Reflected Cross-Site Scripting occurs when an application includes untrusted user input in an HTTP response without proper output encoding.

This can allow injected JavaScript to execute in the browser of a user interacting with the vulnerable application.

### Demonstration Payload

```html
<script>alert('XSS Demo - AccuKnox')</script>
```

### Observed Impact

- Executes injected JavaScript in the browser.
- Demonstrates the risks of improper output encoding.
- Can enable malicious content injection.
- May expose sensitive information accessible to the affected application.

### Recommended Security Measures

- Implement context-aware output encoding.
- Validate and sanitize untrusted input.
- Apply Content Security Policy (CSP).
- Avoid directly inserting untrusted input into executable HTML or JavaScript contexts.

### Demonstration Screenshot

![Reflected XSS Demonstration](03-xss.png)

---

# 🛡️ Kubernetes Runtime Security Considerations

Deploying DVWA in Kubernetes demonstrates why application-level security must be supported by container and cluster-level protection.

Runtime security solutions such as KubeArmor can help enforce security policies within Kubernetes workloads.

### Important Security Controls

| Security Control | Purpose |
|---|---|
| Process Restrictions | Prevent unauthorized process execution |
| File Access Restrictions | Protect sensitive container files |
| Network Policies | Restrict unnecessary pod communication |
| Least Privilege | Reduce container permissions |
| Runtime Monitoring | Identify suspicious workload activity |
| Image Scanning | Identify vulnerable container images |

These controls contribute to a defense-in-depth security approach by protecting applications at multiple layers.

---

## 🧹 Cleanup

After completing the demonstrations, remove the deployed Kubernetes resources.

### Delete DVWA Resources

```powershell
kubectl delete -f dvwa-k8s.yaml
```

### Stop Minikube

```powershell
minikube stop
```

---

## 📚 Key Learnings

This assessment provided practical exposure to the following areas:

- Understanding common Kubernetes security attack vectors.
- Comparing Falco and KubeArmor runtime security capabilities.
- Deploying containerized applications using Kubernetes.
- Managing Kubernetes Deployments and Services.
- Configuring application access using port forwarding.
- Understanding SQL Injection, Command Injection, and Reflected XSS.
- Identifying application-level security weaknesses.
- Understanding container runtime security and workload protection.
- Exploring the importance of security policies in Kubernetes environments.

---

## ⚠️ Security Disclaimer

DVWA is an intentionally vulnerable application designed exclusively for educational and security testing purposes.

This project was performed in a controlled local Minikube environment.

The application should never be exposed to public networks or deployed in production environments.

All vulnerability demonstrations are intended for authorized testing and educational purposes only.

---

## 👨‍💻 Author

**Syed Umar**

Solution Engineer Trainee – Technical Assessment

**GitHub:** [github.com/TheSyedUmar](https://github.com/TheSyedUmar)

---

<sub>Technical Assessment Submission | AccuKnox | December 2026</sub>
