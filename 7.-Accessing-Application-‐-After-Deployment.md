# Elastic IP Setup for Consistent URL

## Issue: IP Address Changes on Reboot
Whenever you stop or reboot your EC2 instance, the public IP address assigned to that instance changes. This can cause issues, especially if you have shared the URL with users or integrated it into applications. Changing the IP address means that users may not be able to access your application, leading to confusion and downtime.

## Solution: Elastic IP
To ensure a constant public IP address that remains the same even after stopping or rebooting the EC2 instance, I utilized **Elastic IP**. This allows for a consistent URL that can be relied upon by users and other systems.

### Steps to Allocate and Associate an Elastic IP:
1. **Access the EC2 Dashboard:**
   - Log in to your AWS Management Console.
   - Navigate to the **EC2** service.

2. **Go to the Elastic IP section:**
   - In the left navigation pane, find and click on **Elastic IPs**.

3. **Allocate a New Elastic IP Address:**
   - Click on the **Allocate Elastic IP address** button.
   - Confirm the allocation by clicking **Allocate** on the dialog box.

4. **Associate the Elastic IP with Your EC2 Instance:**
   - Select the newly allocated Elastic IP from the list.
   - Click on the **Actions** dropdown menu and select **Associate Elastic IP address**.
   - Choose the EC2 instance to associate it with, and confirm the action.

### Fees:
- **Elastic IPs** are free when associated with a running instance. However, if you allocate an Elastic IP but do not associate it with a running instance, AWS will charge a small hourly fee.
- If the Elastic IP is associated with a stopped instance, charges may also apply.

### Benefits of Using Elastic IP:
- **Reliability:** Ensures that your application remains accessible at a consistent IP address, even through restarts.
- **Flexibility:** You can reassign the Elastic IP to different instances as needed, facilitating easy management of multiple environments or instances.

### Conclusion:
By implementing Elastic IPs, I can maintain a stable and consistent public IP address for my EC2 instance, ensuring continuous access to my web application without disruptions caused by IP address changes.

