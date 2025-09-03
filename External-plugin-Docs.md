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
* [Bot Management](#bot-management)
* [Group Management](#group-management)
* [File Handling](#file-handling)
* [Streams vs Buffers](#streams-vs-buffers)
* [Converters & Utilities](#converters--utilities)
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
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'hello ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Says hello',
    type: 'misc'
}, async (message, match) => {
    await message.sendReply('Hello World!');
});
```

### Plugin Options

| Option    | Type    | Description                     | Example              |
| --------- | ------- | ------------------------------- | -------------------- |
| `pattern` | String  | Regex pattern to match commands | `'hello ?(.*)'`      |
| `fromMe`  | Boolean | Restrict to bot owner only      | `true` / `false`     |
| `desc`    | String  | Command description for help    | `'Downloads videos'` |
| `type`    | String  | Command category                | `'misc'`, `'group'`  |
| `on`      | String  | Event to listen for             | `'text'`, `'image'`, `'start'`  |
| `use`     | String  | Usage category for permissions  | `'owner'`, `'group'`, `'utility'` |
| `handler` | Boolean | Use command prefix              | `true` / `false`     |

---

### Dynamic fromMe Configuration

To make plugins work in both public and private modes, avoid hardcoding `fromMe` to `true` or `false`. Instead, set it dynamically based on the bot's mode:

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';
```

Then use `fromMe: isPrivateBot` in your modules. This allows the plugin to work for everyone in public mode and only for the owner in private mode.

**Note:** Only use hardcoded `fromMe: true` for owner-only features like restarts, configurations, or anti-features.

---

## Basic Commands

### Simple Text Command

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'ping',
    fromMe: isPrivateBot,
    desc: 'Check bot response time',
    type: 'misc'
}, async (message, match) => {
    const start = Date.now();
    const sent = await message.sendReply('Pinging...');
    const end = Date.now();

    await message.edit(`Pong! ${end - start}ms`, message.jid, sent.key);
});
```

### Command with Parameters

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'say ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Repeat your message',
    type: 'misc'
}, async (message, match) => {
    const text = match[1];
    if (!text) return await message.sendReply('Please provide text to repeat!');
    await message.sendReply(text);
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
    await message.sendReply('Restarting bot...');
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
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'info',
    fromMe: isPrivateBot,
    desc: 'Get message information'
}, async (message) => {
    let info = `*Message Info:*\n`;
    info += `Chat: ${message.isGroup ? 'Group' : 'Private'}\n`;
    info += `Sender: ${message.senderName}\n`;
    info += `From Owner: ${message.fromOwner}\n`;
    if (message.reply_message) {
        info += `Replying to: ${message.reply_message.senderName}\n`;
    }
    await message.sendReply(info);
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
* Access real-time bot state

### Examples:

```
> return message.sender
> return Object.keys(message)
> return config.MODE
> return process.uptime()
```

### Advanced Debugging:

```
> return JSON.stringify(message.data, null, 2)
> return await message.client.groupMetadata(message.jid)
```

Be careful with what you run — don’t execute anything that could affect sessions, files, or bot stability.

## Sending Messages

### Text Messages

```js
await message.sendReply('Hello!');
await message.send('Hello!');
await message.sendMessage('Hello!', 'text');
```

### Media Messages

#### Images (Recommended: Using Streams)

```js
const fs = require('fs');

// ✅ Preferred: Using streams (memory efficient)
const imageStream = fs.createReadStream('./path/to/image.jpg');
await message.client.sendMessage(message.jid, {
    image: { stream: imageStream },
    caption: 'Nice pic!'
});

// ❌ Avoid: Using buffers (memory intensive for large files)
// const image = fs.readFileSync('./path/to/image.jpg');
// await message.reply(image, 'image');
```

#### Videos (Recommended: Using Streams)

```js
// ✅ Preferred: Using streams
const videoStream = fs.createReadStream('./video.mp4');
await message.client.sendMessage(message.jid, {
    video: { stream: videoStream },
    caption: 'Check this out!'
});

// ❌ Avoid: Loading entire video into memory
// const video = fs.readFileSync('./video.mp4');
// await message.reply(video, 'video');
```

#### Audio (Recommended: Using Streams)

```js
// ✅ Preferred: Using streams
const audioStream = fs.createReadStream('./audio.mp3');
await message.client.sendMessage(message.jid, {
    audio: { stream: audioStream },
    mimetype: 'audio/mp4'
});
```

#### Stickers (Recommended: Using Streams)

```js
// ✅ Preferred: Using streams
const stickerStream = fs.createReadStream('./sticker.webp');
await message.client.sendMessage(message.jid, {
    sticker: { stream: stickerStream }
});
```

---

## Message Actions

### React to Messages

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'react ?(.*)',
    fromMe: isPrivateBot,
    desc: 'React to a message'
}, async (message, match) => {
    if (!message.reply_message) return message.sendReply('Reply to a message!');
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
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'delete',
    fromMe: isPrivateBot,
    desc: 'Delete a message'
}, async (message) => {
    if (!message.reply_message) return message.sendReply('Reply to a message!');
    await message.client.sendMessage(message.jid, { delete: message.quoted.key });
});
```

### Edit Messages

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'edit ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Edit a message'
}, async (message, match) => {
    if (!match[1]) return message.sendReply('Provide new text!');
    if (!message.reply_message || !message.quoted.key.fromMe) {
        return message.sendReply('Reply to your own message!');
    }
    await message.edit(match[1], message.jid, message.quoted.key);
});
```

---

## Event Handlers

### All Text Messages

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    on: 'text',
    fromMe: isPrivateBot
}, async (message) => {
    if (message.message.toLowerCase().includes('hello')) {
        await message.sendReply('Hi there!');
    }
});
```

### Bot Startup Event

```js
Module({
    on: 'start'
}, async (client) => {
    console.log('Bot has started successfully!');
    
    // Initialize your plugin data
    await initializeDatabase();
    
    // Send startup notification to owner
    const ownerJid = config.SUDO.split(',')[0] + '@s.whatsapp.net';
    await client.sendMessage(ownerJid, {
        text: '🤖 My Plugin initialized successfully!'
    });
});
```

### Group Updates

```js
Module({
    on: 'group-update'
}, async (update) => {
    if (update.action === 'add') {
        const welcomeMsg = `Welcome to the group! 👋`;
        await update.client.sendMessage(update.jid, { text: welcomeMsg });
    }
});
```

### Available Event Types

| Event Type | Description | Usage |
|------------|-------------|-------|
| `'start'` | Bot startup/connection | Initialization tasks |
| `'text'` | Any text message | Message filtering, auto-responses |
| `'image'` | Image messages | Image processing, analysis |
| `'video'` | Video messages | Video processing |
| `'audio'` | Audio messages | Audio processing |
| `'document'` | Document files | File handling |
| `'sticker'` | Sticker messages | Sticker management |
| `'button'` | Button interactions | Interactive menus |
| `'group-update'` | Group changes | Welcome/goodbye messages |
| `'message'` | All message types | Universal handlers |

### Media Listeners

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({ on: 'image', fromMe: isPrivateBot }, async (message) => {
    await message.reply('Image received.');
});

Module({ on: 'video', fromMe: isPrivateBot }, async (message) => {
    await message.reply('Video received.');
});
```

### Download Media

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'download',
    fromMe: isPrivateBot,
    desc: 'Download replied media'
}, async (message) => {
    if (!message.reply_message) return message.sendReply('Reply to media!');
    try {
        const filePath = await message.reply_message.download('file');
        await message.sendReply(`Saved to: ${filePath}`);
    } catch {
        await message.sendReply('Download failed!');
    }
});
```

---

## Bot Management

### Variable Management

```js
const { setVar } = require('./manage');

Module({
    pattern: 'setmyvar ?(.*)',
    fromMe: true,
    desc: 'Set a custom variable'
}, async (message, match) => {
    const [key, value] = match[1].split('=');
    if (!key || !value) return message.sendReply('Use: setmyvar KEY=VALUE');
    
    await setVar(key.trim(), value.trim(), message);
});
```

### Anti-Delete Configuration

```js
Module({
    pattern: 'antidelete ?(.*)',
    fromMe: true,
    desc: 'Configure anti-delete feature'
}, async (message, match) => {
    const option = match[1]?.toLowerCase();
    
    if (option === 'off') {
        await setVar('ANTI_DELETE', 'off');
        return message.sendReply('Anti-delete disabled ❌');
    }
    
    if (option === 'chat' || option === 'sudo') {
        await setVar('ANTI_DELETE', option);
        return message.sendReply(`Anti-delete set to ${option} ✅`);
    }
    
    return message.sendReply('Use: antidelete chat|sudo|off');
});
```

### Command Toggle

```js
Module({
    pattern: 'toggle ?(.*)',
    fromMe: true,
    desc: 'Enable/disable commands'
}, async (message, match) => {
    const command = match[1];
    if (!command) return message.sendReply('Specify a command to toggle');
    
    // Toggle logic here
    await message.sendReply(`Command ${command} toggled`);
});
```

---

## Group Management

### Check Admin

```js
const { isAdmin } = require('./utils');
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'kick ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Remove member from group'
}, async (message) => {
    if (!message.isGroup) return message.sendReply('Use in a group only!');
    const isUserAdmin = await isAdmin(message, message.sender);
    if (!isUserAdmin) return message.sendReply('You need admin rights!');
});
```

### Group Info

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'groupinfo',
    fromMe: isPrivateBot,
    desc: 'Get group information'
}, async (message) => {
    if (!message.isGroup) return message.sendReply('Not a group!');
    try {
        const meta = await message.client.groupMetadata(message.jid);
        const info = `*Group Info:*\nName: ${meta.subject}\nMembers: ${meta.participants.length}\nCreated: ${new Date(meta.creation * 1000).toDateString()}`;
        await message.sendReply(info);
    } catch {
        await message.sendReply('Failed to get group info.');
    }
});
```

---

## File Handling

### Send Documents

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'senddoc ?(.*)',
    fromMe: isPrivateBot,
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
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'fileinfo',
    fromMe: isPrivateBot,
    desc: 'Get file information'
}, async (message) => {
    if (!message.reply_message) return message.sendReply('Reply to a file!');
    const msg = message.data.message;
    const type = Object.keys(msg)[0];
    const file = msg[type];    if (file.mimetype) {
        let info = `*File Info:*\nType: ${file.mimetype}\nSize: ${file.fileLength || 'Unknown'}\nName: ${file.fileName || 'Unknown'}`;
        await message.sendReply(info);
    } else {
        await message.sendReply('No file found.');
    }
});
```

---

## Streams vs Buffers

When working with media files in Raganork-MD, it's crucial to understand the difference between using streams and buffers, especially for performance and memory management.

### Why Use Streams Over Buffers?

#### ✅ **Streams (Recommended)**
- **Memory Efficient**: Process files without loading them entirely into memory
- **Better Performance**: Especially for large files (videos, audio, documents)
- **Scalable**: Can handle multiple large files simultaneously
- **Faster Processing**: Start sending data immediately as it's read

#### ❌ **Buffers (Avoid for Large Files)**
- **Memory Intensive**: Loads entire file into RAM
- **Performance Issues**: Can cause memory errors with large files
- **Blocking**: Must wait for entire file to load before processing

### When to Use Each Approach

| Use Case | Recommended Approach | Reason |
|----------|---------------------|--------|
| Large media files (>5MB) | Streams | Memory efficiency |
| Video files | Streams | Prevent memory overflow |
| Audio files | Streams | Better performance |
| Images for processing | Small buffer (header only) | Need to analyze content |
| Text files (<1MB) | Buffer | Fast access to content |
| File type detection | Small buffer (4KB) | Only need file header |

### Stream Implementation Examples

```js
// ✅ Sending media with streams
const fs = require('fs');

// For videos
const videoStream = fs.createReadStream('./video.mp4');
await message.client.sendMessage(message.jid, {
    video: { stream: videoStream },
    caption: 'Video sent efficiently!'
});

// For documents
const docStream = fs.createReadStream('./document.pdf');
await message.client.sendMessage(message.jid, {
    document: { stream: docStream },
    fileName: 'document.pdf',
    mimetype: 'application/pdf'
});

// For images
const imageStream = fs.createReadStream('./image.jpg');
await message.client.sendMessage(message.jid, {
    image: { stream: imageStream },
    caption: 'Image sent via stream!'
});
```

### Safe Buffer Usage (When Necessary)

```js
// ✅ Good: Small buffer for file type detection
const fs = require('fs');
const fileType = require('file-type');

const smallBuffer = fs.readFileSync(filePath, { start: 0, end: 4100 });
const detectedType = await fileType.fromBuffer(smallBuffer);

// Then use stream for actual sending
const stream = fs.createReadStream(filePath);
await message.client.sendMessage(message.jid, {
    document: { stream: stream },
    fileName: `file.${detectedType.ext}`,
    mimetype: detectedType.mime
});
```

### URL Downloads with Streams

```js
// ✅ Direct streaming from URL
const axios = require('axios');

const response = await axios.get(url, { responseType: 'stream' });
await message.client.sendMessage(message.jid, {
    document: { stream: response.data },
    fileName: 'downloaded-file.pdf'
});

// ❌ Avoid: Buffering entire download
// const response = await axios.get(url, { responseType: 'arraybuffer' });
// const buffer = Buffer.from(response.data); // Memory intensive!
```

---

## Converters & Utilities

### Media to Document Conversion (Stream-based)

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'doc ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Convert media to document format'
}, async (message, match) => {
    if (!message.reply_message) {
        return message.sendReply('Reply to a media file!');
    }
    
    try {
        // ✅ Preferred: Use stream for large files
        const filePath = await message.reply_message.download();
        const fs = require('fs');
        const fileType = require('file-type');
        
        // Get file type by reading a small buffer for detection
        const buffer = fs.readFileSync(filePath, { start: 0, end: 4100 });
        const detectedType = await fileType.fromBuffer(buffer);
        
        const randomHash = Math.random().toString(36).substring(2, 8);
        let fileName = match[1] || `converted_file_${randomHash}`;
        
        if (detectedType && !match[1]) {
            fileName = `converted_file_${randomHash}.${detectedType.ext}`;
        }
        
        // Use stream to send the file
        const stream = fs.createReadStream(filePath);
        await message.client.sendMessage(message.jid, {
            document: { stream: stream },
            fileName: fileName,
            mimetype: detectedType?.mime || 'application/octet-stream'
        });
        
        // Clean up temporary file
        fs.unlinkSync(filePath);
    } catch (error) {
        await message.sendReply('Conversion failed!');
    }
});
```

### URL File Downloader (Stream-based)

```js
const axios = require('axios');
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'upload ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Download file from URL'
}, async (message, match) => {
    let url = match[1] || (message.reply_message ? message.reply_message.text : '');
    
    const urlMatch = url.match(/https?:\/\/[^\s]+/);
    if (urlMatch) url = urlMatch[0];
    
    if (!url || !url.startsWith('http')) {
        return message.sendReply('Please provide a valid URL!');
    }
    
    try {
        await message.sendReply('Downloading...');
        
        // ✅ Preferred: Use stream for direct download without buffering
        const response = await axios.get(url, {
            responseType: 'stream',
            timeout: 60000
        });
        
        // Extract filename from URL or generate one
        const urlPath = new URL(url).pathname;
        const randomHash = Math.random().toString(36).substring(2, 8);
        let fileName = urlPath.split('/').pop() || `downloaded_file_${randomHash}`;
        
        // Send directly as stream without buffering entire file
        await message.client.sendMessage(message.jid, {
            document: { stream: response.data },
            fileName: fileName,
            mimetype: 'application/octet-stream',
            caption: `Downloaded from: ${url}`
        });
    } catch (error) {
        await message.sendReply('Download failed!');
    }
});
```

### Audio Processing

```js
const ffmpeg = require('fluent-ffmpeg');
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'slow ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Make audio slower'
}, async (message, match) => {
    if (!message.reply_message?.audio) {
        return message.sendReply('Reply to an audio file!');
    }
    
    try {
        const savedFile = await message.reply_message.download();
        
        ffmpeg(savedFile)
            .audioFilter("atempo=0.5")
            .outputOptions(["-y", "-af", "asetrate=44100*0.9"])
            .save("./temp/slow.mp3")
            .on('end', async () => {
                await message.client.sendMessage(message.jid, {
                    audio: fs.readFileSync('./temp/slow.mp3'),
                    mimetype: 'audio/mp4',
                    ptt: false
                });
            });
    } catch (error) {
        await message.sendReply('Processing failed!');
    }
});
```

---

## Best Practices

### 1. Error Handling

```js
try {
    // Your logic
    await message.sendReply('Success!');
} catch (error) {
    console.error(error);
    await message.sendReply('An error occurred.');
}
```

### 2. Input Validation

```js
if (!/^[0-9+\-*/\s().]+$/.test(expression)) {
    return await message.sendReply('Invalid expression!');
}
```

### 3. Rate Limiting

```js
const cooldown = new Map();
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

Module({
    pattern: 'limited ?(.*)',
    fromMe: isPrivateBot,
    desc: 'Rate-limited command'
}, async (message) => {
    const id = message.sender;
    const now = Date.now();
    const delay = 10000;

    if (cooldown.has(id) && now - cooldown.get(id) < delay) {
        return message.sendReply('Wait a bit before using again.');
    }

    cooldown.set(id, now);
    await message.sendReply('Executed!');
});
```

### 4. Async Operations & Loading States

```js
const msg = await message.sendReply('Working...');
await new Promise(r => setTimeout(r, 5000));
await message.edit('Done!', message.jid, msg.key);
```

### 5. Environment Variables

```js
// Use environment variables for sensitive data
const API_KEY = process.env.MY_API_KEY;
if (!API_KEY) {
    return message.sendReply('API key not configured!');
}
```

### 6. Memory Management & Stream Usage

```js
// ✅ Preferred: Use streams for large files to avoid memory issues
const fs = require('fs');
const stream = fs.createReadStream('./large-file.mp4');
await message.client.sendMessage(message.jid, {
    video: { stream: stream },
    caption: 'Large video sent efficiently!'
});

// ❌ Avoid: Loading large files into memory as buffers
// const largeFile = fs.readFileSync('./large-file.mp4'); // Can cause memory issues!

// Clear large objects after use
let largeData = await processLargeFile();
await message.reply('Processing complete');
largeData = null; // Free memory
```

### 7. Streaming vs Buffering Best Practices

```js
// ✅ For large media files, always use streams
const sendLargeMedia = async (filePath, type) => {
    const stream = fs.createReadStream(filePath);
    await message.client.sendMessage(message.jid, {
        [type]: { stream: stream }
    });
};

// ✅ For small text files or when you need to process content
const processSmallFile = async (filePath) => {
    const buffer = fs.readFileSync(filePath);
    const processedContent = await processBuffer(buffer);
    return processedContent;
};

// ✅ Use streams for downloads from URLs too
const axios = require('axios');
const downloadAndSend = async (url) => {
    const response = await axios.get(url, { responseType: 'stream' });
    await message.client.sendMessage(message.jid, {
        document: { stream: response.data },
        fileName: 'downloaded-file.pdf'
    });
};
```

### 8. Startup Event Best Practices

```js
Module({
    on: 'start'
}, async (client) => {
    // ✅ Good - lightweight initialization
    console.log('Plugin loaded');
    
    // ✅ Good - async heavy operations
    setTimeout(async () => {
        await initializeDatabase();
        await loadConfiguration();
    }, 1000);
    
    // ❌ Avoid - blocking operations
    // await heavyOperation(); // This blocks bot startup
});
```

---

## Example Plugins

```js
const config = require('../config');
const isPrivateBot = config.MODE !== 'public';

// Echo
Module({
    pattern: 'echo (.*)',
    fromMe: isPrivateBot,
    desc: 'Echo message'
}, async (message, match) => {
    await message.sendReply(`You said: ${match[1]}`);
});

// Plugin startup notification
Module({
    on: 'start'
}, async (client) => {
    console.log('🔥 Bot started: detected by awesome plugin!');
});

// Auto-convert images to documents (using streams)
Module({
    on: 'image',
    fromMe: isPrivateBot
}, async (message) => {
    if (message.message.includes('#doc')) {
        // ✅ Use stream for better memory management
        const filePath = await message.download();
        const fs = require('fs');
        const stream = fs.createReadStream(filePath);
        
        await message.client.sendMessage(message.jid, {
            document: { stream: stream },
            fileName: 'image.jpg',
            mimetype: 'image/jpeg'
        });
        
        // Clean up temporary file
        fs.unlinkSync(filePath);
    }
});

// Save media with auto-naming (using streams)
Module({
    pattern: 'save',
    fromMe: isPrivateBot,
    desc: 'Save replied media'
}, async (message) => {
    if (!message.reply_message) return message.sendReply('Reply to media!');
    
    // ✅ Use stream for efficient media handling
    const filePath = await message.reply_message.download();
    const fs = require('fs');
    const hash = Math.random().toString(36).substring(2, 8);
    const stream = fs.createReadStream(filePath);
    
    await message.client.sendMessage(message.jid, {
        document: { stream: stream },
        fileName: `saved_${hash}`,
        caption: 'Media saved as document ✅'
    });
    
    // Clean up temporary file
    fs.unlinkSync(filePath);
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
