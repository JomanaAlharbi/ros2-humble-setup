# ROS 2 Humble Installation & Troubleshooting Guide

This repository contains the setup notes, complete installation commands, and troubleshooting guide for **ROS 2 (Humble Hawksbill)** configured on Windows using **WSL (Windows Subsystem for Linux)**.

---

## 🛠️ Complete Installation Commands Used

Here are all the commands executed sequentially to install and set up ROS 2 Humble:

1. **Update and Install Dependencies:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install software-properties-common curl -y
   ```

2. **Add the ROS 2 GPG Key:**
   ```bash
   sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
   ```

3. **Add the ROS 2 Repository to Sources:**
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
   ```

4. **Update Packages List:**
   ```bash
   sudo apt update
   ```

5. **Install ROS 2 Humble Desktop:**
   ```bash
   sudo apt install ros-humble-desktop -y
   ```

6. **Environment Setup & Configuration:**
   ```bash
   echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```

---

## ⚠️ Troubleshooting & Solutions

During the setup process, we encountered and resolved the following issues:

### 1. Hidden Characters / Copy-Paste Syntax Error (`^[[200~`)
* **Problem:** When copying commands directly from text into the terminal, hidden control/escape characters were pasted, causing syntax errors and preventing `sudo` from being recognized properly.
* **Solution:** Used **`Ctrl + Shift + V`** to paste cleanly and ensured no extra whitespace or control characters preceded the commands.

### 2. Missing `sudo` Command Recognition
* **Problem:** Input misalignments or trailing characters caused `sudo` to occasionally throw a `command not found` error.
* **Solution:** Cleared the line using `Ctrl + C`, re-typed or pasted the clean command accurately, and executed it with proper permissions.

---

##  Verification & Screenshot

To verify that ROS 2 Humble is active and running successfully in your workspace, check the distribution environment:
```bash
echo $ROS_DISTRO
```

###  Execution Result:
<img width="766" height="381" alt="image" src="https://github.com/user-attachments/assets/bc824043-952c-4944-aefb-fd13befe5db2" />



