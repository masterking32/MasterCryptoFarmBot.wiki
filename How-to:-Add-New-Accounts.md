# How to: Add New Accounts

Navigate to your **MasterCryptoFarmBot** directory, then run `python add_account.py` on windows or `python3 add_account.py` on linux.

Then you will have 3 options:
## 1. Register new sessions
1. You will be asked to enter a session_name, you can enter a valid (a-zA-Z0-9) session name of your choice or if you want to keep it simple just enter your account's telegram ID. **Session Name will be stored locally and can be anything as long as it's not duplicated with another session name!**
2. Then you need to enter the phone number with country code, for example: `+12345678900` or `+989123456789`
3. At this point, [Pyrogram](https://pyrogram.org/) will be called and the rest will be handled by Pyrogram. You will have to enter received code from telegram and 2FA Password (if you've enabled 2FA).
4. Upon a successful registration, application will let you know session created successfully and gives you basic info about the session, like userID, Name, UserName, Phone Number and Session Name.
## 2. Import existing sessions
If you already have pyrogram `.session` files, you would have to import them again as we store the data locally inside `accounts.json`, simply move your session files to the `/telegram_accounts` directory, and select this option. Application will check them for validity and let you know if import was successful or not.

This is needed to attach some important data like user_agent, proxy and activation status (should the account be used in modules?) to the session.
## 3. Exit
Self-explanatory