# Pi-Hole-HomeLab-Installation
## **Project Plan**

1. Install the Docker container environment on Raspberry Pi.
2. Configure Docker to start automatically at system boot.
3. Prepare for the installation of Pi-Hole within the Docker container.
4. Install and configure Pi-Hole in the container for initial testing.
5. Configure a test device to connect to the Pi-Hole container.
6. Perform functional testing of the Pi-Hole container.
7. Upon successful testing, deploy the container configuration to additional devices.

---

## **Docker Installation**

The installation process began by downloading the appropriate Docker version for Raspberry Pi OS from the official Docker website. Since the system runs on the **armhf** architecture, the correct build was selected.

Before installation, the Raspberry Pi OS was updated to ensure compatibility:

```
sudo apt update && sudo apt upgrade
```

Docker was then installed using the official command sequence:

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo apt install docker-compose
```

After installation, the following command was executed to verify the setup:

```
sudo docker run hello-world
```

This command runs a test container provided by Docker to confirm a successful installation.

---

## **Configuring Docker to Start at Boot**

To ensure Docker starts automatically on boot:

```
sudo systemctl enable docker
```

For containers, the following command structure will be used to ensure they automatically restart upon system reboot or shutdown:

```
docker run -d --restart=<policy> --name <container-name> <image-name>
```

---

## **Pi-Hole Installation**

Pi-Hole will run within a dedicated Docker container. A docker-compose.yml file was created to define configuration settings, including environment variables such as the admin password. The container was deployed with:

```
docker compose up -d
```

Once the container was running, the Pi-Hole admin interface became accessible for configuration.

---

## **Pi-Hole Configuration**

Initial configuration was straightforward. The Raspberry Pi’s static IP address was set as the DNS server on a mobile device, and ad blocking began immediately.

For improved security, HTTPS was enabled via the Pi-Hole admin interface. Restart policies for the Pi-Hole container were also configured:

```
docker ps
docker update --restart unless-stopped pihole
```

---

## **Testing Pi-Hole Functionality**

Testing was conducted using a personal mobile phone. Once connected to the Raspberry Pi’s DNS server, queries were routed through Pi-Hole, and most ads were successfully blocked.

The difference between mobile data and Pi-Hole-protected Wi-Fi was significant:

- **Mobile Data** – Advertisements displayed as usual.
- **Pi-Hole Wi-Fi** – Most ads were blocked, improving browsing speed and reducing distractions.

It was observed that while Pi-Hole works effectively for most web-based ads, some applications embed advertisements directly into their content or gameplay, making them harder to block.

---
