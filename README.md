# AWS Linux Automation with Ansible

**Automated AWS infrastructure provisioning and Linux server configuration using Ansible, dynamic inventory, and reusable configuration roles.**

## Project Overview

Managing multiple Linux servers manually can quickly become repetitive, inconsistent, and difficult to maintain. Tasks such as provisioning EC2 instances, configuring security groups, managing users, installing packages, and maintaining system services become increasingly challenging as infrastructure grows.

This project demonstrates how **Ansible can automate AWS infrastructure provisioning and Linux configuration management**, reducing repetitive administration and improving consistency across servers.

I built this project in two stages: learning and applying Ansible fundamentals, followed by automating AWS resource provisioning and configuring Linux EC2 instances.

The project also includes hands-on validation of **dynamic inventory, SSH connectivity, idempotency, and system configuration**, along with troubleshooting an SSH configuration issue encountered during implementation.

## The Problem

Imagine a company needs to provision several Linux servers for web applications and supporting services.

Without automation, a systems administrator would need to create the infrastructure manually, record server addresses, configure each operating system, and repeat those steps whenever servers are added or replaced.

This introduces several operational challenges:

- Repetitive infrastructure provisioning and configuration.
- Inconsistent server settings.
- Configuration drift between systems.
- Increased risk of manual errors.
- Difficulty maintaining inventories as cloud infrastructure changes.

**The objective was to replace these repetitive tasks with Ansible playbooks and reusable automation.**

## Architecture

The project uses an Ansible control node to provision AWS resources and configure EC2 instances.

**Infrastructure provisioning**

```text
              Ansible Control Node
                       |
                       | AWS API (Boto3)
                       v
                 Amazon Web Services
                       |
          +------------+------------+
          |            |            |
       Key Pair   Security Group   EC2
                                   |
                        Linux EC2 Instances
```

**Configuration management**

```text
              Ansible Control Node
                       |
              AWS Dynamic Inventory
                       |
               SSH Connections
                       |
          +------------+------------+
          |            |            |
       Linux 01     Linux 02     Linux 03
          |            |            |
          +------------+------------+
                       |
              Common Ansible Role
                       |
            Packages | Users | SSH
                 Chrony Service
```

Ansible uses AWS API integration for infrastructure provisioning and SSH for configuration management on the Linux instances.

## Technologies Used

| Technology | Purpose |
|---|---|
| Ansible | Infrastructure and configuration automation |
| AWS EC2 | Linux compute infrastructure |
| AWS IAM | Access to AWS APIs |
| AWS Security Groups | Instance network access control |
| Python / Boto3 | AWS API integration |
| Ubuntu Linux | Managed server operating system |
| SSH | Remote server administration |
| YAML | Playbook and configuration definitions |
| Git / GitHub | Version control and documentation |

## Implementation

### 1. Automated AWS Infrastructure Provisioning

The first stage focused on automating the AWS resources required to deploy Linux servers.

Using Ansible and its AWS integration, I created automation for EC2 key pairs, security groups, and EC2 instances.

This replaced repetitive manual configuration through the AWS Management Console and provided a more consistent way to provision infrastructure.

The screenshots below show the EC2 instances and security group created during the implementation.

![AWS EC2 instances provisioned using Ansible](screenshots/sprint2-ec2-created.png)

![AWS security group created through Ansible automation](screenshots/sprint2-security-group.png)

### 2. AWS Dynamic Inventory

Cloud infrastructure changes frequently. EC2 instances may be created, terminated, or assigned different IP addresses.

Maintaining these addresses manually in an Ansible inventory becomes increasingly difficult.

To address this, I configured the **AWS EC2 dynamic inventory plugin** to discover instances directly from AWS.

This allowed Ansible to identify the relevant servers without manually updating their IP addresses after infrastructure changes.

The resulting inventory was verified using Ansible's inventory inspection functionality.

![AWS EC2 dynamic inventory showing discovered instances](screenshots/sprint2-Dynamic-inventory.png)

### 3. Linux Configuration Automation

After provisioning the EC2 instances, the next step was to configure the Linux operating systems consistently.

I implemented reusable Ansible configuration tasks covering:

- Linux package installation and management.
- Creation of a dedicated `devops` user.
- Administrative access configuration.
- Installation and configuration of Chrony for time synchronization.
- SSH configuration and service management.

A reusable `common` role was used to organize baseline server configuration, making the automation easier to maintain and reuse.

The playbook execution shows Ansible applying the configuration to the managed systems.

![Ansible playbook execution across Linux EC2 instances](screenshots/sprint2-Playbook-execution.png)

After execution, I verified that the expected Linux user had been created and that the Chrony service was configured.

![Verification of the DevOps user created through Ansible](screenshots/sprint2-DevOps-user-check.png)

![Chrony service status verified using systemctl](screenshots/sprint2-systemctl-chrony-check.png)

### 4. SSH Connectivity and Remote Management

Ansible requires reliable remote access to configure Linux servers.

I validated connectivity between the Ansible control node and the provisioned instances using the Ansible `ping` module.

Unlike a regular network ICMP ping, this module verifies that Ansible can connect to the target and execute its Python-based module.

Successful connectivity checks confirmed that the control node could communicate with the discovered EC2 instances.

![Successful Ansible connectivity test](screenshots/sprint2-pingtest-1.png)

### 5. Idempotency Validation

One of Ansible's most useful characteristics is **idempotency**.

An idempotent automation task makes changes only when the system's current state differs from the desired state.

For example, if Chrony is already installed and correctly configured, rerunning the playbook should not unnecessarily reinstall or reconfigure it.

To verify this behavior, I executed the baseline configuration playbook again after the initial successful run.

The second execution reported `changed=0` for the previously configured resources, demonstrating that Ansible recognized the desired state.

![Ansible idempotency test showing no unnecessary configuration changes](screenshots/sprint2-idempotency.png)

This is particularly valuable in production environments where configuration playbooks may run repeatedly across large numbers of servers.

## Challenges and Troubleshooting

### SSH Configuration Disrupted Remote Access

One of the main challenges during this project occurred while automating SSH configuration.

**Problem**

An earlier configuration approach modified the SSH server configuration too broadly, resulting in lost remote SSH access.

Because Ansible depended on SSH connectivity, this prevented subsequent configuration tasks from running successfully.

**Investigation and Resolution**

I investigated the SSH configuration changes, recreated the affected lab instances, and revised the automation to make more targeted modifications.

Instead of replacing the SSH configuration file broadly, I used Ansible's `lineinfile` module to update specific settings and a handler to restart the SSH service when required.

I then rechecked connectivity and reran the Linux configuration tasks.

**Lesson learned**

Configuration automation must be designed with recovery in mind, especially when modifying services responsible for remote administrative access.

In a production environment, I would add SSH configuration validation, controlled rollouts, and recovery access before applying similar changes across multiple servers.

### Managing Changing EC2 Addresses

Another challenge was managing the addresses of dynamically provisioned EC2 instances.

Rather than maintaining a static inventory, I implemented AWS dynamic inventory to discover the relevant servers automatically.

This reduced manual inventory maintenance and made the configuration workflow more adaptable to infrastructure changes.

## Key Results

The project successfully demonstrated:

- Automated AWS EC2, security group, and SSH key-pair provisioning.
- Dynamic discovery of AWS EC2 instances.
- Remote Linux configuration through Ansible.
- Reusable configuration tasks for system administration.
- Automated Linux user and Chrony service configuration.
- Successful connectivity and playbook execution checks.
- Idempotency validation with no unnecessary configuration changes.
- Troubleshooting and correction of an SSH configuration issue.

The project reinforced how **infrastructure provisioning and configuration management work together** to deliver more consistent Linux environments.

## Running the Automation

### Prerequisites

To reproduce the automation, you need:

- An AWS account with permissions to provision the required resources.
- A Linux control node with Ansible installed.
- The `amazon.aws` Ansible collection.
- Python dependencies including Boto3 and Botocore.
- AWS authentication configured securely.
- SSH access to the target EC2 instances.

### General Workflow

**1. Clone the repository**

```bash
git clone https://github.com/seyi35/aws-ansible-linux-automation.git
cd aws-ansible-linux-automation
```

**2. Prepare Ansible's AWS dependencies**

```bash
ansible-galaxy collection install amazon.aws
```

Install the Python dependencies into an appropriate Python virtual environment:

```bash
python -m pip install boto3 botocore
```

**3. Configure your environment**

Review the provisioning playbooks and update environment-specific parameters such as the AWS region, VPC, subnet, AMI, SSH key configuration, and security group rules.

Configure AWS authentication using an IAM role or another secure credential mechanism.

**4. Execute the infrastructure provisioning playbooks**

Run the AWS provisioning playbooks in dependency order: key pair, security group, then EC2 provisioning.

**5. Verify the inventory and connections**

Use the dynamic inventory configuration with `ansible-inventory` to list discovered instances and the Ansible `ping` module to confirm connectivity.

**6. Apply the Linux configuration**

Run the common configuration playbook against the discovered instances.

**7. Validate the results**

Verify the Linux user, Chrony service, and SSH configuration. Rerun the common playbook to check idempotency.

> **Note:** Review the repository's actual playbook filenames and environment-specific variables before executing it in another AWS account. Provisioning resources can incur AWS charges.

## Security Considerations

Although this project includes SSH and user configuration, it is a learning implementation rather than a fully production-hardened environment.

For a production deployment, I would recommend:

- Applying least-privilege AWS IAM permissions.
- Restricting administrative access to trusted sources.
- Using AWS Systems Manager Session Manager where appropriate.
- Protecting SSH private keys and sensitive Ansible variables.
- Validating SSH configuration before restarting the service.
- Introducing controlled configuration rollouts and recovery procedures.
- Using private network access where public exposure isn't necessary.

Any web applications added to this infrastructure should also use HTTPS with TLS certificates to protect communication in transit.

## Future Improvements

Potential improvements include:

- Automated infrastructure cleanup.
- Ansible Vault or external secret management.
- Ansible Lint and automated playbook validation.
- CI/CD integration for testing Ansible configurations.
- Monitoring and alerting for managed Linux servers.
- Additional reusable application deployment roles.
- Safer rolling configuration changes across multiple hosts.

These are planned enhancements, not features implemented in the current release.

## What I Learned

This project strengthened my understanding of how Ansible connects infrastructure automation with day-to-day Linux system administration.

The most valuable lessons were learning to discover cloud infrastructure dynamically, writing reusable configuration tasks, validating idempotency, and troubleshooting problems that can arise when automating security-sensitive services.

Beyond creating cloud resources, the project demonstrated the importance of making infrastructure **repeatable, maintainable, and verifiable**.

