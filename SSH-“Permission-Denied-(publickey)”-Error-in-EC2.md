# Runbook: SSH “Permission Denied (publickey)” Error in EC2

## Issue Summary

Unable to connect to EC2 instance using SSH.

Error Message:

```
Load key "terra-key-ec2": Permission denied
Permission denied (publickey).
```

## Impact

* User cannot access EC2 instance
* Deployment or debugging work is blocked

## Possible Causes

* Incorrect file permissions on private key
* Wrong file ownership (root vs user)
* Using public key (.pub) instead of private key
* Wrong SSH username (ubuntu / ec2-user)
* Security group not allowing port 22

## Troubleshooting Steps

### Step 1: Check file ownership

```bash
ls -l terra-key-ec2
```

If owner is root, fix it:

```bash
sudo chown <your-username>:<your-username> terra-key-ec2
```

### Step 2: Set correct permissions

```bash
chmod 400 terra-key-ec2
```

Expected output:

```bash
-r-------- terra-key-ec2
```

### Step 3: Use correct key

Do not use:

```bash
terra-key-ec2.pub
```

Use:

```bash
terra-key-ec2
```

### Step 4: Verify SSH command

```bash
ssh -i terra-key-ec2 ubuntu@<ec2-public-ip>
```

Common usernames:

* Ubuntu AMI: ubuntu
* Amazon Linux: ec2-user

### Step 5: Check Security Group

* Port 22 should be open
* Example:

```
22/tcp -> 0.0.0.0/0 or your IP
```

### Step 6: Debug if still failing

```bash
ssh -vvv -i terra-key-ec2 ubuntu@<ec2-public-ip>
```

Check logs for key access or authentication issues

## Root Cause

Private key file was owned by root, so user could not access it.

## Resolution

```bash
sudo chown <your-username>:<your-username> terra-key-ec2
chmod 400 terra-key-ec2
```

## Preventive Measures

* Avoid using sudo with chmod on key files
* Always verify ownership and permissions
* Restrict SSH access to your IP instead of 0.0.0.0/0

## Quick Checklist

* Correct key used (not .pub)
* Permission is 400
* Ownership is correct
* Correct username used
* Port 22 open in security group

## Summary

SSH failed due to incorrect key ownership and permissions. Fixed by updating ownership and setting proper permissions.
