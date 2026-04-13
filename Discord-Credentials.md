# Bot token

<img width="876" height="112" alt="image" src="https://github.com/user-attachments/assets/6d082658-ffd9-4cf2-9335-0af809ce236c" />

To use the bot, you first need to create a Discord application, generate a bot token, and invite the bot to your server.

## 1. Create a new Discord application

<img width="501" height="306" alt="image" src="https://github.com/user-attachments/assets/a3f374cf-0edd-4cb2-89b5-e9453146a918" />

Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a new application.

You can fill out the application name, description, and image however you like.

## 2. Configure the bot

<img width="237" height="503" alt="image" src="https://github.com/user-attachments/assets/8907def5-476f-4a49-8d76-862cc3f4b777" />

In the left sidebar, open **Bot**.

Here you can configure the bot's name, description, and profile image.

## 3. Generate the bot token

<img width="740" height="108" alt="image" src="https://github.com/user-attachments/assets/34410ad4-c987-433f-99f5-0b4f91443d36" />

In the **Bot** page, press **Reset Token** to generate a bot token.

Save this token somewhere safe. You will need it in your application settings.

- In the program settings, use it as your Discord bot token
- In a `.env` file, use:

```env
DISCORD_TOKEN=your_token_here
```

## 4. Invite the bot to your server

<img width="226" height="304" alt="image" src="https://github.com/user-attachments/assets/f3d9e87a-02fb-4f15-8794-93a91639dfe3" />

To add the bot to your server, open **Installation** in the left sidebar.

<img width="864" height="238" alt="image" src="https://github.com/user-attachments/assets/3e91fc86-3723-4996-8510-3016516eb606" />

Set the following scopes: `applications.commands`, `bot`, and permissions: `Change Nickname`, `Read Message History`, `Send Messages`, `Speak`, `Use Voice Activity` and `View Channels`.

<img width="1396" height="378" alt="Screenshot 2026-04-13 215244" src="https://github.com/user-attachments/assets/281bc742-20f0-4890-8c63-bfed0136f1d1" />


Choose Method: Guild install, to install it on your server

<img width="688" height="205" alt="image" src="https://github.com/user-attachments/assets/84731f2e-be54-46b7-b35c-9eec5a0af20a" />

Copy the install link and open it in your browser. Discord will then ask which server you want to add the bot to.

<img width="367" height="598" alt="image" src="https://github.com/user-attachments/assets/debe57be-f704-4057-a38b-a215a730dff6" />

---

You now have:

- a Discord bot token
- the bot added to your server

Your bot is ready to be used by the application.

---

# Discord server ID
<img width="874" height="112" alt="image" src="https://github.com/user-attachments/assets/9904a9ff-d119-4396-a62c-c06aeaae4858" />

You can also see the official Discord guide here:  
[Where can I find my Server ID?](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID#h_01HRSTXPS5FSFA0VWMY2CKGZXA)

## 1. Enable Developer Mode

<img width="829" height="120" alt="image" src="https://github.com/user-attachments/assets/4a33d944-c751-4eb6-a191-d55a4be20469" />

To get a Discord server ID, you must first enable **Developer Mode** in Discord.

In Discord, go to:

**Settings $\rightarrow$ App Settings $\rightarrow$ Advanced $\rightarrow$ Developer Mode**

Enable **Developer Mode** if it is not already turned on.

## 2. Copy the server ID

<img width="800" height="388" alt="image" src="https://support.discord.com/hc/article_attachments/30911616506647" />

After Developer Mode is enabled, right-click the server you want to use.

Then click **Copy Server ID**.

---

You now have the Discord server ID for your server needed by the application.

---