5G network core installation and configuration - **free5gc**

https://github.com/free5gc/free5gc-compose

# Prerequisites 
- Docker Engine: needed to run the Free5GC containers
- Docker Compose v2: needed to run the Free5GC containers
- GTP5G kernel module: needed to run the UPF (Currently, UPF only supports GTP5G versiones between 0.8.6 and 0.8.10 (use git clone --branch v0.8.10 --depth 1 https://github.com/free5gc/gtp5g.git)

# Installation of GTP5G kernel

https://github.com/free5gc/gtp5g

- Using git repo
```
git clone --branch v0.8.10 --depth 1 https://github.com/free5gc/gtp5g.git
cd gtp5g
make clean && make
sudo make install
```

or

- Using source code from specific release
```
wget https://github.com/free5gc/gtp5g/archive/refs/tags/v0.8.10.tar.gz
tar -xvzf v0.8.10.tar.gz
cd gtp5g
make clean && make
sudo make install
```

- Remove the kernel module from the system
```
sudo make uninstall
```
In case of encountering problems when trying to uninstall, just remove the directory and install again
```
rm -rf gtp5g-0.8.10/
```
 

# Installation of Docker Engine and Docker Compose

Example to install Docker on Ubuntu Server 22.04 LTS 
https://docs.docker.com/engine/install/ubuntu/

- Installation using apt repository
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
- Install the Docker packages
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# Installation of 5G Core free5gc-compose

https://github.com/free5gc/free5gc-compose

- Clone free5gc-compose repo. It has been tested with release v3.4.2. For further versions it may be needed to update the gpt5g library or other requirements. See https://free5gc.org/ for detailed information about different releases.

https://github.com/free5gc/free5gc-compose/tree/v3.4.2

```
git clone https://github.com/free5gc/free5gc-compose.git --branch v3.4.2
```
It can be also cloned the latest version and navigate between releases:
 
```
git clone https://github.com/free5gc/free5gc-compose.git 
git checkout --branch v3.4.2
```

- Run free5gc with docker compose
```
cd free5gc-compose
docker compose up
```
