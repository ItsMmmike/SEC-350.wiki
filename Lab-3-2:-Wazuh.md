# Wazuh

## Purpose:
(info here)

## Working Notes/Documentation:

### Install Docker + Docker Compose
> In order to run Wazuh in a docker container, we must first prepare our Jump Host Server to run Docker Containers w/ Docker Compose

```bash
# Increase Host Mapped Area (Needed for Wazuh Indexer to work properly)
sudo sysctl -w vm.max_map_count=262144
sudo echo "vm.max_map_count=262144" >> /etc/sysctl.conf ## Makes config permanent for system restarts

# Install Docker via installer Script
sudo curl -sSL https://get.docker.com/ | sh
sudo systemctl start docker
sudo systemctl enable docker ## Allows Docker to reload on startup

## Verify successful Docker install
sudo docker status

# Install Docker Compose via Installer Script
sudo curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

## Update Docker Compose Permissions
sudo chmod +x /usr/local/bin/docker-compose

## Verify Docker-Compose install
sudo docker-compose --version

```

### Install Wazuh Server (Docker)
> For this install, I found that the Wazuh v4.7.5 Single-Node Server Install worked best given the limited resources on the "Jump" VM

```bash
# Clone the Wazuh Server v4.7.5 git repo/docker files onto the local system
sudo git clone https://github.com/wazuh/wazuh-docker.git -b v4.7.5

# Navigate to the single node docker compose file location
sudo cd ./wazuh-docker/single-node/

# Generate certs for Wazuh Docker Services
sudo docker-compose -f generate-indexer-certs.yml run --rm generator

# Start Docker Compose containers for Wazuh Server
sudo docker-compose up -d ## Runs docker compose as a background task

## Verify if docker compose container functionality
sudo docker-compose ps

## View Logs/Status of Wazuh Service in Docker Compose
sudo docker-compose logs <wazuh.service-name-here>

```

### Verify Wazuh Service Functionality
> Note: It may take a minute or two for the Wazuh Dashboard to fully boot up
Once we've installed our Wazuh Server on the Jump VM, we can verify its functionality by browsing to the Jump VM's IP at `https://<jump-vm-IP-goes-here>

(Screenshot here)
> Screenshot of me successfully browsing to the newly configured Wazuh Server on WKS01.

In order to login to the Wazuh Dashboard, the default creds should be `admin` and `SecretPassword`
* These credentials can be changed at

(Screenshot here)
> Screenshot of me accessing the Wazuh Dashboard via web browser on WKS01.


===
## Deliverables: