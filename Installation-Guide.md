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

- 🟢 [**HowTo: Get a Free License & Add License Key**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Get-&-Add-License-Key)
- 🟢 [**HowTo: Access the Control Panel**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Access-the-Control-Panel)
- 🟢 [**How to: Add New Accounts**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/How-to:-Add-New-Accounts)
- 🟢 [**HowTo: Install Bot Modules**](https://github.com/masterking32/MasterCryptoFarmBot/wiki/HowTo:-Install-Bot-Modules)

