# Deploying and Monitoring a Honeypot

## Introduction

A honeypot is a decoy system or network resource designed to mimic legitimate digital assets, such as servers, databases, or web applications, to attract and trap cyber attackers. In this project we'll be using Cowrie to deploy the honeypot.

## Pre-requisites

* Basic understanding of SSH and Telnet protocols

* Kali Linux Virtual Machine

* Cowrie

* Docker

## Installation

1. Install Docker on your Kali Linux machine:

```
sudo apt-get update
sudo apt-get install docker.io
```

2. Pull the Crowrie Docker Image:

`sudo docker pull cowrie/cowrie`

3. Run the Cowrie container:

`sudo docker run -d -p 2222:2222 -p 2223:2223 --name cowrie cowrie/cowrie`

Cowrie should now be running and listening on ports 2222 (SSH) and 2223 (Telnet).

## Tasks

1. Verify Honeypot Deployment by opening a terminal and checking that the cowrie container is running.

`sudo docker ps`

![](/img/cowrie-deployed.png)

2. Simulate an attack by attempting to connect to the honeypot using SSH. You can do this from the same Kali VM that cowrie is installed on.

`ssh root@localhost -p 2222`

Enter ANY password when prompted. The password used does not matter.

3. Monitor honeypot by accessing the logs of the cowrie container.

`sudo docker logs cowrie`

The logs should show details of the SSH connection attempt including the username, password and even commands entered.

![](/img/cowrie-log-2.png)

![](/img/cowrie-log-3.png)

4. Analyze the captured data by accessing the cowrie.json file for detailed logs of captured sessions. Copy the logs from container to host. The `docker ps` command will give you the container id.

`docker cp <container_id>:/cowrie/cowrie-git/var/log/cowrie ./cowrie-logs`

While you can cat the json file directly to the terminal a text editor will give you a cleaner more readable display.

`nano ~/cowrie-logs/cowrie.json`

![](/img/json-logs.png)

--------------------------------------------------------
