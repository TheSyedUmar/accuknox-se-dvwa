# AccuKnox – Solution Engineer Trainee Technical Assessment

\<p align="center">
&#x20; \<strong>Technical Assessment Submission\</strong>\<br>
&#x20; Kubernetes Security | Runtime Protection | Vulnerability Demonstration
\</p>

**Candidate:** Syed Umar
**Position:** Solution Engineer Trainee
**Organization:** AccuKnox
**GitHub:** [TheSyedUmar](https://github.com/TheSyedUmar)

---

## 📌 Project Overview

This repository contains my complete submission for the **AccuKnox Solution Engineer Trainee Technical Assessment**, covering both assigned problem statements.

The assessment focuses on understanding Kubernetes security, container runtime protection, common cloud-native attack vectors, and practical vulnerability demonstrations using a locally deployed Kubernetes environment.

The submission is divided into two sections:

- **Problem Statement 1:** Presentation on Kubernetes Security Attack Vectors and a comparison of Falco and KubeArmor.
- **Problem Statement 2:** Deployment of Damn Vulnerable Web Application (DVWA) on Minikube and demonstration of three common web application vulnerabilities.

---

## 📂 Repository Structure

```text
accuknox-se-dvwa/
│
├── README.md
│
├── dvwa-k8s.yaml
│
├── 01-sqli.png
├── 02-cmd-injection.png
└── 03-xss.png
```

### File Descriptions

| File                   | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| `README.md`            | Complete technical assessment documentation              |
| `dvwa-k8s.yaml`        | Kubernetes Deployment and Service configuration for DVWA |
| `01-sqli.png`          | SQL Injection demonstration screenshot                   |
| `02-cmd-injection.png` | Command Injection demonstration screenshot               |
| `03-xss.png`           | Reflected XSS demonstration screenshot                   |

---

# Problem Statement 1 – Presentation Topics

**Duration:** 10 Minutes
**Presentation Format:** Two topics, approximately 5 minutes each.

## Topic 1: Top 5 Kubernetes Security Attack Vectors

Kubernetes provides powerful container orchestration capabilities, but improper configurations and security weaknesses can expose clusters to various attacks.

The following are five major Kubernetes security attack vectors.

### 1. Exposed API Server and Weak RBAC

**Description:** Kubernetes API Server is the central management interface for a cluster. Weak authentication or overly permissive Role-Based Access Control (RBAC) configurations can allow unauthorized users to access sensitive cluster resources.

**Potential Impact:**

- Unauthorized cluster access.
- Privilege escalation.
- Deployment of malicious workloads.
- Exposure of sensitive resources.

**Mitigation:** Enforce strong authentication, least-privilege RBAC policies, and restricted API Server access.

### 2. Container Escapes and Privileged Pods

**Description:** Containers running with root privileges, privileged mode, or excessive Linux capabilities can increase the risk of container breakout and host compromise.

**Potential Impact:**

- Unauthorized host access.
- Container isolation bypass.
- Access to sensitive host resources.

**Mitigation:** Avoid privileged containers, use non-root users, and apply appropriate security contexts and Linux capabilities restrictions.

### 3. Misconfigured Secrets and ConfigMaps

**Description:** Improperly managed Kubernetes Secrets and ConfigMaps can expose credentials, API tokens, and other sensitive application information.

**Potential Impact:**

- Credential theft.
- Unauthorized access to services.
- Exposure of confidential application data.

**Mitigation:** Apply RBAC restrictions, encryption at rest, secure secret management, and avoid hardcoding credentials in source code.

### 4. Insecure Pod-to-Pod Networking

**Description:** Kubernetes workloads may communicate across the cluster without sufficient network restrictions. This can increase the risk of lateral movement following an initial compromise.

**Potential Impact:**

- Unauthorized internal communication.
- Lateral movement between workloads.
- Access to restricted services.

**Mitigation:** Implement Kubernetes NetworkPolicies and follow a zero-trust networking approach.

### 5. Vulnerable and Untrusted Container Images

**Description:** Using outdated, vulnerable, or unverified container images can introduce known security weaknesses and malicious components into Kubernetes workloads.

**Potential Impact:**

- Exploitation of known CVEs.
- Malware introduction.
- Compromise of application workloads.

**Mitigation:** Use trusted image registries, scan images for vulnerabilities, maintain updated base images, and enforce image verification policies.

### Summary: Kubernetes Security Attack Vectors

| Attack Vector                    | Primary Security Risk        | Recommended Protection                    |
| -------------------------------- | ---------------------------- | ----------------------------------------- |
| Exposed API Server and Weak RBAC | Unauthorized cluster access  | Strong authentication and RBAC            |
| Container Escapes                | Host compromise              | Container isolation and security contexts |
| Misconfigured Secrets            | Credential exposure          | Encryption and access restrictions        |
| Insecure Pod Networking          | Lateral movement             | NetworkPolicies                           |
| Vulnerable Container Images      | Malware and CVE exploitation | Image scanning and verification           |

---

## Topic 2: Difference Between Falco and KubeArmor

Falco and KubeArmor are cloud-native runtime security solutions that help protect containerized workloads. However, they have different primary responsibilities.

### What is Falco?

**Falco** is an open-source cloud-native runtime security tool designed to detect suspicious activity within containers, Kubernetes workloads, and Linux systems.

It monitors system activity, including system calls, and generates security alerts when predefined rules are triggered.

### What is KubeArmor?

**KubeArmor** is an open-source Kubernetes-native runtime security enforcement system designed to protect containerized workloads through policy-based controls.

It helps restrict unauthorized process execution, file access, and network activity using supported Linux security mechanisms.

### Falco vs. KubeArmor

| Feature         | Falco                             | KubeArmor                             |
| --------------- | --------------------------------- | ------------------------------------- |
| Primary Role    | Runtime threat detection          | Runtime security enforcement          |
| Main Purpose    | Identify suspicious activities    | Restrict unauthorized activities      |
| Mechanism       | System call monitoring            | Linux security mechanisms             |
| Technologies    | eBPF, kernel module               | AppArmor, SELinux, BPF-LSM            |
| Security Action | Generates alerts                  | Enforces security policies            |
| Focus           | Visibility and detection          | Prevention and protection             |
| Use Case        | Detect suspicious shell execution | Restrict unauthorized shell execution |

### Can Falco and KubeArmor Work Together?

Yes. Both tools can complement each other in a Kubernetes security architecture.

- **Falco:** Detects suspicious runtime behavior and generates alerts for investigation.
- **KubeArmor:** Enforces security policies to prevent unauthorized actions within workloads.

Together, they support a defense-in-depth security strategy by combining runtime visibility with policy-based protection.

---

# Problem Statement 2 – Kubernetes Deployment and DVWA Attack Demonstrations

## Project Overview

This section demonstrates the deployment of **Damn Vulnerable Web Application (DVWA)** inside a local Kubernetes cluster using Minikube and Docker Desktop.

DVWA is an intentionally vulnerable web application designed for security education and authorized vulnerability testing.

The objective is to understand how common web application vulnerabilities operate and identify the security controls required to mitigate them.

### Demonstrated Vulnerabilities

1. SQL Injection (SQLi)
2. Command Injection
3. Reflected Cross-Site Scripting (XSS)

---

## 🛠️ Tools and Technologies

| Tool / Technology | Version / Purpose                |
| ----------------- | -------------------------------- |
| Docker Desktop    | v4.86.0                          |
| Docker Engine     | v29.7.2                          |
| Minikube          | v1.37.0                          |
| Kubernetes        | Local cluster environment        |
| kubectl           | Kubernetes CLI                   |
| DVWA              | `vulnerables/web-dvwa:latest`    |
| PowerShell        | Deployment and command execution |

---

## 🚀 Deployment and Setup

### Prerequisites

Ensure the following tools are installed and configured:

- Docker Desktop
- Minikube
- kubectl
- PowerShell
- Git

### Step 1: Start the Minikube Cluster

Start a local Kubernetes cluster using Docker as the container driver.

```powershell
minikube start --driver=docker
```

### Step 2: Verify Cluster Status

Check whether the Kubernetes node is running.

```powershell
kubectl get nodes
```

### Step 3: Deploy DVWA

Apply the Kubernetes configuration file.

```powershell
kubectl apply -f dvwa-k8s.yaml
```

This creates the DVWA Deployment and Service resources.

### Step 4: Verify Pod Status

Check whether the DVWA container has been deployed successfully.

```powershell
kubectl get pods
```

Wait until the pod reaches the `Running` state.

### Step 5: Verify Kubernetes Service

```powershell
kubectl get services
```

### Step 6: Access the DVWA Application

Forward the Kubernetes Service port to the local machine.

```powershell
kubectl port-forward svc/dvwa-service 8080:80
```

Open the following address in your browser:

[**http://localhost:8080**](http://localhost:8080)

Keep the PowerShell port-forwarding process running while accessing the application.

---

## 🔐 DVWA Initial Configuration

After opening the DVWA application, complete the following steps:

1. Navigate to the DVWA setup page.
2. Select **Create / Reset Database**.
3. Open the login page.
4. Use the default credentials:

| Field    | Credentials |
| -------- | ----------- |
| Username | `admin`     |
| Password | `password`  |

5. Navigate to **DVWA Security**.
6. Set the security level to **Low**.
7. Save the configuration.

The DVWA environment is now ready for the security demonstrations.

---

# 🧪 Attack Surface Demonstrations

The following demonstrations showcase three common web application security vulnerabilities in the locally deployed DVWA environment.

## 1. SQL Injection (SQLi)

\<sub>Demonstration 01 – Database Security\</sub>

### Description

SQL Injection is a web application vulnerability that occurs when user-controlled input is incorporated into SQL queries without proper validation or parameterization.

An attacker can manipulate database queries to access information that should not be publicly available.

### Test Payload

```sql
%' and 1=0 union select null, concat(user,':',password) from users #
```

### Security Impact

- Unauthorized database information disclosure.
- Exposure of usernames and password hashes.
- Compromise of database confidentiality.
- Potential manipulation of database operations.

### Root Cause

The vulnerability occurs because user input is incorporated into SQL statements without appropriate parameterized query handling.

### Recommended Mitigation

- Implement parameterized SQL queries.
- Validate user input on the server side.
- Apply least-privilege database permissions.
- Avoid exposing detailed database errors.

### Demonstration Screenshot



---

## 2. Command Injection

\<sub>Demonstration 02 – Operating System Security\</sub>

### Description

Command Injection occurs when an application passes untrusted user input to operating system commands without appropriate validation or restrictions.

This may allow an attacker to execute additional operating system commands within the application's execution environment.

### Test Payload

```bash
127.0.0.1 && whoami && id
```

### Security Impact

- Unauthorized operating system command execution.
- Exposure of container runtime information.
- Potential compromise of the application environment.
- Increased risk of container-level security violations.

### Root Cause

The vulnerability results from unsafe handling of user input when executing operating system commands.

### Recommended Mitigation

- Avoid shell execution with untrusted input.
- Use safe system APIs where possible.
- Validate and restrict user-controlled parameters.
- Run containers with minimum privileges.
- Implement runtime security policies.

**KubeArmor Relevance:** KubeArmor can enforce workload-level security policies to restrict unauthorized process execution and reduce the risk of malicious command execution inside containers.

### Demonstration Screenshot



---

## 3. Reflected Cross-Site Scripting (XSS)

\<sub>Demonstration 03 – Browser Security\</sub>

### Description

Reflected Cross-Site Scripting is a vulnerability that occurs when an application reflects untrusted user input into an HTTP response without proper output encoding.

This may allow injected JavaScript to execute in a user's browser when the vulnerable input is processed.

### Test Payload

```html
<script>alert('XSS Demo - AccuKnox')</script>
```

### Security Impact

- Unauthorized JavaScript execution in the browser.
- Potential phishing and malicious content injection.
- Exposure of information accessible to the affected browser context.
- Potential session compromise depending on application protections.

### Root Cause

The vulnerability occurs due to insufficient output encoding and improper handling of untrusted input.

### Recommended Mitigation

- Implement context-aware output encoding.
- Validate and sanitize untrusted input.
- Apply Content Security Policy (CSP).
- Avoid inserting untrusted content directly into executable HTML or JavaScript contexts.

### Demonstration Screenshot



---

## 🛡️ Kubernetes Runtime Security Considerations

The DVWA demonstrations highlight how application-level vulnerabilities can affect containerized workloads.

In a Kubernetes environment, application security should be supported by container-level and cluster-level protection mechanisms.

### Recommended Security Controls

| Security Control   | Description                                      |
| ------------------ | ------------------------------------------------ |
| KubeArmor          | Enforces runtime security policies for workloads |
| Falco              | Detects suspicious runtime activity              |
| RBAC               | Restricts access to Kubernetes resources         |
| NetworkPolicies    | Controls pod-to-pod network communication        |
| Image Scanning     | Identifies vulnerabilities in container images   |
| Security Contexts  | Restricts container privileges and capabilities  |
| Secrets Management | Protects credentials and sensitive configuration |

These controls support a defense-in-depth approach to securing Kubernetes environments.

---

## 🧹 Cleanup and Resource Removal

After completing the demonstrations, remove the Kubernetes resources created for DVWA.

### Delete the Deployment and Service

```powershell
kubectl delete -f dvwa-k8s.yaml
```

### Stop Minikube

```powershell
minikube stop
```

This stops the local Kubernetes cluster and releases its running resources.

---

## 📚 Key Learnings and Outcomes

Through this technical assessment, I explored and gained practical experience in the following areas:

- Understanding common Kubernetes security attack vectors.
- Comparing runtime security detection and enforcement solutions.
- Understanding the security capabilities of Falco and KubeArmor.
- Deploying containerized applications using Kubernetes.
- Creating and managing Kubernetes Deployments and Services.
- Configuring application access using port forwarding.
- Understanding SQL Injection, Command Injection, and Reflected XSS.
- Identifying application-level security weaknesses.
- Exploring container runtime protection and workload security.
- Understanding the importance of defense-in-depth in cloud-native environments.

---

## ⚠️ Security Disclaimer

DVWA is intentionally designed with security vulnerabilities for educational and authorized security testing purposes.

This project was deployed in a local Minikube environment for technical assessment and learning.

The vulnerable application should not be exposed to public networks or deployed in production environments.

All demonstrations are intended strictly for controlled and authorized testing environments.

---

## 👨‍💻 Author

**Syed Umar**

Solution Engineer Trainee – Technical Assessment

**GitHub:** [github.com/TheSyedUmar](https://github.com/TheSyedUmar)

---

\<p align="center">   \<strong>AccuKnox Technical Assessment Submission\</strong>\<br>   Kubernetes Security | Cloud-Native Security | Runtime Protection \</p>
