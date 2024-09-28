# 👑 What is MasterCryptoFarmBot?

Welcome to the installation guide for the [MasterCryptoFarmBot](https://github.com/masterking32/MasterCryptoFarmBot) 🚀.

This software provides a web interface that allows you to install and manage multiple modules to automate your Telegram crypto farm.

# 💿 Installation Guide

You can install the MasterCryptoFarmBot on Linux, Windows, Android, and macOS.

1. [💻 Windows Installation](#-windows-installation)
2. [🐧 Linux Installation](#-linux-installation)
3. [📱 Android Installation](#-android-installation)
4. [🍎 macOS Installation](#-macos-installation)

# 💻 Windows Installation

To install the MasterCryptoFarmBot on Windows, follow these steps:

### Step 1: Install Python and Git

1. Install [Python 3.x](https://www.python.org/downloads/).

   - 🟠 During the installation, ensure you check the box labeled "**Add Python to PATH**".
   - 🟡 If you forget to add Python to your Windows PATH during installation, you can do it manually afterward. [**How to add Python to Windows PATH?**](https://www.geeksforgeeks.org/how-to-add-python-to-windows-path/)
   - 🟠 Also, check the box labeled "**Install pip**".

2. Install [Git](https://git-scm.com/download/win).

   - 🔵 (Optional) For a graphical user interface (GUI) for Git on Windows, consider installing [TortoiseGit](https://tortoisegit.org/download/). This step is optional.

### Step 2: Clone the Repository

1. Open the **Command Prompt**. [**How to Open Command Prompt**](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/).
2. Navigate to the directory where you want to install the MasterCryptoFarmBot. [**How to Change Directory in Command Prompt**](https://www.howtogeek.com/659411/how-to-change-directories-in-command-prompt-on-windows-10/).

3. **Clone the repository**:

```bash
git clone https://github.com/masterking32/MasterCryptoFarmBot
```

4. **Navigate to the cloned repository**:

```bash
cd MasterCryptoFarmBot
```

5. **Install the required Python packages**:

```bash
pip install -r requirements.txt
```

6. **Create a new configuration file**:

```bash
cp config.py.sample config.py
```

7. **Edit the configuration file**:

```bash
notepad config.py
```

8. Modify the configuration according to your needs:

- 🟡 [**MasterCryptoFarmBot Configuration Guide**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/Configuration-File)

9. **Run the MasterCryptoFarmBot**:

```bash
./start_windows.cmd
```

Alternatively, execute the `start_windows.cmd` file from the File Explorer.

🎉 **Congratulations! You have successfully installed the MasterCryptoFarmBot on Windows.**

Check the following links to learn more about the MasterCryptoFarmBot:

- 🟢 [**HowTo: Access the Control Panel**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Access-the-Control-Panel)
- 🟢 [**HowTo: Get a Free License & Add License Key**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Get-&-Add-License-Key)
- 🟢 [**How to: Add New Accounts**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/How-to:-Add-New-Accounts)
- 🟢 [**HowTo: Install Bot Modules**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Install-Bot-Modules)

# 🐧 Linux Installation

To install the MasterCryptoFarmBot on Linux, follow these steps:

### Step 1: Install Git and Nano

First, you need to install Git and Nano on your Linux system.

1. **Debian/Ubuntu**:

   ```bash
   sudo apt update
   sudo apt install git nano -y
   ```

2. **Red Hat/CentOS/AlmaLinux**:

   ```bash
   sudo yum update
   sudo yum install git nano -y
   ```

### Step 2: Clone the Repository

1. **Clone the repository**:

   ```bash
   git clone https://github.com/masterking32/MasterCryptoFarmBot
   ```

2. **Navigate to the cloned repository**:

   ```bash
   cd MasterCryptoFarmBot
   ```

### Step 3: Create a Configuration File

1. **Create a new configuration file**:

   ```bash
   cp config.py.sample config.py
   ```

2. **Edit the configuration file**:

   ```bash
   nano config.py
   ```

3. Modify the configuration according to your needs:

   - 🟡 [**MasterCryptoFarmBot Configuration Guide**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/Configuration-File)

   - To save the file, press `Ctrl + O` and then press `Enter`. To exit the editor, press `Ctrl + X`.

### Step 4: Install Python and Required Packages

We provide a script called `start_linux.sh` to automate the installation of Python and the required packages. The installation guide will explain how to use this script. If your operating system is not supported by this script, you can manually install Python and the required packages.

This script functions as an **installer**, **restarter**, and **updater** for MasterCryptoFarmBot. It will install all necessary packages and start the bot. If you opt not to use this script, you will need to manually install the required packages and use an alternative method to restart the bot.

#### Automated Installation

1. **Provide execution permission to the script**:

   ```bash
   chmod +x start_linux.sh
   ```

2. **Run the script**:

   ```bash
   ./start_linux.sh
   ```

After running the script for the first time, it will start installing Python and the required packages, then it will start the bot.

🎉 **Congratulations! You have successfully installed the MasterCryptoFarmBot on Linux.**

Check the following links to learn more about the MasterCryptoFarmBot:

- 🟢 [**HowTo: Access the Control Panel**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Access-the-Control-Panel)
- 🟢 [**HowTo: Get a Free License & Add License Key**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Get-&-Add-License-Key)
- 🟢 [**How to: Add New Accounts**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/How-to:-Add-New-Accounts)
- 🟢 [**HowTo: Install Bot Modules**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Install-Bot-Modules)
