# Raganork-MD Plugin Development Guide

A practical guide to developing plugins for the Raganork-MD WhatsApp
bot.

Raganork-MD plugins are single CommonJS JavaScript files that add
commands or listeners to the bot.

## 1. Getting Started

### What you'll need

-   Basic knowledge of JavaScript and Node.js.
-   Familiarity with CommonJS (`require`).
-   A running Raganork-MD bot instance.
-   An understanding of the bot's command and message handling system.

### Plugin structure

A plugin consists of a single JavaScript file. The bot loads it
dynamically when installed.

Plugins are installed by sending the following command to the bot:

``` text
.install <url>
```

The URL should point directly to the raw JavaScript file, usually hosted
on GitHub Gist.

### Before you start

Consider the following before implementing your plugin:

-   **Access:** Should the command be available only to the owner or to
    everyone?
-   **Storage:** Does the plugin need to remember data between restarts?
-   **External APIs:** Does the functionality depend on an external
    service?

------------------------------------------------------------------------

## 2. Important Rules

These rules are essential for ensuring that plugins work correctly and
do not interfere with the bot.

### R1. The first `pattern` line determines the filename

The installer identifies the plugin filename using the first `pattern`
declaration it finds.

The first pattern must follow this exact format, on a single line:

``` js
pattern: "dice ?(.*)",
```

The first word must contain only lowercase letters, digits, hyphens or
underscores.

Valid:

``` js
pattern: "dice ?(.*)",
pattern: "dice",
```

Invalid:

``` js
pattern: "dice(.*)",
pattern: "(dice|roll)",
```

Do not place another `pattern: "...",` declaration in a comment before
the actual command.

Every plugin must have at least one command with a `pattern`, even if
its primary functionality is implemented through listeners.

### R2. Avoid existing plugin filenames

The installer overwrites `plugins/<name>.js` when installing a plugin.

Never use the name of an existing built-in plugin, as this could
overwrite its functionality.

Reserved filenames:

``` text
afk autodl autovv chatbot commands converters external-plugin
fancy filter group-updates group manage media mention message-stats
pdf restart schedule social take test updater wamsg warn welcome youtube
```

### R3. Avoid command name collisions

Commands are matched using prefix-based regular expressions without an
end anchor.

For example:

-   `ping` also matches `.pingall`.
-   `pin` can interfere with `.ping`.

Your command name must not start with an existing command name, and an
existing command name must not start with yours.

Existing command names:

``` text
add afk age ai alive allvar antibot antidelete antidemote antifake antilink antipromote
antispam antiword attp autodl automute autounmute autovv avmix bass black block callreject
cancel chatbot circle clear cntd common compress delete delfilter delsudo delvar demote diff
doc edit fancy fb filter filterhelp filters find flip forward games gdesc getjids getmute
getstick getsudo getvar gif glock gname goodbye gpp gstatus gunlock ig img inactive info
insta install interp invite jid join kick language leave list mem mention menu mode mp3 mp4
msgs mute pdf pdm photo ping pinterest platform play plugin pp promote pupdate quoted react
reboot reload remove requests resetwarn resize restart retry revoke rmwarn rotate schedule
scheduled send setalive setenv setimage setinfo setname setowner setsudo settings setvar
setwarnlimit slow slowmo song sped spotify square stickcmd sticker story tag take testalive
testfilter testgoodbye testwelcome tiktok toggle togglefilter trim tts unblock unmute unstick
update upload uptime url users video vmix vv warn warnings warnlist warnstats welcome yta
yts ytv
```

For example:

-   `imginfo` is invalid because `img` already exists.
-   `quote` is invalid because `quoted` already exists.
-   `addnote` is invalid because `add` already exists.

The same rule applies between commands within your own plugin.

**Recommendation:** Use one command with subcommands instead of
registering several commands with similar names.

Example:

``` text
.note add
.note del
.note list
```

### R4. Command names must be lowercase

The bot lowercases the first letters of incoming messages before
matching.

Regular expressions are case-sensitive, so command patterns should use
lowercase names.

### R5. Use only available packages

Plugins cannot install additional npm packages independently.

The following packages are available:

``` text
axios
cheerio
jimp (0.16)
fluent-ffmpeg
file-type
node-cron
node-cache
sequelize
youtube-sr
google-tts-api
node-webpmux
browser-id3-writer
image-to-pdf
```

Node.js built-in modules and the global `fetch` API are also available.

**Performance consideration:** Require large packages such as `jimp`,
`fluent-ffmpeg` and `cheerio` inside the handler that uses them, rather
than at the top of the file. This avoids unnecessary memory consumption
when the bot starts.

### R6. Do not directly require Baileys

Never use:

``` js
require("baileys");
require("@whiskeysockets/baileys");
```

Baileys is an ES module, so requiring it directly will fail.

Use the connected socket:

``` js
message.client
```

If you need Baileys functions, load the module through the provided
helper:

``` js
const { loadBaileys } = require("../core/helpers");
const baileys = await loadBaileys();
```

### R7. Avoid private modules and process termination

Never use:

``` js
require("../core/private");
process.exit();
```

Plugins should not depend on private internal modules or terminate the
bot process.

### R8. Read configuration inside handlers

Configuration values may change while the bot is running and may differ
between WhatsApp accounts.

Always read configuration inside the command or listener handler.

Incorrect:

``` js
const mode = config.MODE;
```

Also avoid:

``` js
fromMe: config.MODE !== "public"
```

Read the current configuration when the handler executes.

### R9. Listeners must ignore the bot's own messages

Listeners such as `on: "text"` and `on: "message"` receive messages sent
by the bot as well.

Start listeners with:

``` js
if (message.fromBot) return;
```

`message.fromBot` is also true when the owner sends messages through
WhatsApp Web or Desktop. This is expected behavior.

If a listener must never respond to messages from the owner's account,
use:

``` js
if (message.fromMe) return;
```

This is particularly useful for automatic responders.

### R10. Commands cannot wait for another command

Commands within a chat execute one at a time.

A command that waits for another command from the same chat will block
indefinitely.

For multi-step interactions, use:

-   A `Map` to store temporary conversation state.
-   An `on: "text"` listener to receive subsequent messages.

See Example 4 in Section 8.

### R11. A JID is not necessarily a phone number

WhatsApp may identify users using IDs such as:

``` text
1234567890@lid
```

The digits in a LID are not necessarily the user's phone number.

Always:

-   Compare JIDs as complete strings.
-   Avoid constructing JIDs from phone numbers unless the user
    explicitly provided that number.
-   Use the supplied JID when mentioning users.

### R12. Use only documented internal paths

Internal files under `core/` may change between bot versions.

Use only the paths documented in Section 7.

Newer modules mentioned in Section 6 may not exist in older bot
versions. Load them using `try/catch` to maintain compatibility.

### R13. Respect security and privacy

Plugins have extensive access to the owner's WhatsApp account and the
bot server.

Follow these security practices:

-   Send data only to the external API required by the plugin.
-   Never access or transmit `config.SESSION`.
-   Never access or transmit `config.DATABASE_URL`.
-   Never read environment variables or session tables.
-   Never use `eval` or execute shell commands using message text.

------------------------------------------------------------------------

## 3. Registering Commands and Listeners

All plugins use the `Module` function exported by `../main`.

### Basic command registration

``` js
const { Module } = require("../main");

Module(
  {
    pattern: "dice ?(.*)",
    desc: "Roll a dice",
    usage: ".dice 20",
    use: "fun",
  },
  async (message, match) => {
    await message.sendReply("...");
  }
);
```

### Command options

  -----------------------------------------------------------------------
  Option                              Description
  ----------------------------------- -----------------------------------
  `pattern`                           Regular expression used to match
                                      the command, without the prefix.

  `fromMe`                            Controls who can use the command.

  `desc`                              Command description displayed in
                                      `.list`.

  `usage`                             Example usage displayed in `.list`.

  `use`                               Category of the command, such as
                                      `group`, `utility`, `download`,
                                      `fun` or `owner`.

  `warn`                              Additional warning information
                                      displayed in `.list`.

  `on`                                Registers the module as a listener.

  `excludeFromCommands`               When `true`, hides the command from
                                      `.list`.

  `handler`                           When `false`, prevents automatic
                                      prefix addition. Anchor the pattern
                                      manually using `^`.
  -----------------------------------------------------------------------

### Understanding `pattern`

The bot automatically adds the command prefix, which is `.` by default
but can be changed by the owner.

For example:

``` js
pattern: "dice ?(.*)"
```

The following command:

``` text
.dice 20
```

Produces:

``` js
match[1] // "20"
```

The expression `?` makes the preceding space optional.

Only the `s` regular expression flag is supported.

### Understanding `fromMe`

  Value     Access
  --------- -----------------------------------
  `true`    Owner and sudo users only.
  `false`   Everyone, regardless of bot mode.
  Omitted   Follows the bot's current mode.

When omitted:

-   `private` mode: owner only.
-   `public` mode: everyone.

Use `true` for commands that modify settings or perform owner-level
operations.

### Listeners

Listeners execute automatically when the corresponding event occurs.

  -----------------------------------------------------------------------
  `on` value              Trigger                 Handler argument
  ----------------------- ----------------------- -----------------------
  `"text"`                Every message           `(message)`
                          containing text,        
                          including image and     
                          video captions.         

  `"message"`             Every message,          `(message)`
                          regardless of type.     

  `"group-update"`        Group member joins,     `(update)`
                          leaves, gets promoted   
                          or demoted.             
  -----------------------------------------------------------------------

For group updates, the `update` object contains:

  Property               Description
  ---------------------- -----------------------------------------------
  `update.jid`           Group JID.
  `update.action`        `add`, `remove`, `promote` or `demote`.
  `update.from`          User who performed the action; may be `null`.
  `update.participant`   Array of affected participants.

Each participant should be accessed using:

``` js
const id = p.id || p;
```

Always check that a valid action exists:

``` js
if (!update.action) return;
```

### Unsupported listener types

Do not use:

``` js
on: "image"
on: "photo"
on: "video"
on: "button"
on: "start"
```

For media messages, use `on: "message"` and inspect the raw message
object:

``` js
message.data.message.imageMessage
message.data.message.videoMessage
message.data.message.stickerMessage
message.data.message.audioMessage
message.data.message.documentMessage
```

**Important listener considerations:**

-   Do not use `match` inside listeners.
-   Listeners are not queued and execute for every incoming message.
-   Return early for messages that are not relevant.
-   Wrap listener implementations in `try/catch` to prevent repeated
    errors from flooding the logs.

------------------------------------------------------------------------

## 4. Understanding the Message Object

The `message` object contains information about the incoming WhatsApp
message, its sender, the chat and the connected socket.

### Available properties

  -----------------------------------------------------------------------
  Property                            Description
  ----------------------------------- -----------------------------------
  `message.jid`                       Chat JID. Groups use `...@g.us`;
                                      private chats use another JID
                                      format.

  `message.sender`                    Sender's JID.

  `message.senderName`                Sender's WhatsApp display name.

  `message.isGroup`                   Whether the message originated from
                                      a group.

  `message.fromMe`                    Whether the message was sent from
                                      the bot's own account.

  `message.fromBot`                   Whether the message originated from
                                      a bot program, including this bot.

  `message.fromOwner`                 Whether the sender is the owner or
                                      a sudo user.

  `message.text`                      Text content. Returns `""`
                                      otherwise.

  `message.mention`                   Array of mentioned JIDs, or `null`.

  `message.id`                        Message ID.

  `message.timestamp`                 Message timestamp in seconds.

  `message.data`                      Raw Baileys message containing
                                      `key`, `message` and `pushName`.

  `message.client`                    Connected Baileys socket for the
                                      receiving WhatsApp account.

  `message.reply_message`             Quoted message object, or `false`.
  -----------------------------------------------------------------------

**Note:** Captions are not available through `message.text`.

For image captions:

``` js
message.data.message.imageMessage?.caption
```

### Quoted message properties

When a user replies to another message, the quoted message is available
through `message.reply_message`.

Available properties:

  Property       Description
  -------------- ---------------------------------------------------
  `text`         Text content of the quoted message, or `null`.
  `caption`      Media caption.
  `image`        Whether the quoted message contains an image.
  `video`        Whether it contains a video.
  `audio`        Whether it contains audio.
  `sticker`      Whether it contains a sticker.
  `document`     Whether it contains a document.
  `mimetype`     Media MIME type.
  `animated`     Whether the media is animated.
  `ptt`          Whether audio is a voice note.
  `duration`     Media duration.
  `fileName`     Document filename.
  `id`           Quoted message ID.
  `jid`          JID of the quoted message's sender, not the chat.
  `fromMe`       Whether the quoted message was sent by the bot.
  `data`         Raw quoted Baileys message.
  `download()`   Downloads the quoted media.

The quoted message object is available when the command itself is a text
message or sticker.

### Sending messages

The following methods are available:

``` js
await message.sendReply("text");
// Replies to the user's message.

await message.send("text");
// Sends without quoting the user's message.

await message.sendReply(buffer, "image", {
  caption: "hi"
});

await message.sendReply(
  { url: "https://example.com/a.jpg" },
  "image"
);

await message.sendReply(buffer, "audio", {
  ptt: true
});

await message.sendReply(buffer, "document", {
  fileName: "a.pdf",
  mimetype: "application/pdf"
});

await message.send(
  "hi @" + jid.split("@")[0],
  "text",
  { mentions: [jid] }
);

await message.react("👍");
```

Supported message types:

``` text
text
image
video
audio
sticker
document
```

### Editing and deleting messages

Sending a message returns the sent message object.

Its `.key` property can be used to edit or delete it.

``` js
const sent = await message.sendReply("_Working..._");

await message.edit(
  "_Done_",
  message.jid,
  sent.key
);

// Delete a sent message.
await message.client.sendMessage(
  message.jid,
  { delete: sent.key }
);
```

### Downloading media

``` js
// Download as a Buffer.
const buffer = await message.reply_message.download("buffer");

// Download to a temporary file.
const filePath = await message.reply_message.download();
```

Always verify the quoted message type before downloading:

``` js
if (!message.reply_message || !message.reply_message.image) {
  throw new Error("Reply to an image");
}
```

### Using the raw Baileys socket

For operations not covered by the message helpers, use `message.client`.

``` js
const meta = await message.client.groupMetadata(message.jid);

// Add, remove, promote or demote participants.
await message.client.groupParticipantsUpdate(
  message.jid,
  [jid],
  "remove"
);

// Enable announcement mode.
await message.client.groupSettingUpdate(
  message.jid,
  "announcement"
);

// Send a message to another JID.
await message.client.sendMessage(
  otherJid,
  { text: "hi" }
);
```

The group setting can also be changed to:

``` js
"not_announcement"
```

### WhatsApp text formatting

  Format          Syntax
  --------------- --------------
  Bold            `*bold*`
  Italic          `_italic_`
  Strikethrough   `~strike~`
  Monospace       `` `mono` ``

Bot replies generally use italic formatting.

------------------------------------------------------------------------

## 5. Error Handling

Proper error handling helps users understand what went wrong and makes
plugins easier to maintain.

### User-correctable errors

For invalid input or missing requirements, reply with a useful
explanation and return.

``` js
if (!match[1]) {
  return await message.sendReply(
    "_Give me a city: .weather London_"
  );
}
```

Alternatively, throw an error:

``` js
if (!message.isGroup) {
  throw new Error("This works in groups only");
}
```

The bot automatically sends the error message in italics with a cross
reaction.

### Avoid hiding unexpected errors

Do not wrap an entire command in a `try/catch` that silently ignores
errors.

Allow unexpected errors to propagate so the bot can log them and notify
the owner.

Use `try/catch` only when you can provide more useful error handling.

### Network requests

Always set a timeout for external requests.

Using Axios:

``` js
axios.get(url, {
  timeout: 15000
});
```

Using Fetch:

``` js
fetch(url, {
  signal: AbortSignal.timeout(15000)
});
```

### Special error-message considerations

Messages containing the following words are treated as network-related
errors and are not displayed normally:

``` text
connect
Timed
locked
```

Avoid using these words in custom error messages.

------------------------------------------------------------------------

## 6. Configuration, Storage and State

### Accessing bot configuration

The bot configuration is available through:

``` js
const config = require("../config");
```

Some commonly used configuration properties:

``` js
config.BOT_NAME;
config.MODE;
config.HANDLERS;
config.LANGUAGE;
```

Custom variables can also be accessed:

``` js
config.MY_API_KEY;
```

Owners can configure custom variables using:

``` text
.setvar MY_API_KEY=value
```

Configuration values are strings.

### Validating required configuration

Always verify that required configuration values exist.

``` js
if (!config.MY_API_KEY) {
  throw new Error(
    "Set the key first: .setvar MY_API_KEY=..."
  );
}
```

Read configuration inside handlers, as explained in R8.

### Saving configuration values

To save a configuration variable programmatically:

``` js
const { setVar } = require("./manage");

await setVar("MY_KEY", "value");
```

### Persistent database storage

For data that must survive bot restarts, use the bot's existing
Sequelize instance.

Always:

-   Use a table name that starts with your plugin name.
-   Create the table on first use.
-   Never modify or delete tables belonging to other plugins.
-   Add new columns when extending your plugin rather than renaming or
    removing existing ones.

Example:

``` js
const { DataTypes } = require("sequelize");
const config = require("../config");

const Note = config.sequelize.define("notes_plugin", {
  accountId: {
    type: DataTypes.STRING,
    allowNull: true
  },
  jid: {
    type: DataTypes.STRING,
    allowNull: false
  },
  name: {
    type: DataTypes.STRING,
    allowNull: false
  },
  text: {
    type: DataTypes.TEXT
  }
});

let ready = null;

const table = () => ready || (ready = Note.sync());
```

Call `await table()` before every database operation.

### Supporting multiple WhatsApp accounts

A single bot process can handle multiple WhatsApp accounts.

By default, module-level variables and database tables are shared
between accounts.

Newer bot versions provide account-scoping modules. Older versions may
not include them, so load them safely:

``` js
let scoping = null;
let context = null;

try {
  scoping = require("../core/db/scoped");
} catch (_) {}

try {
  context = require("../core/context");
} catch (_) {}
```

If available, enable database scoping:

``` js
if (scoping) scoping.scoped(Note);
```

This scopes supported queries and operations to the current WhatsApp
account.

Always include the `accountId` column in your table definitions.

For in-memory state, use:

``` js
const account = () =>
  (context && context.accountId && context.accountId()) || "";
```

**Important:** `scoped()` does not cover raw SQL, `increment` or
aggregate operations such as `sum`. Avoid these operations on scoped
tables.

### In-memory state

For temporary data such as cooldowns, pending games and active
conversations, use a `Map`.

Use this key format:

``` js
`${account()}:${message.jid}:${message.sender}`
```

Each entry should contain an expiry time.

Remove entries:

-   After they are used.
-   When they expire.

In-memory state is lost when the bot restarts. Use database storage for
anything that must persist.

Avoid starting `setInterval` or cron jobs at the top level of a plugin.
Plugins may be reloaded when updated, leaving old timers running.

------------------------------------------------------------------------

## 7. Available Helpers and Internal Paths

### Utility helpers

The following helpers can be imported:

``` js
const {
  getBuffer,
  getJson,
  isAdmin,
  mentionjid,
  bytesToSize,
  isNumeric
} = require("./utils");

const {
  getTempPath,
  uniqueTempPath
} = require("../core/helpers");
```

### Helper reference

  ------------------------------------------------------------------------------
  Helper                                     Description
  ------------------------------------------ -----------------------------------
  `await getBuffer(url)`                     Downloads a URL and returns a
                                             Buffer. Has a 30-second timeout and
                                             throws on HTTP errors.

  `await getJson(url)`                       Performs a GET request and parses
                                             the JSON response. Uses the same
                                             timeout.

  `await isAdmin(message)`                   Checks whether the bot is an
                                             administrator in the group.

  `await isAdmin(message, message.sender)`   Checks whether the specified user
                                             is an administrator.

  `mentionjid(jid)`                          Returns a formatted mention string
                                             such as `@1234567890`.

  `bytesToSize(n)`                           Converts bytes into a readable size
                                             such as `1.2 MB`.

  `uniqueTempPath("out.jpg")`                Generates a unique path in the
                                             bot's temporary directory.
  ------------------------------------------------------------------------------

When mentioning a user, also pass the corresponding JID:

``` js
mentions: [jid]
```

### Temporary files

Always delete temporary files created by your plugin.

Example:

``` js
const fs = require("fs");

const filePath = uniqueTempPath("out.jpg");

try {
  // Perform operations using the file.
} finally {
  await fs.promises.unlink(filePath).catch(() => {});
}
```

### Stable internal paths

The following paths are documented for plugin development:

``` text
../main
../config
./utils
./utils/lang
./utils/misc
./utils/yt
./utils/upload
./utils/db/functions
./utils/db/schedulers
./utils/db/models
./manage
../core/helpers
../core/store
../core/sudo
```

Do not rely on undocumented internal files unless their source code has
been provided.

### Group moderation commands

A group moderation command should validate permissions in this order:

1.  Verify that the message originated from a group.
2.  Verify that the sender is allowed to perform the action.
3.  Verify that the bot itself is an administrator.

Example:

``` js
if (!message.isGroup) {
  throw new Error("This command works in groups only");
}

if (
  !message.fromOwner &&
  !(await isAdmin(message, message.sender))
) {
  throw new Error("You are not an admin");
}

if (!(await isAdmin(message))) {
  throw new Error("Bot must be an admin");
}
```

------------------------------------------------------------------------

## 8. Examples

The following examples demonstrate common plugin development patterns.

### Example 1: A simple command

A basic dice command that generates a random number.

``` js
// dice.js
const { Module } = require("../main");

Module(
  {
    pattern: "dice ?(.*)",
    desc: "Roll a dice. Give a number for the sides (default 6)",
    usage: ".dice 20",
    use: "fun",
  },
  async (message, match) => {
    const sides = match[1]
      ? parseInt(match[1], 10)
      : 6;

    if (
      !Number.isInteger(sides) ||
      sides < 2 ||
      sides > 1000
    ) {
      return await message.sendReply(
        "_Give a number of sides from 2 to 1000: .dice 20_"
      );
    }

    const roll = 1 + Math.floor(Math.random() * sides);

    await message.sendReply(`🎲 *${roll}* (1-${sides})`);
  }
);
```

### Example 2: Processing a replied image

This example demonstrates how to download a quoted image and convert it
into black and white using Jimp.

``` js
// grey.js
const { Module } = require("../main");

Module(
  {
    pattern: "grey ?(.*)",
    desc: "Reply to an image to get it in black and white",
    usage: ".grey (as a reply to an image)",
    use: "edit",
  },
  async (message) => {
    if (
      !message.reply_message ||
      !message.reply_message.image
    ) {
      throw new Error("Reply to an image");
    }

    // Require large packages only when needed.
    const Jimp = require("jimp");

    const input = await message.reply_message.download("buffer");

    const image = await Jimp.read(input);

    const output = await image
      .greyscale()
      .quality(85)
      .getBufferAsync(Jimp.MIME_JPEG);

    await message.sendReply(output, "image", {
      caption: "_Done_"
    });
  }
);
```

### Example 3: Database storage, subcommands and listeners

This example demonstrates a note-saving plugin.

The owner can save and delete notes, while anyone can retrieve a note by
sending its corresponding hashtag.

``` js
// note.js
const { Module } = require("../main");
const { DataTypes } = require("sequelize");
const config = require("../config");

let scoping = null;

try {
  scoping = require("../core/db/scoped");
} catch (_) {}

const Note = config.sequelize.define("note_plugin_notes", {
  accountId: {
    type: DataTypes.STRING,
    allowNull: true
  },
  jid: {
    type: DataTypes.STRING,
    allowNull: false
  },
  name: {
    type: DataTypes.STRING,
    allowNull: false
  },
  text: {
    type: DataTypes.TEXT,
    allowNull: false
  }
});

if (scoping) scoping.scoped(Note);

let ready = null;

const table = () => ready || (ready = Note.sync());

const HELP =
  "_.note add <name> <text>_\n" +
  "_.note del <name>_\n" +
  "_.note list_\n" +
  "_Then anyone gets a note with #name_";

Module(
  {
    pattern: "note ?(.*)",
    fromMe: true,
    desc: "Save notes for this chat. Anyone reads one with #name",
    usage: ".note add rules Be kind",
    use: "utility",
  },
  async (message, match) => {
    await table();

    const [action, rawName, ...rest] =
      match[1].trim().split(/\s+/);

    const name = (rawName || "").toLowerCase();

    const where = {
      jid: message.jid,
      name
    };

    if (action === "add") {
      const text =
        rest.join(" ") ||
        (message.reply_message &&
          message.reply_message.text) ||
        "";

      if (
        !/^[a-z0-9_]{1,30}$/.test(name) ||
        !text
      ) {
        return await message.sendReply(HELP);
      }

      const existing = await Note.findOne({ where });

      if (existing) {
        await existing.update({ text });
      } else {
        await Note.create({ ...where, text });
      }

      return await message.sendReply(
        `_Saved. Read it with #${name}_`
      );
    }

    if (action === "del") {
      const removed = await Note.destroy({ where });

      return await message.sendReply(
        removed
          ? `_Deleted ${name}_`
          : "_No such note_"
      );
    }

    if (action === "list") {
      const notes = await Note.findAll({
        where: { jid: message.jid }
      });

      if (!notes.length) {
        return await message.sendReply(
          "_No notes in this chat_"
        );
      }

      return await message.sendReply(
        notes.map((n) => `#${n.name}`).join("\n")
      );
    }

    await message.sendReply(HELP);
  }
);

// Listener for retrieving notes.
Module(
  {
    on: "text",
    fromMe: false
  },
  async (message) => {
    try {
      if (message.fromBot) return;

      const found = /^#([a-z0-9_]{1,30})$/i.exec(
        (message.text || "").trim()
      );

      if (!found) return;

      await table();

      const note = await Note.findOne({
        where: {
          jid: message.jid,
          name: found[1].toLowerCase()
        }
      });

      if (note) {
        await message.sendReply(note.text);
      }
    } catch (error) {
      console.error("note plugin:", error.message);
    }
  }
);
```

### Example 4: A multi-step conversation

This example implements a number-guessing game.

It demonstrates how to use a `Map` and a listener to manage a
conversation without blocking the command handler.

``` js
// guess.js
const { Module } = require("../main");

let context = null;

try {
  context = require("../core/context");
} catch (_) {}

const account = () =>
  (context && context.accountId && context.accountId()) || "";

const GAME_MS = 2 * 60 * 1000;

const games = new Map();

const keyOf = (message) =>
  `${account()}:${message.jid}:${message.sender}`;

Module(
  {
    pattern: "guess ?(.*)",
    desc: "Guess a number from 1 to 100",
    usage: ".guess",
    use: "fun",
  },
  async (message) => {
    // Remove expired games.
    for (const [key, game] of games) {
      if (game.expires < Date.now()) {
        games.delete(key);
      }
    }

    games.set(keyOf(message), {
      number: 1 + Math.floor(Math.random() * 100),
      tries: 0,
      expires: Date.now() + GAME_MS
    });

    await message.sendReply(
      "_I picked a number from 1 to 100. Send your guess (2 minutes)._"
    );
  }
);

Module(
  {
    on: "text",
    fromMe: false
  },
  async (message) => {
    try {
      if (message.fromBot) return;

      const text = (message.text || "").trim();

      if (!/^\d{1,3}$/.test(text)) return;

      const key = keyOf(message);
      const game = games.get(key);

      if (!game) return;

      if (game.expires < Date.now()) {
        return void games.delete(key);
      }

      game.tries++;

      const guess = parseInt(text, 10);

      if (guess === game.number) {
        games.delete(key);

        return await message.sendReply(
          `_Correct, in ${game.tries} tries_`
        );
      }

      await message.sendReply(
        guess < game.number
          ? "_Higher_"
          : "_Lower_"
      );
    } catch (error) {
      console.error("guess plugin:", error.message);
    }
  }
);
```

------------------------------------------------------------------------

## 9. Plugin Development Checklist

Before installing a plugin, review the following checklist.

### Structure and registration

-   [ ] The plugin is a single CommonJS JavaScript file.
-   [ ] The first `pattern: "name ...",` declaration follows the
    required format.
-   [ ] The plugin name does not conflict with an existing filename.
-   [ ] The command name does not conflict with existing commands or
    prefix matching.
-   [ ] All command names are lowercase.

### Dependencies and compatibility

-   [ ] Every `require` uses a Node.js built-in, an available package or
    a documented internal path.
-   [ ] Baileys is not required directly.
-   [ ] `../core/private` is not used.
-   [ ] Newer modules such as `../core/db/scoped` and `../core/context`
    are loaded inside `try/catch`.
-   [ ] Configuration values are read inside handlers.
-   [ ] Heavy packages are loaded only when required.

### Command and listener behaviour

-   [ ] `fromMe` is configured correctly.
-   [ ] Every listener starts with the appropriate `fromBot` check.
-   [ ] Listeners return early for irrelevant messages.
-   [ ] Listeners cannot be triggered by their own replies.
-   [ ] Commands do not wait for another command.
-   [ ] Multi-step interactions use a `Map` and a listener.

### Data and security

-   [ ] Media and quoted messages are validated before use.
-   [ ] Temporary files are deleted after processing.
-   [ ] Database tables use a plugin-specific name.
-   [ ] Multi-account data is scoped appropriately.
-   [ ] External requests have a timeout.
-   [ ] Data is sent only to the API required by the plugin.
-   [ ] No session data, environment variables or private credentials
    are accessed unnecessarily.
-   [ ] No `eval` or shell execution is performed using message text.

### Final verification

-   [ ] Every `message` method and property used is documented in
    Section 4.
-   [ ] Error handling does not silently hide unexpected failures.
-   [ ] The plugin has been checked for syntax errors and command
    collisions.
-   [ ] The plugin has been tested against the relevant bot version.

------------------------------------------------------------------------

## 10. Installing and Removing Plugins

Once the plugin is complete:

### Installation

1.  Save the JavaScript file.
2.  Upload it to GitHub Gist or another service that provides a raw file
    URL.
3.  Copy the raw URL.
4.  Send the following command to your bot:

``` text
.install <gist-url>
```

The bot will download and install the plugin.

### Removal

Use:

``` text
.remove <name>
```

Replace `<name>` with the plugin's filename, which is determined by the
first command's pattern.

For example, a plugin beginning with:

``` js
pattern: "dice ?(.*)",
```

Can be removed using:

``` text
.remove dice
```

------------------------------------------------------------------------

**Happy plugin development!**

For undocumented functionality or version-specific behaviour, inspect
the existing plugins in the bot's `plugins/` directory and use a similar
implementation as a reference.