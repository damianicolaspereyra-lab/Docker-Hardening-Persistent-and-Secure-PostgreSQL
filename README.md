# Hardened PostgreSQL Deployment (Jedha Cybersecurity Project)
This repository documents the security hardening of a PostgreSQL container. The project ensures that the database is resilient against resource exhaustion, unauthorized privilege escalation, and data loss. This was completed as part of the Jedha Cybersecurity Course.

The 5-Step Hardening Process

### Step 1: Resource Constraints (DoS Protection)
To prevent a Denial of Service (DoS) attack from crashing the Kali host, we limit the container's hardware access.
```bash
# Configuration flags:
--memory="512m" 
--cpus="0.5"
```
Goal: Keep the host system stable even if the database is under heavy attack.

### Step 2: Data Persistence
Standard containers lose all data when they are removed. We use a volume to keep information safe.
```bash
# Volume mapping:(as per project requirements).
-v pg_data:/var/lib/postgresql 
```
### Step 3: Run as Non-Root (Least Privilege)
Security best practices dictate that services should never run as root

Setup: Verified the process runs under UID 999 (the postgres user).
```bash
# Verification command:
docker exec hardened_pg id postgres
```
Check: Run docker exec hardened_pg id postgres to confirm.

### Step 4: Security Options (No Privilege Escalation)
Prevents a compromised process from gaining higher permissions on the host system.

Setup: Added the no-new-privileges flag.
```bash
# Security flag:
--security-opt no-new-privileges
```
Goal: Blocks attackers from using SUID binaries to "break out" of the container.

### Step 5: Kernel Capabilities & Environment
Docker gives too many permissions by default. We stripped them down to the absolute minimum.

Setup: Dropped ALL capabilities and only added CHOWN, SETGID, SETUID, and DAC_OVERRIDE.
Secrets: Configured a strong password via environment variables instead of using defaults.
```bash
# Dropping all and adding only essentials:
--cap-drop ALL 
--cap-add CHOWN --cap-add SETGID --cap-add SETUID --cap-add DAC_OVERRIDE
```

Final Secure Deployment Command
Use this command in your Kali terminal to launch the final version:

```bash
docker run -d --name hardened_pg \
  --network pg_network --ip 172.18.0.10 \
  --memory="512m" --cpus="0.5" \
  --security-opt no-new-privileges \
  --cap-drop ALL \
  --cap-add CHOWN --cap-add SETGID --cap-add SETUID --cap-add DAC_OVERRIDE \
  -v pg_data:/var/lib/postgresql \
  -e POSTGRES_PASSWORD=PixelPunch_Secure_2026! \
  postgres:16
```
Audit & Verification
Confirm your security layers are active with:
```bash
docker inspect hardened_pg --format 'Security: {{.HostConfig.SecurityOpt}} | CapsDropped
```
---
**Project completed by:** Pereyra Damian  
**Course:** Jedha Cybersecurity Bootcamp  
**Lab:** PostgreSQL Container Hardening  
**Environment:** Kali Linux 
