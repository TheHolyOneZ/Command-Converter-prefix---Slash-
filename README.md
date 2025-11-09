# Command-Converter-prefix---Slash-
This Discord bot extension automatically converts your existing prefix commands into modern slash commands, offering a seamless transition for your bot's users. It provides an interactive and user-friendly way to manage your bot's commands.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# Command Converter

**Command Converter** is a Discord bot extension designed to revolutionize how your bot handles commands by automatically converting existing prefix commands into modern slash commands. This powerful tool ensures a seamless and intuitive transition for your bot's users, allowing them to benefit from Discord's native slash command functionality without losing access to familiar prefix commands.  

It provides a comprehensive, interactive, and user-friendly way to manage and upgrade your bot's command infrastructure, streamlining development and enhancing the user experience.

---

## ✨ Features

- **Automatic Conversion**: Effortlessly transforms your traditional prefix commands into Discord slash commands.  
- **Hybrid Support**: Creates commands that work as both prefix and slash commands, allowing a smooth transition for your users.  
- **Interactive Confirmation**: Guides you through the conversion process via direct messages, ensuring you have full control.  
- **Intelligent Scanning**: Automatically detects and analyzes your bot's existing commands, extracting necessary details like parameters and descriptions.  
- **Type Hinting Support**: Utilizes Python's type hints to accurately define slash command parameters (e.g., text, numbers, users, channels, roles).  
- **Customizable Selection**: Provides a JSON file where you can manually select which commands to convert, giving you granular control.  
- **Discord Limit Awareness**: Helps you manage the 100 global slash command limit by showing current usage and available slots.  
- **Error Handling**: Includes robust error handling for a reliable conversion process.  
- **Persistent Data**: Saves conversion history to avoid re-converting commands and ensures consistency across bot restarts.  
- **Owner-Only Commands**: Provides special commands for the bot owner to initiate, reset, and debug the conversion process.  

---

## 🚀 How to Use

To start the command conversion process, simply use the following command in Discord (ensure you are the bot's owner):
**!convert_cmd**
Upon executing this command, the bot will send you a direct message with options to review and confirm the conversion of your prefix commands into slash commands.

