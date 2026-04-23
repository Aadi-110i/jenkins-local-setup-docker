# Jenkins Local Setup Using Docker

## Objective
Set up Jenkins locally using Docker and verify browser access.

## Prerequisites
- Docker Desktop installed and running on Windows
- Internet connection (to pull the Jenkins image)

## Steps

### Step 1: Install Docker Desktop
1. Download and install Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/)
2. Launch Docker Desktop and wait for it to start (whale icon in system tray turns steady)

### Step 2: Pull the Jenkins Docker Image
```bash
docker pull jenkins/jenkins:lts
```

### Step 3: Run Jenkins Container
```bash
docker run -d --name jenkins -p 9090:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

**Flags explained:**
- `-d` → Run in detached (background) mode
- `--name jenkins` → Name the container "jenkins"
- `-p 9090:8080` → Map host port 9090 to container port 8080 (Jenkins web UI)
- `-p 50000:50000` → Map port for Jenkins agent communication
- `-v jenkins_home:/var/jenkins_home` → Persist Jenkins data using a Docker volume

### Step 4: Verify Container is Running
```bash
docker ps
```
This shows the running Jenkins container.

### Step 5: Get the Initial Admin Password
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Copy the password output.

### Step 6: Access Jenkins in Browser
1. Open browser and navigate to: **http://localhost:9090**
2. Paste the initial admin password when prompted
3. Select "Install suggested plugins"
4. Create your admin user account
5. Jenkins is ready!

## Access Jenkins
```
http://localhost:9090
```

## Commands Summary
| Command | Purpose |
|---------|---------|
| `docker pull jenkins/jenkins:lts` | Download Jenkins image |
| `docker run -d --name jenkins -p 9090:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts` | Start Jenkins container |
| `docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword` | Get admin password |
| `docker ps` | Verify container is running |
| `docker stop jenkins` | Stop Jenkins |
| `docker start jenkins` | Restart Jenkins |

## Screenshots

### Docker Commands — Pull, Run, Verify & Get Admin Password
![Terminal showing docker pull, run, ps and initialAdminPassword commands](screenshots/terminal.png)

### Docker Desktop — Jenkins Image Pulled Successfully
![Docker Desktop showing jenkins/jenkins:lts image](screenshots/docker-desktop.png)

### Jenkins Dashboard — Browser Access Verified
![Jenkins Welcome page running at localhost:9090](screenshots/jenkins-browser.png)

## Result
Jenkins installed successfully using Docker and accessible at http://localhost:9090.

## Author
Aadi
