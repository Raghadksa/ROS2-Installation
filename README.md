# 🤖 ROS 2 Jazzy Installation & Setup

![ROS2](https://img.shields.io/badge/ROS%202-Jazzy-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-green)

## 📌 Project Overview

This repository documents the installation and configuration of **ROS 2 Jazzy** on **Ubuntu 24.04.4 LTS**.

The goal of this task was to set up a ROS environment ready for future robot programming and development. The repository includes the essential installation commands, verification steps, screenshots, and solutions for encountered issues.

---

## 🖥️ Environment

| Component | Details |
|-----------|---------|
| Operating System | Ubuntu 24.04.4 LTS |
| ROS Version | ROS 2 Jazzy |
| Virtual Machine | Oracle VirtualBox |

---

# ⚙️ Installation Process

## 1. System Update

Updated Ubuntu package lists:

```bash
sudo apt update
```

---

## 2. Install Required Dependencies

Installed required tools for ROS setup:

```bash
sudo apt install software-properties-common curl -y
```

---

## 3. Enable Universe Repository

```bash
sudo add-apt-repository universe
```

---

## 4. Configure ROS 2 Repository

Installed the official ROS 2 apt source:

```bash
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
```

```bash
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
```

```bash
sudo dpkg -i /tmp/ros2-apt-source.deb
```

---

## 5. Install ROS 2 Jazzy

Updated packages:

```bash
sudo apt update
```

Installed ROS 2 Desktop:

```bash
sudo apt install ros-jazzy-desktop -y
```

---

## 6. Setup ROS Environment

Configured ROS to start automatically:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

Applied the configuration:

```bash
source ~/.bashrc
```

---

# ✅ Verification

## Check ROS Distribution

Command:

```bash
echo $ROS_DISTRO
```

Output:

```
jazzy
```

This confirms that ROS 2 Jazzy is correctly configured.

---

## Check ROS 2 Commands

Command:

```bash
ros2 -h
```

This displays available ROS 2 commands and confirms that the ROS CLI is working.

---

## Check Installed Packages

Command:

```bash
ros2 pkg list | head
```

This verifies that ROS packages are installed successfully.

---

# 🛠️ Challenges & Solutions

## ❌ ROS 2 Humble Compatibility Issue

### Problem:
I initially attempted to install **ROS 2 Humble**, but the installation failed because it is designed for Ubuntu 22.04, while my system was running Ubuntu 24.04.

### Solution:
I switched to **ROS 2 Jazzy**, which is compatible with Ubuntu 24.04.

---

## ❌ ROS Repository SSL Certificate Error

### Problem:
While adding the ROS repository, an SSL certificate verification error prevented access to the ROS package server.

Error example:

```
SSL: no alternative certificate subject name matches target host name
```

### Solution:
Removed the old repository configuration:

```bash
sudo rm /etc/apt/sources.list.d/ros2.list
```

Then installed the official ROS apt source package, which fixed the repository connection issue.

---

# 📸 Screenshots

## ROS Distribution Check

**File:** `echo_ros_distro.png`

Shows the installed ROS version:

```
jazzy
```

---

## ROS 2 CLI Verification

**File:** `ros2_help_command.png`

Shows ROS 2 command-line tools are available.

Command:

```bash
ros2 -h
```

---

## ROS Package Verification

**File:** `ros2_packages_list.png`

Shows installed ROS packages.

Command:

```bash
ros2 pkg list | head
```

---

# 🎯 Result

ROS 2 Jazzy was successfully installed and configured on Ubuntu 24.04.4 LTS.

The environment is now ready for future ROS-based robot programming and development.
