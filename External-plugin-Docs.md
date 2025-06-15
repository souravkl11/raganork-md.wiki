# Raganork-MD Plugin Development Guide


<div align="center">


![Raganork-MD](https://img.shields.io/badge/Raganork--MD-Plugin%20Guide-blue?style=for-the-badge)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Bot-25D366?style=for-the-badge\&logo=whatsapp)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge\&logo=javascript)


**A comprehensive guide to creating powerful plugins for the Raganork-MD WhatsApp bot**

</div>

---

## Table of Contents

* [Plugin Structure](#plugin-structure)
* [Basic Commands](#basic-commands)
* [Message Object Properties](#message-object-properties)
* [In-chat debugging](#in-chat-debugging)
* [Sending Messages](#sending-messages)
* [Message Actions](#message-actions)
* [Event Handlers](#event-handlers)
* [Group Management](#group-management)
* [File Handling](#file-handling)
* [Best Practices](#best-practices)
* [Example Plugins](#example-plugins)

---

## Plugin Structure

### File Organization

```plaintext
raganork-md/
├── main.js
└── plugins/
    ├── example.js
    ├── downloader.js
    └── group.js
```

### Basic Plugin Template

```js
const { Module } = require('../main');

Module({
    pattern: 'hello ?(.*)',
    fromMe: true,
    desc: 'Says hello',
    type: 'misc'
}, async (message, match) => {
    await message.reply('Hello World!');
});
```

### Plugin Options

| Option    | Type    | Description                     | Example              |
| --------- | ------- | ------------------------------- | -------------------- |
| `pattern` | String  | Regex pattern to match commands | `'hello ?(.*)'`      |
| `fromMe`  | Boolean | Restrict to bot owner only      | `true` / `false`     |
| `desc`    | String  | Command description for help    | `'Downloads videos'` |
| `type`    | String  | Command category                | `'misc'`, `'group'`  |
| `on`      | String  | Event to listen for             | `'text'`, `'image'`  |

---

## Basic Commands

### Simple Text Command

```js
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

### Command with Parameters

```js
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

### Owner-Only Command

```js
Module({
    pattern: 'restart',
    fromMe: true,
    desc: 'Restart the bot',
    type: 'owner'
}, async (message) => {
    await message.reply('Restarting bot...');
    process.exit();
});
```

---

## Message Object Properties

### Basic Properties

```js
message.id
message.jid
message.sender
message.senderName
message.message
message.timestamp
message.isGroup
message.fromMe
message.fromOwner
message.reply_message
message.quoted
message.reply
message.mention
message.button
message.list
```

### Context Example

```js
Module({
    pattern: 'info',
    fromMe: false,
    desc: 'Get message information'
}, async (message) => {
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

## In-chat Debugging

You can test plugin code directly through WhatsApp by using the `>` prefix in a chat with the bot.

For example:

```
> return message.quoted
```

This acts like a JavaScript `eval` and will execute the code inside the bot environment. The return value will be sent back as a message in the form of a string.

Use it to:

* Inspect message or client objects
* Test logic without restarting the bot
* Quickly debug small issues

Be careful with what you run — don’t execute anything that could affect sessions, files, or bot stability.

## Sending Messages

### Text Messages

```js
await message.reply('Hello!');
await message.send('Hello!');
await message.sendMessage('Hello!', 'text');
```

### Media Messages

#### Images

```js
const fs = require('fs');
const image = fs.readFileSync('./path/to/image.jpg');
await message.reply(image, 'image');
await message.sendMessage(image, 'image', { caption: 'Nice pic!' });
```

#### Videos

```js
const video = fs.readFileSync('./video.mp4');
await message.reply(video, 'video');
```

#### Audio

```js
const audio = fs.readFileSync('./audio.mp3');
await message.reply(audio, 'audio');
```

#### Stickers

```js
const sticker = fs.readFileSync('./sticker.webp');
await message.reply(sticker, 'sticker');
```

---

## Message Actions

### React to Messages

```js
Module({
    pattern: 'react ?(.*)',
    fromMe: true,
    desc: 'React to a message'
}, async (message, match) => {
    if (!message.reply_message) return message.reply('Reply to a message!');
    const emoji = match[1] || '👍';
    await message.client.sendMessage(message.jid, {
        react: {
            text: emoji,
            key: { remoteJid: message.reply_message.jid, id: message.reply_message.id }
        }
    });
});
```

### Delete Messages

```js
Module({
    pattern: 'delete',
    fromMe: true,
    desc: 'Delete a message'
}, async (message) => {
    if (!message.reply_message) return message.reply('Reply to a message!');
    await message.client.sendMessage(message.jid, { delete: message.quoted.key });
});
```

### Edit Messages

```js
Module({
    pattern: 'edit ?(.*)',
    fromMe: true,
    desc: 'Edit a message'
}, async (message, match) => {
    if (!match[1]) return message.reply('Provide new text!');
    if (!message.reply_message || !message.quoted.key.fromMe) {
        return message.reply('Reply to your own message!');
    }
    await message.edit(match[1], message.jid, message.quoted.key);
});
```

---

## Event Handlers

### All Text Messages

```js
Module({
    on: 'text',
    fromMe: false
}, async (message) => {
    if (message.message.toLowerCase().includes('hello')) {
        await message.reply('Hi there!');
    }
});
```

### Media Listeners

```js
Module({ on: 'image', fromMe: false }, async (message) => {
    await message.reply('Image received.');
});

Module({ on: 'video', fromMe: false }, async (message) => {
    await message.reply('Video received.');
});
```

### Download Media

```js
Module({
    pattern: 'download',
    fromMe: true,
    desc: 'Download replied media'
}, async (message) => {
    if (!message.reply_message) return message.reply('Reply to media!');
    try {
        const filePath = await message.reply_message.download('file');
        await message.reply(`Saved to: ${filePath}`);
    } catch {
        await message.reply('Download failed!');
    }
});
```

---

## Group Management

### Check Admin

```js
const { isAdmin } = require('./utils');

Module({
    pattern: 'kick ?(.*)',
    fromMe: false,
    desc: 'Remove member from group'
}, async (message) => {
    if (!message.isGroup) return message.reply('Use in a group only!');
    const isUserAdmin = await isAdmin(message, message.sender);
    if (!isUserAdmin) return message.reply('You need admin rights!');
});
```

### Group Info

```js
Module({
    pattern: 'groupinfo',
    fromMe: false,
    desc: 'Get group information'
}, async (message) => {
    if (!message.isGroup) return message.reply('Not a group!');
    try {
        const meta = await message.client.groupMetadata(message.jid);
        const info = `*Group Info:*\nName: ${meta.subject}\nMembers: ${meta.participants.length}\nCreated: ${new Date(meta.creation * 1000).toDateString()}`;
        await message.reply(info);
    } catch {
        await message.reply('Failed to get group info.');
    }
});
```

---

## File Handling

### Send Documents

```js
Module({
    pattern: 'senddoc ?(.*)',
    fromMe: true,
    desc: 'Send a document'
}, async (message) => {
    const fs = require('fs');
    const doc = fs.readFileSync('./document.pdf');
    await message.client.sendMessage(message.jid, {
        document: doc,
        mimetype: 'application/pdf',
        fileName: 'document.pdf'
    });
});
```

### File Info

```js
Module({
    pattern: 'fileinfo',
    fromMe: false,
    desc: 'Get file information'
}, async (message) => {
    if (!message.reply_message) return message.reply('Reply to a file!');
    const msg = message.data.message;
    const type = Object.keys(msg)[0];
    const file = msg[type];
    if (file.mimetype) {
        let info = `*File Info:*\nType: ${file.mimetype}\nSize: ${file.fileLength || 'Unknown'}\nName: ${file.fileName || 'Unknown'}`;
        await message.reply(info);
    } else {
        await message.reply('No file found.');
    }
});
```

---

## Best Practices

### 1. Error Handling

```js
try {
    // Your logic
    await message.reply('Success!');
} catch (error) {
    console.error(error);
    await message.reply('An error occurred.');
}
```

### 2. Input Validation

```js
if (!/^[0-9+\-*/\s().]+$/.test(expression)) {
    return await message.reply('Invalid expression!');
}
```

### 3. Rate Limiting

```js
const cooldown = new Map();

Module({
    pattern: 'limited ?(.*)',
    fromMe: false,
    desc: 'Rate-limited command'
}, async (message) => {
    const id = message.sender;
    const now = Date.now();
    const delay = 10000;

    if (cooldown.has(id) && now - cooldown.get(id) < delay) {
        return message.reply('Wait a bit before using again.');
    }

    cooldown.set(id, now);
    await message.reply('Executed!');
});
```

### 4. Async Operations

```js
const msg = await message.reply('Working...');
await new Promise(r => setTimeout(r, 5000));
await message.edit('Done!', message.jid, msg.key);
```

---

## Example Plugins

```js
// Echo
Module({
    pattern: 'echo (.*)',
    fromMe: false,
    desc: 'Echo message'
}, async (message, match) => {
    await message.reply(`You said: ${match[1]}`);
});

// Save media
Module({
    pattern: 'save',
    fromMe: true,
    desc: 'Save replied media'
}, async (message) => {
    if (!message.reply_message) return message.reply('Reply to media!');
    const filePath = await message.download('file');
    await message.reply(`Saved to: ${filePath}`);
});
```

---

<div align="center">

### Additional Resources

For advanced operations, refer to the [Baileys Documentation](https://github.com/WhiskeySockets/Baileys/blob/master/README.md) — accessible via `message.client`.

---

**Happy coding!**
*For the Raganork-MD developer community*

</div>
