# DevOps Lab Project: Automated Server Provisioning and Deployment

A hands-on DevOps project demonstrating infrastructure provisioning, configuration management, containerization, and automated web server deployment using **Vagrant, VirtualBox, Ansible, Docker, and Nginx**.

## Overview

This project provisions two Ubuntu virtual machines and automates their configuration using Ansible.

- **Web Server:** Runs an Nginx web server inside a Docker container.
- **Database Server:** Runs MariaDB as a database service.
- **Automation:** Ansible manages both servers remotely through SSH.
- **Infrastructure:** Vagrant provisions and manages virtual machines using VirtualBox.

The goal is to understand how DevOps tools work together to automate infrastructure and application deployment.

## Architecture

```text
                  Windows Host Machine
                          |
                       Vagrant
                          |
                      VirtualBox
                          |
              +-----------+-----------+
              |                       |
         Web Server              Database Server
         Ubuntu 20.04            Ubuntu 20.04
         192.168.33.10           192.168.33.11
              |                       |
            Docker                  MariaDB
              |                       |
         Nginx Container          Database Service
              |
         Website Content
          (index.html)

              Ansible Control Node
                 Kali Linux WSL
                      |
                SSH Connection
                      |
              Manages Both Servers
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Vagrant | Virtual machine provisioning |
| VirtualBox | Virtualization platform |
| Ubuntu 20.04 | Operating system for servers |
| Kali Linux WSL | Ansible control node |
| Ansible | Configuration management and automation |
| Docker | Application containerization |
| Nginx | Web server |
| MariaDB | Database server |
| YAML | Ansible playbook configuration |
| SSH | Secure remote server access |

## Project Structure

```text
devops-lab-project/
│
├── Vagrantfile
├── inventory
├── playbook.yml
├── index.html
├── ansible.cfg
└── README.md
```

| File | Description |
|---|---|
| `Vagrantfile` | Defines and configures the virtual machines |
| `inventory` | Contains server connection details for Ansible |
| `playbook.yml` | Automates web and database server configuration |
| `index.html` | Website content deployed to the web server |
| `ansible.cfg` | Configures Ansible to use the local inventory and disable host-key checking |
| `README.md` | Project documentation |

## Infrastructure Configuration

The project provisions two Ubuntu virtual machines.

| Server | Private IP | Role |
|---|---|---|
| Web Server | `192.168.33.10` | Docker and Nginx |
| Database Server | `192.168.33.11` | MariaDB |

The web server also uses port forwarding:

| Host Port | Guest Port | Purpose |
|---|---|---|
| `8080` | `80` | Web server access |

The private network allows the Windows host to communicate with the virtual machines.

## Prerequisites

Install the following tools before starting:

- [VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://developer.hashicorp.com/vagrant/install)
- [WSL](https://learn.microsoft.com/en-us/windows/wsl/)
- Kali Linux on WSL
- Ansible installed inside Kali Linux

Verify installations:

```bash
vagrant --version
```

```bash
ansible --version
```

```bash
docker --version
```

Docker is installed on the web virtual machine through Ansible; it does not need to be installed in Kali for this project.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/linnmyatmaung/devops_lab.git
cd devops-lab-project
```

### 2. Start Virtual Machines

Run these commands from Windows CMD or PowerShell in the project directory:

```bash
vagrant up
```

Check the VM status:

```bash
vagrant status
```

### 3. Configure Ansible Inventory

The inventory file defines the web and database server groups.

Ansible connects through Vagrant's forwarded SSH ports:

- Web Server: `127.0.0.1:2222`
- Database Server: `127.0.0.1:2200`

The inventory also specifies SSH private keys and the Python interpreter on each managed server.

**Note:** SSH key paths in the inventory are specific to your local environment and may need to be updated on another machine.

### 4. Test Ansible Connectivity

Open Kali Linux WSL and navigate to the project directory:

```bash
cd /mnt/c/Users/<username>/OneDrive/Desktop/devops-lab-project
```

The inventory contains example SSH private-key paths under `/home/lucas/.ssh/vagrant/`.
Replace those paths with the key paths available in your Kali/WSL environment before running Ansible.

Test connectivity:

```bash
ansible -i inventory all -m ping
```

Expected result:

```text
web | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

db | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### 5. Run the Ansible Playbook

Execute the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible automatically:

**Web Server**
1. Installs Docker.
2. Starts and enables the Docker service.
3. Creates the website directory.
4. Copies `index.html` to the web server.
5. Runs an Nginx Docker container.

**Database Server**
1. Configures APT package management.
2. Installs MariaDB.
3. Starts and enables the MariaDB service.

### 6. Verify Docker Deployment

Check the running containers:

```bash
ansible -i inventory web_servers -b -m command -a "docker ps"
```

Expected output includes:

```text
CONTAINER ID   IMAGE   STATUS       PORTS
xxxxxxxx       nginx   Up           0.0.0.0:80->80/tcp
```

### 7. Access the Website

Open your browser:

```text
http://localhost:8080
```

You can also test the private-network address from the Windows host:

```cmd
curl http://192.168.33.10
```

You should see the HTML content from your deployed `index.html`.

## Useful Commands

### Vagrant Commands

| Command | Description |
|---|---|
| `vagrant up` | Start virtual machines |
| `vagrant halt` | Stop virtual machines |
| `vagrant destroy` | Delete virtual machines |
| `vagrant status` | Check virtual machine status |
| `vagrant ssh web` | Connect to web server |
| `vagrant ssh db` | Connect to database server |

### Ansible Commands

| Command | Description |
|---|---|
| `ansible --version` | Check Ansible version |
| `ansible -i inventory all -m ping` | Test server connectivity |
| `ansible-inventory -i inventory --list` | Display inventory |
| `ansible-playbook -i inventory playbook.yml` | Execute playbook |
| `ansible-playbook -i inventory playbook.yml --syntax-check` | Validate playbook syntax |
| `ansible-playbook -i inventory playbook.yml --check` | Perform a check-mode run |

### Docker Commands

Run Docker commands remotely through Ansible:

```bash
ansible -i inventory web_servers -b -m command -a "docker ps"
```

View container logs:

```bash
ansible -i inventory web_servers -b -m command -a "docker logs webapp"
```

## Key DevOps Concepts Demonstrated

- **Infrastructure as Code (IaC):** Defining infrastructure using Vagrant configuration.
- **Configuration Management:** Automating server configuration with Ansible.
- **Containerization:** Running Nginx in a Docker container.
- **Remote Automation:** Managing multiple servers through SSH.
- **Service Management:** Configuring services to start automatically.
- **Automated Deployment:** Deploying website content without manually configuring the web server.

## Future Improvements

- [ ] Implement a GitHub Actions CI/CD pipeline.
- [ ] Automate deployment whenever code is pushed to GitHub.
- [ ] Configure secure communication between the web and database servers.
- [ ] Connect a sample application to MariaDB.
- [ ] Use Ansible roles to organize configuration tasks.
- [ ] Improve Docker deployment idempotency.
- [ ] Add monitoring with Prometheus and Grafana.
- [ ] Add automated testing for deployment.

## Learning Objectives

This project is designed to build practical experience with DevOps fundamentals and understand how infrastructure provisioning, configuration management, and containerization work together.

It also provides a foundation for learning CI/CD, cloud infrastructure, monitoring, and production deployment practices.

---

**Project Status:** Web server deployment verified. Database server configuration is included in the automation workflow.

**Author:** Linn Myat Maung

**Purpose:** DevOps & Cloud Computing Learning Project