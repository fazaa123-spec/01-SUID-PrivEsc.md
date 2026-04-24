# 1. SUID Binary Privilege Escalation on RHEL

### **MITRE ATT&CK Mapping**
T1548.001 - Abuse Elevation Control Mechanism: Setuid and Setgid

### **🔴 Red Team - Exploitation Steps**

**1. Find SUID binaries**
```bash
find / -perm -u=s -type f 2>/dev/null
