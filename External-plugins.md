# 🤖 Raganork-MD Plugin Development Guide

<div align="center">

![Raganork-MD](https://img.shields.io/badge/Raganork--MD-Plugin%20Guide-blue?style=for-the-badge)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Bot-25D366?style=for-the-badge&logo=whatsapp)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript)

**A comprehensive guide to creating powerful plugins for the Raganork-MD WhatsApp bot**

</div>

---

## 📋 Table of Contents

- [🏗️ Plugin Structure](#️-plugin-structure)
- [⚡ Basic Commands](#-basic-commands)
- [📱 Message Object Properties](#-message-object-properties)
- [💬 Sending Messages](#-sending-messages)
- [🎯 Message Actions](#-message-actions)
- [📡 Event Handlers](#-event-handlers)
- [👥 Group Management](#-group-management)
- [📁 File Handling](#-file-handling)
- [✨ Best Practices](#-best-practices)
- [🚀 Example Plugins](#-example-plugins)

---

## 🏗️ Plugin Structure

### 📂 File Organization

```
raganork-md/
├── main.js
└── plugins/
    ├── example.js      <-- Your plugin file
    ├── downloader.js   <-- Plugin file
    └── group.js        <-- Plugin file
```

### 🎯 Basic Plugin Template

```javascript
const { Module } = require('../main');

// Basic command structure
Module({
    pattern: 'hello ?(.*)',  // Command pattern with optional parameter
    fromMe: true,            // Only bot owner can use (false = everyone)
    desc: 'Says hello',      // Command description
    type: 'misc'            // Command category
}, async (message, match) => {
    // Your command logic here
    await message.reply('Hello World!');
});
```

### ⚙️ Plugin Options

| Option | Type | Description | Example |
|--------|------|-------------|---------|
| `pattern` | String | Regex pattern to match commands | `'hello ?(.*)'` |
| `fromMe` | Boolean | Restrict to bot owner only | `true`/`false` |
| `desc` | String | Command description for help | `'Downloads YouTube videos'` |
| `type` | String | Command category | `'downloader'`, `'group'`, `'misc'` |
| `on` | String | Event to listen for | `'text'`, `'image'`, `'video'` |

---

## ⚡ Basic Commands

### 🏓 Simple Text Command

```javascript
Module({
    pattern: 'ping',
    fromMe: false,
    desc: 'Check bot response time',
    type: 'misc'
}, async (message, match) => {
    const start = Date.now();
    const sent = await message.reply('Pinging...');
    const end = Date.now();
    
    await message.edit(`Pong! ${end - start}ms`, message.jid, sent.key);
});
```

### 🔄 Command with Parameters

```javascript
Module({
    pattern: 'say ?(.*)',
    fromMe: false,
    desc: 'Repeat your message',
    type: 'misc'
}, async (message, match) => {
    const text = match[1];
    if (!text) return await message.reply('Please provide text to repeat!');
    
    await message.reply(text);
});
```

### 👑 Owner-Only Command

```javascript
Module({
    pattern: 'restart',
    fromMe: true,  // Only bot owner
    desc: 'Restart the bot',
    type: 'owner'
}, async (message, match) => {
    await message.reply('Restarting bot...');
    process.exit();
});
```

---

## 📱 Message Object Properties

The `message` object contains all information about the incoming message:

### 🔍 Basic Properties

```javascript
// Message identifiers
message.id           // Message ID
message.jid          // Chat ID
message.sender       // Sender's phone number
message.senderName   // Sender's display name

// Message content
message.message      // Text content of the message
message.timestamp    // Message timestamp

// Flags
message.isGroup      // true if message is from a group
message.fromMe       // true if message is from bot
message.fromOwner    // true if sender is bot owner

// Reply information
message.reply_message // Reply message object (if replying)
message.quoted       // Quoted message data
message.reply        // Reply context information

// Special interactions  
message.mention      // Array of mentioned users
message.button       // Button response ID
message.list         // List response ID
```

### 🔎 Checking Message Context

```javascript
Module({
    pattern: 'info',
    fromMe: false,
    desc: 'Get message information'
}, async (message, match) => {
    let info = `*Message Info:*\n`;
    info += `Chat: ${message.isGroup ? 'Group' : 'Private'}\n`;
    info += `Sender: ${message.senderName}\n`;
    info += `From Owner: ${message.fromOwner}\n`;
    
    if (message.reply_message) {
        info += `Replying to: ${message.reply_message.senderName}\n`;
    }
    
    await message.reply(info);
});
```

---

## 💬 Sending Messages

### 📝 Text Messages

```javascript
// Simple reply (quotes original message)
await message.reply('Hello!');

// Send new message (no quote)
await message.send('Hello!');

// Send message with type specification
await message.sendMessage('Hello!', 'text');
```

### 📸 Media Messages

#### 🖼️ Images

```javascript
const fs = require('fs');

// Send image from file
const imageBuffer = fs.readFileSync('./path/to/image.jpg');
await message.reply(imageBuffer, 'image');

// Send image with caption
await message.sendMessage(imageBuffer, 'image', { caption: 'Beautiful sunset!' });

// Send image with thumbnail
await message.sendMessage(imageBuffer, 'image', { 
    caption: 'My photo',
    thumbnail: 'https://example.com/thumb.jpg'
});
```

#### 🎥 Videos

```javascript
// Send video file
const videoBuffer = fs.readFileSync('./video.mp4');
await message.reply(videoBuffer, 'video');

// Send video with caption and thumbnail
await message.sendMessage(videoBuffer, 'video', {
    caption: 'Check out this video!',
    thumbnail: 'https://example.com/thumbnail.jpg'
});
```

#### 🎵 Audio

```javascript
// Send audio file
const audioBuffer = fs.readFileSync('./audio.mp3');
await message.reply(audioBuffer, 'audio');
```

#### 🎨 Stickers

```javascript
// Send sticker
const stickerBuffer = fs.readFileSync('./sticker.webp');
await message.reply(stickerBuffer, 'sticker');
```

---

## 🎯 Message Actions

### 😄 React to Messages

```javascript
Module({
    pattern: 'react ?(.*)',
    fromMe: true,
    desc: 'React to a message'
}, async (message, match) => {
    if (!message.reply_message) {
        return await message.reply('Please reply to a message!');
    }
    
    const emoji = match[1] || '👍';
    
    const reactionMessage = {
        react: {
            text: emoji,
            key: {
                remoteJid: message.reply_message.jid,
                id: message.reply_message.id
            }
        }
    };
    
    await message.client.sendMessage(message.jid, reactionMessage);
});
```

### 🗑️ Delete Messages

```javascript
Module({
    pattern: 'delete',
    fromMe: true,
    desc: 'Delete a message'
}, async (message, match) => {
    if (!message.reply_message) {
        return await message.reply('Please reply to a message to delete!');
    }
    
    await message.client.sendMessage(message.jid, { 
        delete: message.quoted.key 
    });
});
```

### ✏️ Edit Messages

```javascript
Module({
    pattern: 'edit ?(.*)',
    fromMe: true,
    desc: 'Edit a message'
}, async (message, match) => {
    if (!match[1]) {
        return await message.reply('Please provide new text!');
    }
    
    if (!message.reply_message || !message.quoted.key.fromMe) {
        return await message.reply('Please reply to your own message!');
    }
    
    await message.edit(match[1], message.jid, message.quoted.key);
});
```

---

## 📡 Event Handlers

### 💭 Listen to All Text Messages

```javascript
Module({
    on: 'text',
    fromMe: false
}, async (message) => {
    // This runs for every text message
    if (message.message.toLowerCase().includes('hello')) {
        await message.reply('Hi there! 👋');
    }
});
```

### 📷 Listen to Media Messages

```javascript
Module({
    on: 'image',
    fromMe: false
}, async (message) => {
    // Runs when someone sends an image
    await message.reply('Nice image! 📸');
});

Module({
    on: 'video',
    fromMe: false
}, async (message) => {
    // Runs when someone sends a video
    await message.reply('Cool video! 🎥');
});
```

### 📥 Download Media

```javascript
Module({
    pattern: 'download',
    fromMe: true,
    desc: 'Download replied media'
}, async (message, match) => {
    if (!message.reply_message) {
        return await message.reply('Please reply to a media message!');
    }
    
    try {
        // Download as buffer
        const buffer = await message.reply_message.download('buffer');
        
        // Download as file (saved to temp folder)
        const filePath = await message.reply_message.download('file');
        
        await message.reply(`Downloaded to: ${filePath}`);
    } catch (error) {
        await message.reply('Failed to download media!');
    }
});
```

---

## 👥 Group Management

For group management, you can access Baileys functions through `message.client`. Here are common group operations:

### 🛡️ Check if User is Admin

```javascript
const { isAdmin } = require('./utils');

Module({
    pattern: 'kick ?(.*)',
    fromMe: false,
    desc: 'Remove member from group'
}, async (message, match) => {
    if (!message.isGroup) {
        return await message.reply('This command only works in groups!');
    }
    
    const isUserAdmin = await isAdmin(message, message.sender);
    if (!isUserAdmin) {
        return await message.reply('You need to be an admin!');
    }
    
    // Group management logic here using message.client
    // Refer to Baileys documentation for specific methods
});
```

### ℹ️ Group Settings Example

```javascript
Module({
    pattern: 'groupinfo',
    fromMe: false,
    desc: 'Get group information'
}, async (message, match) => {
    if (!message.isGroup) {
        return await message.reply('This is not a group!');
    }
    
    try {
        // Use Baileys methods through message.client
        const groupMetadata = await message.client.groupMetadata(message.jid);
        
        let info = `*Group Info:*\n`;
        info += `Name: ${groupMetadata.subject}\n`;
        info += `Members: ${groupMetadata.participants.length}\n`;
        info += `Created: ${new Date(groupMetadata.creation * 1000).toDateString()}\n`;
        
        await message.reply(info);
    } catch (error) {
        await message.reply('Failed to get group info!');
    }
});
```

---

## 📁 File Handling

### 📄 Send Documents

```javascript
Module({
    pattern: 'senddoc ?(.*)',
    fromMe: true,
    desc: 'Send a document'
}, async (message, match) => {
    const fs = require('fs');
    
    try {
        const docBuffer = fs.readFileSync('./document.pdf');
        
        await message.client.sendMessage(message.jid, {
            document: docBuffer,
            mimetype: 'application/pdf',
            fileName: 'document.pdf'
        });
    } catch (error) {
        await message.reply('Failed to send document!');
    }
});
```

### 📋 Handle File Uploads

```javascript
Module({
    pattern: 'fileinfo',
    fromMe: false,
    desc: 'Get file information'
}, async (message, match) => {
    if (!message.reply_message) {
        return await message.reply('Please reply to a file!');
    }
    
    const messageData = message.data.message;
    const messageType = Object.keys(messageData)[0];
    
    if (messageData[messageType].mimetype) {
        const fileInfo = messageData[messageType];
        let info = `*File Info:*\n`;
        info += `Type: ${fileInfo.mimetype}\n`;
        info += `Size: ${fileInfo.fileLength || 'Unknown'} bytes\n`;
        info += `Name: ${fileInfo.fileName || 'Unknown'}\n`;
        
        await message.reply(info);
    } else {
        await message.reply('No file found in the replied message!');
    }
});
```

---

## ✨ Best Practices

### 🚨 1. Error Handling

```javascript
Module({
    pattern: 'example ?(.*)',
    fromMe: false,
    desc: 'Example with error handling'
}, async (message, match) => {
    try {
        // Your code here
        await message.reply('Success!');
    } catch (error) {
        console.error('Plugin error:', error);
        await message.reply('An error occurred while processing your request.');
    }
});
```

### ✅ 2. Input Validation

```javascript
Module({
    pattern: 'calculator (.*)',
    fromMe: false,
    desc: 'Simple calculator'
}, async (message, match) => {
    const expression = match[1];
    
    if (!expression) {
        return await message.reply('Please provide a math expression!');
    }
    
    if (!/^[0-9+\-*/\s().]+$/.test(expression)) {
        return await message.reply('Invalid characters in expression!');
    }
    
    try {
        const result = eval(expression);
        await message.reply(`${expression} = ${result}`);
    } catch (error) {
        await message.reply('Invalid math expression!');
    }
});
```

### ⏱️ 3. Rate Limiting

```javascript
const userCooldowns = new Map();

Module({
    pattern: 'limited ?(.*)',
    fromMe: false,
    desc: 'Rate limited command'
}, async (message, match) => {
    const userId = message.sender;
    const now = Date.now();
    const cooldownTime = 10000; // 10 seconds
    
    if (userCooldowns.has(userId)) {
        const lastUsed = userCooldowns.get(userId);
        const timeLeft = cooldownTime - (now - lastUsed);
        
        if (timeLeft > 0) {
            return await message.reply(`Please wait ${Math.ceil(timeLeft/1000)} seconds before using this command again.`);
        }
    }
    
    userCooldowns.set(userId, now);
    
    // Your command logic here
    await message.reply('Command executed!');
});
```

### ⚡ 4. Async Operations

```javascript
Module({
    pattern: 'longprocess ?(.*)',
    fromMe: false,
    desc: 'Handle long running operations'
}, async (message, match) => {
    // Send immediate response
    const processingMsg = await message.reply('Processing... Please wait.');
    
    try {
        // Simulate long operation
        await new Promise(resolve => setTimeout(resolve, 5000));
        
        // Update the message
        await message.edit('Process completed!', message.jid, processingMsg.key);
    } catch (error) {
        await message.edit('Process failed!', message.jid, processingMsg.key);
    }
});
```

---

## 🚀 Example Plugins

### 🎭 Multi-feature Plugin Example

```javascript
const { Module } = require('../main');
const { isAdmin } = require('./utils');
const fs = require('fs');

// Text command with parameters
Module({
    pattern: 'echo (.*)',
    fromMe: false,
    desc: 'Echo your message',
    type: 'misc'
}, async (message, match) => {
    await message.reply(`You said: ${match[1]}`);
});

// Media download command
Module({
    pattern: 'save',
    fromMe: true,
    desc: 'Save replied media'
}, async (message, match) => {
    if (!message.reply_message) {
        return await message.reply('Reply to a media message!');
    }
    
    try {
        const filePath = await message.download('file');
        await message.reply(`Media saved to: ${filePath}`);
    } catch (error) {
        await message.reply('Failed to save media!');
    }
});

// Group admin command
Module({
    pattern: 'promote',
    fromMe: false,
    desc: 'Promote user to admin'
}, async (message, match) => {
    if (!message.isGroup) return;
    
    const isUserAdmin = await isAdmin(message, message.sender);
    if (!isUserAdmin && !message.fromOwner) {
        return await message.reply('You need admin privileges!');
    }
    
    // Use Baileys methods through message.client for group operations
    // Refer to Baileys documentation for specific implementation
});

// Event handler for auto-responses
Module({
    on: 'text',
    fromMe: false
}, async (message) => {
    if (message.message.toLowerCase() === 'bot') {
        await message.reply('Yes, I am a bot! How can I help you?');
    }
});
```

---

<div align="center">

### 🔗 Additional Resources

For advanced **group management** and **file operations**, refer to the [**Baileys Documentation**](https://github.com/WhiskeySockets/Baileys) as you can access the Baileys client through `message.client`.

---

**Happy Coding! 🎉**

*Made with ❤️ for the Raganork-MD community*

</div>