
---

### **Elastic IP Setup**

```markdown
# Elastic IP Setup for Consistent URL

## Issue: IP Address Changes on Reboot
Whenever you stop or reboot your EC2 instance, the public IP address changes, which can cause the website URL to change.

## Solution: Elastic IP
To ensure a constant public IP address, use **Elastic IP**.

### Steps:
1. Go to the **Elastic IP** section in the EC2 Dashboard.
2. Allocate a new Elastic IP address.
3. Associate it with your EC2 instance.

### Fees:
- Elastic IPs are free while they are associated with a running instance. Charges apply if the Elastic IP is not in use.
