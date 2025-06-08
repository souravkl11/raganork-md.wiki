# **Just copy this text, and send it to any AIs like ChatGPT, Claude, Gemini etc.. They'll take care of the rest**!
```
# Raganork-MD Plugin Cheat Sheet
## Basic Plugin Structure
const { Module } = require('../main');
Module({
    pattern: 'command ?(.*)',  // Regex pattern
    fromMe: false,            // true = owner only
    desc: 'Command description',
    type: 'misc'             // Category
}, async (message, match) => {
    // Command logic
    await message.reply('Response');
});
## Plugin Options
| Option | Type | Description |
|--------|------|-------------|
| `pattern` | String | Command regex pattern |
| `fromMe` | Boolean | Owner only (true/false) |
| `desc` | String | Help description |
| `type` | String | Category (misc/group/owner/downloader) |
| `on` | String | Event listener (text/image/video) |
## Message Object Properties
message.id           // Message ID
message.jid          // Chat ID
message.sender       // Sender number
message.senderName   // Sender name
message.message      // Text content
message.isGroup      // Group chat boolean
message.fromMe       // From bot boolean
message.fromOwner    // From owner boolean
message.reply_message // Replied message object
message.quoted       // Quoted message data
message.mention      // Mentioned users array
## Sending Messages
// Text
await message.reply('Text');
await message.send('Text without quote');
// Media
await message.reply(buffer, 'image');
await message.reply(buffer, 'video');
await message.reply(buffer, 'audio');
await message.reply(buffer, 'sticker');
// With options
await message.sendMessage(buffer, 'image', { caption: 'Caption' });
## Message Actions
// React
await message.client.sendMessage(message.jid, {
    react: { text: '👍', key: message.quoted.key }
});
// Delete
await message.client.sendMessage(message.jid, { 
    delete: message.quoted.key 
});
// Edit
await message.edit('New text', message.jid, messageKey);
## Event Handlers
// Listen to all text messages
Module({ on: 'text', fromMe: false }, async (message) => {
    if (message.message.includes('keyword')) {
        await message.reply('Auto response');
    }
});
## File Operations
// Download media
const buffer = await message.download('buffer');
const filePath = await message.download('file');
// Send document
await message.client.sendMessage(message.jid, {
    document: buffer,
    mimetype: 'application/pdf',
    fileName: 'file.pdf'
});
## Group Management
// Check if group
if (!message.isGroup) return;
// Get group info
const groupMeta = await message.client.groupMetadata(message.jid);
// Access Baileys client for group operations
// message.client.groupSettingUpdate()
// message.client.groupParticipantsUpdate()
## Common Patterns
### Parameter Command
Module({
    pattern: 'say (.*)',
    fromMe: false,
    desc: 'Repeat text'
}, async (message, match) => {
    if (!match[1]) return await message.reply('Provide text!');
    await message.reply(match[1]);
});
### Media Handler
Module({pattern: 'download',fromMe: true,desc: 'Download media'}, async (message, match) => {
    if (!message.reply_message) return await message.reply('Reply to media!');
    
    try {
        const buffer = await message.download('buffer');
        await message.reply('Downloaded successfully!');
    } catch (error) {
        await message.reply('Download failed!');
}});
### Auto Response
Module({on: 'text',fromMe: false}, async (message) => {
    if (message.message.toLowerCase() === 'hi') {
        await message.reply('Hello!');
    }});
### Rate Limited Command
const cooldowns = new Map();
Module({pattern: 'limited',fromMe: false,desc: 'Rate limited command'}, async (message, match) => {
    const userId = message.sender;
    const now = Date.now();
    const cooldown = 10000; // 10 seconds 
    if (cooldowns.has(userId)) {
        const timeLeft = cooldown - (now - cooldowns.get(userId));
        if (timeLeft > 0) {
            return await message.reply(`Wait ${Math.ceil(timeLeft/1000)}s`);
        }
    }    
    cooldowns.set(userId, now);
    await message.reply('Command executed!');
});
## Error Handling Template
Module({
    pattern: 'command ?(.*)',
    fromMe: false,
    desc: 'Description'
}, async (message, match) => {
    try {
        // Command logic
        await message.reply('Success!');
    } catch (error) {
        console.error('Error:', error);
        await message.reply('Error occurred!');
    }
});
## File Structure
raganork-md/
├── main.js
└── plugins/
    └── your-plugin.js
Access Baileys client via `message.client` for advanced operations
Use this cheat sheet and help me to create a plugin, now ask me, "What plugin do you need?"
```