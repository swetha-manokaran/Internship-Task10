# Task 10 – Firewall Configuration & Testing

## Tool Used
- UFW (Uncomplicated Firewall)

## What is a Firewall?
A firewall is a security system that monitors and controls incoming and outgoing network traffic based on predefined rules.

## Firewall Rules Configured
- Allowed SSH (Port 22)
- Allowed HTTP (Port 80)
- Allowed HTTPS (Port 443)
- Blocked FTP (Port 21)
- Blocked malicious IP: 192.168.1.100

## Testing
- Verified firewall status using `ufw status`
- Tested network connectivity using ping
- Observed firewall logs

## Impact of Firewall
- Improves system security
- Prevents unauthorized access
- Controls network traffic

