# Access Control Panel (Web Panel / User-Interface)
MCF (MasterCryptoFarm) is offering an easy to use user-interface to manage your accounts, modules, license, and more. All within a web dashboard.
<details>
<summary>👀 Preview</summary>
<IMG src="https://github.com/user-attachments/assets/e46e5b6b-d6bc-42f2-92f6-3a44273ea7d5" alt="WebPanel Image">
</details>

In order to access your dashboard, you need to [Install MCF](https://github.com/masterking32/MasterCryptoFarmBot/wiki/Installation-Guide) and make sure your bot is up and running. basically you need to see this message in your console: 

![image](https://github.com/user-attachments/assets/e2dfcc61-f096-4716-9bc8-b57c1ac222d9)

Let me walk you through how to open the Web Panel on different situations.

## 💻 Localhost
If you're running the bot on your own machine (like windows), you can simply enter the given localhost URL (like `http://127.0.0.1:3232`) on your preferred browser. That's the easiest way.

## 🌐 Online
If you're running the bot on your VPS and want to access it from your own machine or your phone, you need to edit the `config.py` file in your main MCF directory, and change `web_server`'s `host` value to `0.0.0.` or your server's public IP address.

Few things to consider:
- ⚠️ With this method, your panel will be accessible to public, make sure you're choosing an strong password.
- ⚠️ You need to make sure the chosen port is open in your firewall/router settings.

And you should be able to open your web panel from other devices online, for example if your VPS's address is `69.420.13.37` and your port is `3232`, you can access your panel from any of your devices by visiting this address on your browser: `http://69.420.13.37:3232`