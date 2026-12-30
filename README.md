# AccuKnox – Solution Engineer Trainee Assignment

## Problem Statement 2: DVWA Deployment on Kubernetes

**Candidate:** Syed Umar  
**Role:** Solution Engineer Trainee  
**Organization:** AccuKnox  
**Platform:** Kubernetes (Minikube)

---

## 📌 Project Overview

This project demonstrates the deployment of **Damn Vulnerable Web Application (DVWA)** in a local Kubernetes environment using **Minikube**.

The objective is to deploy a deliberately vulnerable web application inside a Kubernetes cluster and demonstrate three common web application security vulnerabilities.

The deployment provides practical exposure to containerized application management, Kubernetes networking, and web application security testing.

### Demonstrated Security Vulnerabilities

1. SQL Injection (SQLi)
2. Command Injection
3. Reflected Cross-Site Scripting (XSS)

---

## 🛠️ Technologies and Tools

| Technology | Purpose                          |
| ---------- | -------------------------------- |
| Kubernetes | Container orchestration          |
| Minikube   | Local Kubernetes cluster         |
| Docker     | Container runtime                |
| DVWA       | Vulnerable web application       |
| kubectl    | Kubernetes cluster management    |
| KubeArmor  | Runtime security and enforcement |

---

## 📂 Repository Structure

```text
accuknox-dvwa-kubernetes/
│
├── dvwa-k8s.yaml
│
├── 01-sqli.png
├── 02-cmd-injection.png
├── 03-xss.png
│
└── README.md
```

### File Descriptions

| File                   | Description                                       |
| ---------------------- | ------------------------------------------------- |
| `dvwa-k8s.yaml`        | Kubernetes Deployment and Service configuration   |
| `01-sqli.png`          | SQL Injection demonstration screenshot            |
| `02-cmd-injection.png` | Command Injection demonstration screenshot        |
| `03-xss.png`           | Reflected XSS demonstration screenshot            |
| `README.md`            | Project documentation and deployment instructions |

---

## 🚀 Deployment and Configuration

### Prerequisites

Ensure the following tools are installed:

- Docker Desktop
- Minikube
- kubectl
- Git

### Step 1: Start Minikube

Start a local Kubernetes cluster using Docker as the driver.

```powershell
minikube start --driver=docker
```

### Step 2: Verify the Kubernetes Cluster

Check whether the Kubernetes node is running successfully.

```powershell
kubectl get nodes
```

### Step 3: Deploy DVWA

Apply the Kubernetes configuration file to create the DVWA Deployment and Service.

```powershell
kubectl apply -f dvwa-k8s.yaml
```

### Step 4: Verify Pod Deployment

Check the status of the deployed application.

```powershell
kubectl get pods
```

Ensure the DVWA pod reaches the `Running` state.

### Step 5: Verify the Kubernetes Service

```powershell
kubectl get services
```

### Step 6: Access DVWA

Forward the Kubernetes Service port to the local machine.

```powershell
kubectl port-forward svc/dvwa-service 8080:80
```

Open the following URL in your browser:

**http://localhost:8080**

---

## 🔐 DVWA Initial Configuration

After accessing the application, complete the following configuration steps:

1. Open the DVWA setup page.
2. Click **Create / Reset Database** to initialize the database.
3. Navigate to the login page.
4. Enter the default credentials:

   | Field    | Value      |
   | -------- | ---------- |
   | Username | `admin`    |
   | Password | `password` |

5. Navigate to **DVWA Security**.
6. Set the security level to **Low**.
7. Save the configuration.

The application is now ready for the vulnerability demonstrations.

---

# 🧪 Security Vulnerability Demonstrations

The following demonstrations illustrate three common vulnerabilities in web applications.

**Note:** All demonstrations are performed within the locally deployed DVWA environment for educational and security assessment purposes.

## 1. SQL Injection (SQLi)

<text color="secondary" weight="medium" size="xs">DEMONSTRATION 01</text>

### Overview

SQL Injection occurs when an application incorporates untrusted user input directly into SQL queries without proper validation or parameterization.

This can allow an attacker to manipulate database queries and access information beyond the intended application functionality.

### Test Payload

```sql
%' and 1=0 union select null, concat(user,':',password) from users #
```

### Security Impact

- Can expose sensitive database information.
- May reveal usernames and password hashes.
- Can compromise database confidentiality.
- Can potentially allow unauthorized database operations.

### Recommended Mitigation

- Use parameterized SQL queries.
- Implement server-side input validation.
- Apply least-privilege database permissions.
- Avoid exposing database errors to users.

### Demonstration Screenshot

![SQL Injection Demonstration](01-sqli.png)

---

## 2. Command Injection

<text color="secondary" weight="medium" size="xs">DEMONSTRATION 02</text>

### Overview

Command Injection occurs when an application passes untrusted user input to operating system commands without proper validation or sanitization.

An attacker may manipulate the input to execute additional commands within the application's execution environment.

### Test Payload

```bash
127.0.0.1 && whoami && id
```

### Security Impact

- Enables unauthorized operating system command execution.
- May expose information about the container environment.
- Can compromise application and container security.
- May provide opportunities for further exploitation.

In this demonstration, the commands execute within the DVWA container under its application runtime user, typically `www-data`.

### Recommended Mitigation

- Avoid executing shell commands using untrusted input.
- Use safe APIs instead of shell execution wherever possible.
- Validate and restrict user-supplied input.
- Apply container-level security restrictions.
- Use runtime security solutions such as **KubeArmor** to enforce policies against unauthorized process execution.

### Demonstration Screenshot

![Command Injection Demonstration](02-cmd-injection.png)

---

## 3. Reflected Cross-Site Scripting (XSS)

<text color="secondary" weight="medium" size="xs">DEMONSTRATION 03</text>

### Overview

Reflected Cross-Site Scripting occurs when an application accepts user input and returns it in an HTTP response without properly encoding the content.

This may allow injected JavaScript to execute in the browser of a user who interacts with the vulnerable application.

### Test Payload

```html
<script>
  alert("XSS Demo - AccuKnox");
</script>
```

### Security Impact

- Allows execution of unauthorized JavaScript in the victim's browser.
- May enable phishing and malicious content injection.
- Can expose sensitive information accessible to the application.
- Can potentially compromise user sessions depending on application protections.

### Recommended Mitigation

- Implement context-aware output encoding.
- Validate and sanitize untrusted input.
- Use Content Security Policy (CSP).
- Avoid inserting untrusted content directly into executable HTML or JavaScript contexts.

### Demonstration Screenshot

![Reflected XSS Demonstration](03-xss.png)

---

## 🛡️ Kubernetes and Runtime Security Considerations

Deploying vulnerable applications inside Kubernetes highlights the importance of securing both the application and its container environment.

Runtime security solutions such as **KubeArmor** can help protect workloads through policy-based enforcement.

### Potential Security Controls

| Security Control     | Purpose                                      |
| -------------------- | -------------------------------------------- |
| Process Restrictions | Restrict unauthorized process execution      |
| Network Policies     | Control communication between workloads      |
| Least Privilege      | Minimize container permissions               |
| Runtime Monitoring   | Identify suspicious container activity       |
| Security Policies    | Enforce workload-level security restrictions |

These controls help reduce the impact of vulnerabilities within containerized environments.

---

## 🧹 Cleanup

After completing the demonstrations, remove the deployed Kubernetes resources.

```powershell
kubectl delete -f dvwa-k8s.yaml
```

Stop the Minikube cluster:

```powershell
minikube stop
```

---

## 📚 Key Learnings

Through this assignment, I gained practical experience in:

- Deploying containerized applications using Kubernetes.
- Managing Kubernetes Deployments and Services.
- Configuring local application access using port forwarding.
- Understanding common web application vulnerabilities.
- Demonstrating SQL Injection, Command Injection, and Reflected XSS.
- Identifying security risks associated with vulnerable applications.
- Exploring container runtime security and Kubernetes workload protection.
- Understanding the importance of defense-in-depth security.

---

## ⚠️ Disclaimer

DVWA is intentionally designed to contain security vulnerabilities and is intended for educational and security testing purposes.

This deployment is restricted to a local Minikube environment.

Do not expose this application to public networks or deploy it in production environments.

All demonstrations were conducted in a controlled environment for learning and assessment purposes.

---

## 👨‍💻 Author

**Syed Umar**

Solution Engineer Trainee – Technical Assessment

GitHub: [TheSyedUmar](https://github.com/TheSyedUmar)

---

**Assignment Submission – AccuKnox**
