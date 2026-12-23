![Node](https://img.shields.io/badge/node-22.12%2B-339933)
![discord.js](https://img.shields.io/badge/discord.js-14.28.1-5865F2)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-1.0.0-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

---

# 📘 The Ultimate `discord.js` Encyclopedia & Cheat Sheet

> **A complete reference for `discord.js` v14: the API, events, classes and features explained in plain English, with examples.**
> *Written so that a beginner can read it once, practise the examples, and build a production-ready bot.*

---

## 📑 Table of Contents

**Part I — Foundations**<br>
1. [Introduction, Installation & Project Setup](#1-introduction-installation--project-setup)<br>
2. [Intents & Partials — The Complete Matrix](#2-intents--partials--the-complete-matrix)<br>
3. [Client, Managers & Sharding Classes](#3-client-managers--sharding-classes)<br>

**Part II — Core API**<br>
4. [Application, Teams & OAuth2](#4-application-teams--oauth2)<br>
5. [Guild — Properties & Methods](#5-guild--properties--methods)<br>
6. [GuildMember & User](#6-guildmember--user)<br>
7. [Channels — Text, Voice, Category, Thread, Forum, Stage](#7-channels--text-voice-category-thread-forum-stage)<br>
8. [Message, Attachment, Reaction & Poll](#8-message-attachment-reaction--poll)<br>
9. [Embeds — Complete Reference](#9-embeds--complete-reference)<br>
10. [UI Components — Buttons, Selects, Modals & Components V2](#10-ui-components--buttons-selects-modals--components-v2)<br>

**Part III — Advanced API**<br>
11. [Application Commands](#11-application-commands)<br>
12. [Interactions — Reply, Defer & Follow-up](#12-interactions--reply-defer--follow-up)<br>
13. [Permissions, Roles, Timeouts & Audit Logs](#13-permissions-roles-timeouts--audit-logs)<br>
14. [AutoMod — Rules, Triggers & Actions](#14-automod--rules-triggers--actions)<br>
15. [Scheduled Events](#15-scheduled-events)<br>
16. [Stickers, Emojis & Integrations](#16-stickers-emojis--integrations)<br>
17. [Webhooks](#17-webhooks)<br>
18. [Voice — Connections, Audio & Stage Channels](#18-voice--connections-audio--stage-channels)<br>

**Part IV — Events & Scheduling**<br>
19. [The Complete Event Reference](#19-the-complete-event-reference)<br>
20. [Partials & Raw Gateway Events](#20-partials--raw-gateway-events)<br>
21. [Presence, Status & Activity](#21-presence-status--activity)<br>
22. [Background Tasks](#22-background-tasks)<br>

**Part V — Production**<br>
23. [Command & Event Handlers (the "Cogs" of discord.js)](#23-command--event-handlers-the-cogs-of-discordjs)<br>
24. [Error Handling](#24-error-handling)<br>
25. [Rate Limits, Sharding & Logging](#25-rate-limits-sharding--logging)<br>
26. [Best Practices & Security](#26-best-practices--security)<br>
27. [Troubleshooting — The 25 Most Common Errors](#27-troubleshooting--the-25-most-common-errors)<br>
28. [Complete Runnable Project — "Studio Bot"](#28-complete-runnable-project--studio-bot)<br>
29. [Master Cheat Sheet](#29-master-cheat-sheet)<br>

---

# Part I — Foundations

## 1. Introduction, Installation & Project Setup

`discord.js` is a **Node.js library** for the Discord API. It is **object-oriented**, **promise-based** (`async`/`await`) and **event-driven**. This guide targets **v14.28.1**.

Three ideas explain most of the library:

| Idea | Meaning |
|---|---|
| **Client** | Your bot's connection to Discord |
| **Events** | Discord tells you something happened; your function runs |
| **Managers** | Objects such as `guild.members` that hold a cache and talk to the API |

### 1.1 Installation

```bash
npm init -y
npm pkg set type=module
npm install discord.js

# Voice support (FFmpeg must also be installed on your system)
npm install @discordjs/voice @snazzah/davey opusscript
```

> **Requirement:** use **Node.js 22.12 or newer**. The core library runs on older versions, but `@discordjs/voice` needs 22.12+.

All examples use **ES modules** (`import`) and allow top-level `await`. Snippets assume that variables such as `client`, `guild`, `channel`, `member` and `interaction` already exist.

### 1.2 Recommended project structure

```
my-bot/
├── .env                  ← secrets (never commit this)
├── .gitignore
├── package.json
└── src/
    ├── index.js          ← entry point
    ├── deploy.js         ← registers slash commands
    ├── commands/
    ├── events/
    └── utils/
```

### 1.3 Minimal runnable bot

```js
// src/index.js
import { Client, Events, GatewayIntentBits } from 'discord.js';

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,
  ],
});

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.on(Events.MessageCreate, async (message) => {
  if (message.author.bot) return;
  if (message.content === '!ping') await message.reply('Pong!');
});

await client.login(process.env.DISCORD_TOKEN);
```

```bash
node --env-file=.env src/index.js
```

---

## 2. Intents & Partials — The Complete Matrix

An **intent** tells Discord which groups of events your bot wants. `intents` is **required** when creating a `Client`.

### 2.1 Intent flags (`GatewayIntentBits`)

| Intent | What it unlocks | Privileged? |
|---|---|---|
| `Guilds` | Servers, channels, roles, threads | No |
| `GuildMembers` | Member join, update, leave | **Yes** |
| `GuildModeration` | Bans, audit log entries | No |
| `GuildExpressions` | Emojis, stickers, soundboard | No |
| `GuildIntegrations` | Integration updates | No |
| `GuildWebhooks` | Webhook updates | No |
| `GuildInvites` | Invite create/delete | No |
| `GuildVoiceStates` | Join, leave, mute in voice | No |
| `GuildPresences` | Online status and activities | **Yes** |
| `GuildMessages` | Messages in servers | No |
| `GuildMessageReactions` | Reactions in servers | No |
| `GuildMessageTyping` | Typing in servers | No |
| `DirectMessages` | DMs | No |
| `DirectMessageReactions` | DM reactions | No |
| `DirectMessageTyping` | DM typing | No |
| `MessageContent` | Text, embeds, attachments, components of messages | **Yes** |
| `GuildScheduledEvents` | Scheduled events | No |
| `AutoModerationConfiguration` | AutoMod rule changes | No |
| `AutoModerationExecution` | AutoMod rule triggered | No |
| `GuildMessagePolls` | Poll votes in servers | No |
| `DirectMessagePolls` | Poll votes in DMs | No |

> **Golden rule:** privileged intents must be switched **on** in the Developer Portal → your app → **Bot** → *Privileged Gateway Intents*, **and** listed in your code.

Without `MessageContent` you still receive content for DMs, messages that mention your bot, and your bot's own messages.

### 2.2 Partials

By default discord.js ignores events about objects it has not cached (for example a reaction on an old message). **Partials** let those events through.

```js
import { Client, GatewayIntentBits, Partials } from 'discord.js';

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages, GatewayIntentBits.GuildMessageReactions],
  partials: [Partials.Message, Partials.Channel, Partials.Reaction],
});
```

Available: `User`, `Channel`, `GuildMember`, `Message`, `Reaction`, `GuildScheduledEvent`, `ThreadMember`, `SoundboardSound`, `Poll`, `PollAnswer`. See §20.

---

## 3. Client, Managers & Sharding Classes

| Class | Purpose |
|---|---|
| `Client` | One gateway bot; prefix commands, slash commands, events |
| `ShardManager` | Starts several shard **processes** |
| `ShardClientUtil` | `client.shard`, communication between shards |
| `REST` | HTTP only, no gateway (e.g. command deployment) |
| `WebhookClient` | Use a webhook without a bot |

discord.js has no built-in prefix-command framework: you read `message.content` yourself. Slash commands are the recommended way.

### 3.1 Key `Client` members

| Member | Purpose |
|---|---|
| `client.user` | The bot user |
| `client.application` | The application (commands, emojis) |
| `client.guilds` / `channels` / `users` | Managers |
| `client.ws.ping` | Gateway latency in ms |
| `client.uptime` | Milliseconds since ready |
| `client.isReady()` | Ready state |
| `await client.login(token)` | Connect |
| `await client.destroy()` | Disconnect |

### 3.2 Cache vs. fetch

This is the most important pattern in discord.js.

```js
const cached = client.channels.cache.get(channelId);    // instant, may be undefined
const fresh = await client.channels.fetch(channelId);   // cache first, then API
const forced = await client.users.fetch(userId, { force: true }); // always API
```

`cache` is a `Collection`: a JavaScript `Map` with extras.

```js
const bots = guild.members.cache.filter((member) => member.user.bot);
const admin = guild.roles.cache.find((role) => role.name === 'Admin');
const names = guild.channels.cache.map((c) => c.name);
```

---

# Part II — Core API

## 4. Application, Teams & OAuth2

| Class | Key members |
|---|---|
| `ClientApplication` | `id`, `name`, `description`, `owner`, `flags`, `commands`, `emojis` |
| `Team` | `id`, `name`, `ownerId`, `members` |
| `TeamMember` | `user`, `membershipState`, `role` |

```js
const app = await client.application.fetch();
console.log(app.name, app.owner);
```

Generate an invite link:

```js
import { OAuth2Scopes, PermissionFlagsBits } from 'discord.js';

const url = client.generateInvite({
  scopes: [OAuth2Scopes.Bot, OAuth2Scopes.ApplicationsCommands],
  permissions: [PermissionFlagsBits.ViewChannel, PermissionFlagsBits.SendMessages],
});
```

---

## 5. Guild — Properties & Methods

A **Guild** is a Discord server.

### 5.1 Properties

| Property | Type / meaning |
|---|---|
| `id`, `name`, `description` | Basics |
| `ownerId` | Owner's user ID |
| `memberCount` | Total members |
| `createdAt` | `Date` |
| `premiumTier`, `premiumSubscriptionCount` | Boost level and count |
| `verificationLevel`, `explicitContentFilter`, `mfaLevel` | Safety settings |
| `features` | Array of feature flags |
| `vanityURLCode` | Vanity invite or `null` |
| `afkChannel`, `systemChannel`, `rulesChannel`, `publicUpdatesChannel` | Special channels |
| `preferredLocale` | Server language |

### 5.2 Managers

| Manager | Holds |
|---|---|
| `guild.members` | Members (`members.me` is the bot) |
| `guild.channels` | Channels |
| `guild.roles` | Roles (`roles.everyone`) |
| `guild.emojis`, `guild.stickers` | Expressions |
| `guild.bans`, `guild.invites` | Moderation and invites |
| `guild.scheduledEvents`, `guild.stageInstances` | Events |
| `guild.autoModerationRules` | AutoMod |
| `guild.voiceStates` | Who is in voice |

### 5.3 Methods

| Method | Description |
|---|---|
| `await guild.edit(options)` | Edit settings |
| `await guild.fetchOwner()` | Owner as `GuildMember` |
| `await guild.members.fetch()` | All members (needs `GuildMembers`) |
| `await guild.members.search({ query, limit })` | Search by name |
| `await guild.members.ban(user, options)` | Ban, even if not a member |
| `await guild.members.unban(userId)` | Unban |
| `await guild.members.prune({ days })` | Remove inactive members |
| `await guild.bans.fetch()` | Ban list |
| `await guild.channels.create(options)` | Create any channel type |
| `await guild.roles.create(options)` | Create a role |
| `await guild.fetchAuditLogs(options)` | Audit log |
| `await guild.fetchWebhooks()` | Webhooks |
| `await guild.leave()` | Bot leaves |
| `guild.iconURL({ size: 512 })`, `guild.bannerURL()` | Image URLs |

---

## 6. GuildMember & User

A **User** is the global account. A **GuildMember** is that account inside one server. Unlike in some libraries, `GuildMember` does **not** inherit from `User`; use `member.user`.

### 6.1 `User`

| Member | Description |
|---|---|
| `id`, `username`, `globalName`, `displayName` | Identity |
| `tag`, `discriminator` | Legacy tag |
| `bot`, `system` | Account kind |
| `createdAt` | `Date` |
| `accentColor` | Needs a forced fetch |
| `displayAvatarURL()`, `bannerURL()` | Images |
| `await user.send(options)` | DM |
| `await user.createDM()` | DM channel |

### 6.2 `GuildMember`

| Property | Description |
|---|---|
| `user`, `guild` | Parents |
| `nickname`, `displayName` | Names |
| `roles.cache`, `roles.highest` | Roles (includes `@everyone`) |
| `permissions` | Server-wide permissions |
| `presence` | Needs `GuildPresences`; may be `null` |
| `voice` | `VoiceState` |
| `joinedAt`, `premiumSince` | Dates |
| `communicationDisabledUntil` | Timeout end |
| `manageable`, `kickable`, `bannable`, `moderatable` | Can the bot act on this member? |

| Method | Description |
|---|---|
| `await member.edit(options)` | Edit several things |
| `await member.setNickname(nick, reason)` | Rename |
| `await member.kick(reason)` | Kick |
| `await member.ban({ reason, deleteMessageSeconds })` | Ban |
| `await member.timeout(ms, reason)` | Timeout (max 28 days) |
| `await member.roles.add(role)` / `remove(role)` | Roles |
| `await member.voice.setChannel(channel)` | Move or disconnect (`null`) |
| `await member.voice.setMute(true)` / `setDeaf(true)` | Server mute / deafen |
| `member.permissionsIn(channel)` | Channel permissions |
| `member.isCommunicationDisabled()` | Timed out? |

---

## 7. Channels — Text, Voice, Category, Thread, Forum, Stage

### 7.1 `ChannelType` enum

| `ChannelType` | Class |
|---|---|
| `GuildText` | `TextChannel` |
| `GuildAnnouncement` | `NewsChannel` |
| `GuildVoice` | `VoiceChannel` |
| `GuildStageVoice` | `StageChannel` |
| `GuildCategory` | `CategoryChannel` |
| `GuildForum` | `ForumChannel` |
| `GuildMedia` | `MediaChannel` |
| `PublicThread`, `PrivateThread` | `ThreadChannel` |
| `AnnouncementThread` | `ThreadChannel` |
| `DM` | `DMChannel` |
| `GroupDM` | `PartialGroupDMChannel` |
| `GuildDirectory` | `DirectoryChannel` |

Check types with `channel.type === ChannelType.GuildText`, `channel.isTextBased()`, `channel.isVoiceBased()`, `channel.isThread()` or `channel.isSendable()`.

### 7.2 Text channels

```js
import { ChannelType } from 'discord.js';

const channel = await guild.channels.create({
  name: 'help-desk',
  type: ChannelType.GuildText,
  topic: 'Ask your questions here',
  rateLimitPerUser: 10,
});

await channel.send('Channel is ready.');
const messages = await channel.messages.fetch({ limit: 50 });
await channel.bulkDelete(10, true); // true = skip messages older than 14 days
await channel.setTopic('New topic');
await channel.delete('No longer needed');
```

### 7.3 Voice channels

| Member | Description |
|---|---|
| `channel.members` | Members currently connected |
| `channel.joinable`, `channel.speakable` | Can the bot join / speak? |
| `await channel.setBitrate(96000)` | Audio quality |
| `await channel.setUserLimit(5)` | Member limit |
| `await channel.setRTCRegion(null)` | Automatic region |

Connecting is done with `@discordjs/voice` (§18).

### 7.4 Stage channels

A stage has **speakers** and an **audience**. A `StageInstance` is the live session inside the channel.

```js
import { StageInstancePrivacyLevel } from 'discord.js';

const stage = await guild.stageInstances.create(stageChannel, {
  topic: 'Q&A with the developers',
  privacyLevel: StageInstancePrivacyLevel.GuildOnly,
});

// The bot becomes a speaker (after it has joined the channel)
await guild.members.me.voice.setSuppressed(false);
// Or ask for permission instead
await guild.members.me.voice.setRequestToSpeak(true);

await stage.delete();
```

### 7.5 Forum channels

Every post in a forum is a **thread**. You cannot call `send()` on a forum.

```js
const post = await forum.threads.create({
  name: 'Bug report: login fails',
  message: { content: 'Steps to reproduce: ...' }, // required
  appliedTags: forum.availableTags.slice(0, 1).map((tag) => tag.id),
});
console.log(`${post}`);
```

Useful properties: `availableTags`, `defaultForumLayout`, `defaultSortOrder`, `defaultReactionEmoji`.

### 7.6 Threads

```js
import { ChannelType, ThreadAutoArchiveDuration } from 'discord.js';

const thread = await channel.threads.create({
  name: 'private-ticket',
  type: ChannelType.PrivateThread,
  autoArchiveDuration: ThreadAutoArchiveDuration.OneDay,
});

await thread.members.add(userId);
await thread.join();
await thread.setLocked(true);
await thread.setArchived(true);
```

Also: `thread.parent`, `thread.ownerId`, `thread.fetchStarterMessage()`, `channel.threads.fetchActive()`, `channel.threads.fetchArchived()`.

---

## 8. Message, Attachment, Reaction & Poll

### 8.1 `Message` properties

| Property | Description |
|---|---|
| `id`, `content`, `cleanContent` | Basics |
| `author`, `member` | Sender |
| `channel`, `guild` | Location (`guild` is `null` in DMs) |
| `attachments`, `embeds`, `stickers`, `components` | Extra content |
| `mentions.users`, `mentions.roles`, `mentions.channels` | Mentions |
| `reactions.cache` | Reactions |
| `pinned`, `tts`, `system` | Flags |
| `type`, `flags` | `MessageType`, `MessageFlagsBitField` |
| `createdAt`, `editedAt`, `url` | Time and link |
| `reference` | Reply or forward target |
| `poll`, `webhookId`, `applicationId` | Source and poll |
| `editable`, `deletable`, `pinnable` | What the bot may do |

### 8.2 `Message` methods

| Method | Description |
|---|---|
| `await message.reply(options)` | Reply |
| `await message.edit(options)` | Edit (own messages) |
| `await message.delete()` | Delete |
| `await message.react('👍')` | Add reaction |
| `await message.reactions.removeAll()` | Clear reactions |
| `await message.pin()` / `unpin()` | Pins (needs Pin Messages permission) |
| `await message.forward(channel)` | Forward |
| `await message.crosspost()` | Publish announcement |
| `await message.startThread({ name })` | Thread from message |
| `await message.fetch()` | Refresh |

### 8.3 Attachments and files

```js
import { AttachmentBuilder } from 'discord.js';

const file = new AttachmentBuilder(Buffer.from('Hello'), { name: 'hello.txt' });
await channel.send({ files: [file] });

for (const attachment of message.attachments.values()) {
  console.log(attachment.name, attachment.size, attachment.contentType, attachment.url);
  const bytes = Buffer.from(await (await fetch(attachment.url)).arrayBuffer());
}
```

### 8.4 Reactions

| Member | Description |
|---|---|
| `reaction.emoji`, `reaction.count`, `reaction.me` | Data |
| `await reaction.users.fetch()` | Who reacted |
| `await reaction.users.remove(userId)` | Remove one user |
| `await reaction.remove()` | Remove this emoji |

Collect reactions:

```js
const collected = await message.awaitReactions({
  filter: (reaction, user) => reaction.emoji.name === '✅' && !user.bot,
  max: 1,
  time: 30_000,
});
```

### 8.5 Polls

```js
await channel.send({
  poll: {
    question: { text: 'Which feature next?' },
    answers: [{ text: 'Slash commands' }, { text: 'Buttons' }],
    duration: 24, // hours
    allowMultiselect: false,
  },
});

// Later, on a poll message sent by the bot
await message.poll.end();
```

---

## 9. Embeds — Complete Reference

### 9.1 Limits

| Part | Limit |
|---|---|
| Title | **256** |
| Description | **4096** |
| Fields | **25** |
| Field name / value | **256** / **1024** |
| Footer text | **2048** |
| Author name | **256** |
| All text in all embeds of one message | **6000** |
| Embeds per message | **10** |

### 9.2 `EmbedBuilder` methods

| Method | Effect |
|---|---|
| `setTitle()`, `setDescription()`, `setURL()` | Main text |
| `setColor()`, `setTimestamp()` | Style |
| `setAuthor({ name, iconURL, url })` | Author block |
| `setFooter({ text, iconURL })` | Footer |
| `setThumbnail(url)`, `setImage(url)` | Images |
| `addFields(...)`, `setFields(...)`, `spliceFields(...)` | Fields |
| `EmbedBuilder.from(embed)` | Copy a received embed |
| `toJSON()` | Raw data |

### 9.3 `Colors` presets

`Default`, `White`, `Aqua`, `Green`, `Blue`, `Yellow`, `Purple`, `LuminousVividPink`, `Fuchsia`, `Gold`, `Orange`, `Red`, `Grey`, `Navy`, `DarkAqua`, `DarkGreen`, `DarkBlue`, `DarkPurple`, `DarkVividPink`, `DarkGold`, `DarkOrange`, `DarkRed`, `DarkGrey`, `DarkerGrey`, `LightGrey`, `DarkNavy`, `Blurple`, `Greyple`, `DarkButNotBlack`, `NotQuiteBlack`

Custom colours: `0xff5733`, `'#FF5733'` or `[255, 87, 51]`.

### 9.4 Complete example

```js
import { Colors, EmbedBuilder } from 'discord.js';

const embed = new EmbedBuilder()
  .setTitle('🚀 Server Rules')
  .setDescription('Please read and follow these rules.')
  .setColor(Colors.Green)
  .setAuthor({ name: 'Moderation Team' })
  .setThumbnail('https://example.com/logo.png')
  .addFields(
    { name: '1. Be respectful', value: 'No harassment or hate speech.' },
    { name: '2. No spam', value: 'Keep the chat clean.' },
  )
  .setImage('https://example.com/banner.png')
  .setFooter({ text: 'Last updated' })
  .setTimestamp();

await channel.send({ embeds: [embed] });
```

---

## 10. UI Components — Buttons, Selects, Modals & Components V2

### 10.1 `ButtonStyle`

| Style | Look | Use |
|---|---|---|
| `Primary` | Blurple | Main action |
| `Secondary` | Grey | Other action |
| `Success` | Green | Confirm |
| `Danger` | Red | Destructive |
| `Link` | Grey with arrow | Opens a URL, sends no interaction |
| `Premium` | Purchase button | Needs `setSKUId()` |

### 10.2 Buttons

```js
import { ActionRowBuilder, ButtonBuilder, ButtonStyle, ComponentType, MessageFlags } from 'discord.js';

const yes = new ButtonBuilder().setCustomId('yes').setLabel('Yes').setStyle(ButtonStyle.Success);
const docs = new ButtonBuilder().setLabel('Docs').setURL('https://discord.js.org').setStyle(ButtonStyle.Link);
const row = new ActionRowBuilder().addComponents(yes, docs);

const response = await interaction.reply({ content: 'Continue?', components: [row], withResponse: true });

try {
  const click = await response.resource.message.awaitMessageComponent({
    componentType: ComponentType.Button,
    filter: (i) => i.user.id === interaction.user.id,
    time: 60_000,
  });
  await click.update({ content: 'Confirmed!', components: [] });
} catch {
  await interaction.editReply({ content: 'Timed out.', components: [] });
}
```

Other methods: `setEmoji()`, `setDisabled()`. A `customId` is at most 100 characters.

### 10.3 Select menus

| Builder | Picks |
|---|---|
| `StringSelectMenuBuilder` | Your own options (max 25) |
| `UserSelectMenuBuilder` | Users |
| `RoleSelectMenuBuilder` | Roles |
| `ChannelSelectMenuBuilder` | Channels |
| `MentionableSelectMenuBuilder` | Users and roles |

```js
import { ActionRowBuilder, StringSelectMenuBuilder, StringSelectMenuOptionBuilder } from 'discord.js';

const menu = new StringSelectMenuBuilder()
  .setCustomId('colour')
  .setPlaceholder('Pick a colour...')
  .setMinValues(1)
  .setMaxValues(1)
  .addOptions(
    new StringSelectMenuOptionBuilder().setLabel('Red').setValue('red').setEmoji('🔴'),
    new StringSelectMenuOptionBuilder().setLabel('Blue').setValue('blue').setEmoji('🔵'),
  );

await channel.send({ components: [new ActionRowBuilder().addComponents(menu)] });
// In InteractionCreate: interaction.values[0]
```

### 10.4 Layout rules

- A classic message holds up to **5 action rows**.
- A row holds **up to 5 buttons** or **1 select menu**.
- Collectors stop after `time` milliseconds. For permanent buttons, handle them in `InteractionCreate` by `customId`.

### 10.5 Modals

| `TextInputStyle` | Meaning |
|---|---|
| `Short` | One line |
| `Paragraph` | Several lines |

Inputs are wrapped in a `LabelBuilder`, which holds the visible label.

```js
import { LabelBuilder, MessageFlags, ModalBuilder, TextInputBuilder, TextInputStyle } from 'discord.js';

const input = new TextInputBuilder()
  .setCustomId('text')
  .setStyle(TextInputStyle.Paragraph)
  .setMaxLength(500)
  .setRequired(true);

const modal = new ModalBuilder()
  .setCustomId(`feedback:${interaction.id}`)
  .setTitle('Feedback')
  .addLabelComponents(new LabelBuilder().setLabel('Your feedback').setTextInputComponent(input));

await interaction.showModal(modal);

const submit = await interaction.awaitModalSubmit({
  filter: (i) => i.customId === `feedback:${interaction.id}`,
  time: 120_000,
}).catch(() => null);

if (submit) {
  const text = submit.fields.getTextInputValue('text');
  await submit.reply({ content: `Thanks! You wrote: ${text}`, flags: MessageFlags.Ephemeral });
}
```

A label can also hold select menus, a file upload, checkboxes or a radio group.

### 10.6 Components V2

Layout components replace embeds and plain content. Set the `IsComponentsV2` flag; `content`, `embeds`, `poll` and `stickers` then cannot be used.

```js
import { ContainerBuilder, MessageFlags, SeparatorBuilder, TextDisplayBuilder } from 'discord.js';

const container = new ContainerBuilder()
  .setAccentColor(0x5865f2)
  .addTextDisplayComponents(new TextDisplayBuilder().setContent('## Release notes'))
  .addSeparatorComponents(new SeparatorBuilder())
  .addTextDisplayComponents(new TextDisplayBuilder().setContent('Version 2 is out.'));

await channel.send({ components: [container], flags: MessageFlags.IsComponentsV2 });
```

Other builders: `SectionBuilder`, `ThumbnailBuilder`, `MediaGalleryBuilder`, `FileBuilder`.

---

# Part III — Advanced API

## 11. Application Commands

Using them takes **two steps**: **register** the command with Discord, then **respond** when someone uses it.

### 11.1 Slash command

```js
import { SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('greet')
  .setDescription('Greet a user')
  .addUserOption((option) => option.setName('user').setDescription('Who to greet').setRequired(true));

export async function execute(interaction) {
  const user = interaction.options.getUser('user', true);
  await interaction.reply(`Hello, ${user}!`);
}
```

### 11.2 Context-menu commands

```js
import { ApplicationCommandType, ContextMenuCommandBuilder, MessageFlags } from 'discord.js';

export const data = new ContextMenuCommandBuilder()
  .setName('Report message')
  .setType(ApplicationCommandType.Message); // or ApplicationCommandType.User

export async function execute(interaction) {
  const { targetMessage } = interaction;
  await interaction.reply({ content: `Reported: ${targetMessage.url}`, flags: MessageFlags.Ephemeral });
}
```

### 11.3 Option types

| Builder method | Read with |
|---|---|
| `addStringOption` | `options.getString()` |
| `addIntegerOption` | `options.getInteger()` |
| `addNumberOption` | `options.getNumber()` |
| `addBooleanOption` | `options.getBoolean()` |
| `addUserOption` | `options.getUser()` / `getMember()` |
| `addChannelOption` | `options.getChannel()` |
| `addRoleOption` | `options.getRole()` |
| `addMentionableOption` | `options.getMentionable()` |
| `addAttachmentOption` | `options.getAttachment()` |
| `addSubcommand`, `addSubcommandGroup` | `options.getSubcommand()` |

Limits and choices: `addChoices()`, `setMinValue()`, `setMaxValue()`, `setMinLength()`, `setMaxLength()`, `addChannelTypes()`.

### Autocomplete

```js
import { SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('pick')
  .setDescription('Pick a fruit')
  .addStringOption((o) => o.setName('fruit').setDescription('Fruit').setAutocomplete(true).setRequired(true));

export async function autocomplete(interaction) {
  const typed = interaction.options.getFocused().toLowerCase();
  const choices = ['apple', 'banana', 'cherry', 'mango']
    .filter((fruit) => fruit.includes(typed))
    .slice(0, 25)
    .map((fruit) => ({ name: fruit, value: fruit }));
  await interaction.respond(choices);
}

export async function execute(interaction) {
  await interaction.reply(`Picked ${interaction.options.getString('fruit', true)}`);
}
```

### 11.4 Permissions and cooldowns

```js
import { Collection, InteractionContextType, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('clean')
  .setDescription('Delete recent messages')
  .setDefaultMemberPermissions(PermissionFlagsBits.ManageMessages)
  .setContexts(InteractionContextType.Guild);
```

discord.js has no cooldown decorator. Write one with a `Collection`:

```js
const cooldowns = new Collection();

export function secondsLeft(key, seconds) {
  const until = cooldowns.get(key) ?? 0;
  if (Date.now() < until) return Math.ceil((until - Date.now()) / 1000);
  cooldowns.set(key, Date.now() + seconds * 1000);
  return 0;
}
```

### 11.5 Registering (deploying)

```js
// src/deploy.js
import { REST, Routes } from 'discord.js';
import { data as greet } from './commands/greet.js';

const { DISCORD_TOKEN, CLIENT_ID, GUILD_ID } = process.env;
const rest = new REST().setToken(DISCORD_TOKEN);

// Guild commands: best for development
await rest.put(Routes.applicationGuildCommands(CLIENT_ID, GUILD_ID), { body: [greet.toJSON()] });

// Global commands: use for release
// await rest.put(Routes.applicationCommands(CLIENT_ID), { body: [greet.toJSON()] });
```

> Run this only when a command's **definition** changes, not on every startup. `put` **replaces** the whole list.

---

## 12. Interactions — Reply, Defer & Follow-up

Slash commands, buttons, selects and modals all arrive as one event: `Events.InteractionCreate`.

### 12.1 Type guards and properties

| Guard | True for |
|---|---|
| `isChatInputCommand()` | Slash command |
| `isContextMenuCommand()` | Context menu |
| `isAutocomplete()` | Autocomplete |
| `isButton()` | Button |
| `isAnySelectMenu()` | Any select menu |
| `isModalSubmit()` | Modal |

| Property | Description |
|---|---|
| `id`, `token`, `type` | Identity |
| `user`, `member` | Who |
| `guild`, `guildId`, `channel`, `channelId` | Where |
| `commandName`, `options` | Commands |
| `customId`, `message`, `values` | Components |
| `locale`, `guildLocale` | Languages |
| `appPermissions`, `memberPermissions` | Permissions |
| `replied`, `deferred` | Response state |

### 12.2 Response methods

| Method | What it does |
|---|---|
| `reply(options)` | First answer |
| `deferReply(options)` | Shows "thinking..." |
| `editReply(options)` | Edit the answer |
| `followUp(options)` | Extra message |
| `fetchReply()` / `deleteReply()` | Read / delete |
| `update(options)` | Components: edit their message |
| `deferUpdate()` | Components: acknowledge silently |
| `showModal(modal)` | Open a modal (must be the first response) |

### 12.3 Slow work

```js
import { MessageFlags } from 'discord.js';

await interaction.deferReply({ flags: MessageFlags.Ephemeral });
await new Promise((resolve) => setTimeout(resolve, 5000)); // slow work
await interaction.editReply('Done!');
await interaction.followUp({ content: 'One more thing.', flags: MessageFlags.Ephemeral });
```

### 12.4 Timing

The interaction token lasts **15 minutes**. After that, `editReply()` and `followUp()` fail. To edit a public message later, keep its ID and use `channel.messages.edit(id, options)`.

### 12.5 Lifecycle

```
User uses a command or component
        │
        ▼
reply() / deferReply() / update()     ← within 3 seconds
        │
        ▼
editReply() / followUp()              ← within 15 minutes
        │
        ▼
channel.messages.edit()               ← later, non-ephemeral messages only
```

---

## 13. Permissions, Roles, Timeouts & Audit Logs

### 13.1 `PermissionFlagsBits`

| Flag | Allows |
|---|---|
| `Administrator` | Everything |
| `ViewChannel` | See channels |
| `ManageGuild`, `ManageChannels`, `ManageRoles` | Management |
| `KickMembers`, `BanMembers`, `ModerateMembers` | Moderation |
| `ManageMessages`, `PinMessages` | Moderate and pin |
| `SendMessages`, `SendMessagesInThreads` | Speak |
| `EmbedLinks`, `AttachFiles`, `ReadMessageHistory` | Content |
| `MentionEveryone` | @everyone |
| `ViewAuditLog` | Audit log |
| `UseApplicationCommands` | Slash commands |
| `CreatePublicThreads`, `CreatePrivateThreads`, `ManageThreads` | Threads |
| `Connect`, `Speak`, `MuteMembers`, `MoveMembers` | Voice |

```js
import { PermissionFlagsBits } from 'discord.js';

member.permissions.has(PermissionFlagsBits.Administrator);
channel.permissionsFor(member)?.has(PermissionFlagsBits.AttachFiles);

await channel.permissionOverwrites.edit(guild.roles.everyone, { SendMessages: false });
```

### Roles

```js
const role = await guild.roles.create({
  name: 'Helper',
  colors: { primaryColor: 0x57f287 },
  permissions: [PermissionFlagsBits.ManageMessages],
  reason: 'New support team',
});
await member.roles.add(role);
await role.setHoist(true);
```

> A bot can only manage roles **below its own highest role**.

### 13.2 Timeouts

```js
await member.timeout(60 * 60 * 1000, 'Spamming'); // 1 hour
await member.timeout(null);                       // remove
```

### 13.3 Audit logs

```js
import { AuditLogEvent, Events } from 'discord.js';

const logs = await guild.fetchAuditLogs({ limit: 20, type: AuditLogEvent.MemberKick });
for (const entry of logs.entries.values()) {
  console.log(entry.executor?.tag, 'kicked', entry.targetId, entry.reason);
}

// Live entries (needs the GuildModeration intent)
client.on(Events.GuildAuditLogEntryCreate, (entry, fromGuild) => {
  console.log(fromGuild.name, entry.action, entry.executorId);
});
```

---

## 14. AutoMod — Rules, Triggers & Actions

### 14.1 Trigger types

| `AutoModerationRuleTriggerType` | Detects | Metadata |
|---|---|---|
| `Keyword` | Words and regex | `keywordFilter`, `regexPatterns`, `allowList` |
| `Spam` | Spam | none |
| `KeywordPreset` | Discord's word lists | `presets`, `allowList` |
| `MentionSpam` | Too many mentions | `mentionTotalLimit`, `mentionRaidProtectionEnabled` |
| `MemberProfile` | Names and profiles | `keywordFilter`, `regexPatterns`, `allowList` |

### 14.2 Action types

| `AutoModerationActionType` | Needs |
|---|---|
| `BlockMessage` | optional `customMessage` |
| `SendAlertMessage` | `channel` |
| `Timeout` | `durationSeconds` |
| `BlockMemberInteraction` | for profile rules |

### 14.3 Create a rule

```js
import {
  AutoModerationActionType,
  AutoModerationRuleEventType,
  AutoModerationRuleTriggerType,
} from 'discord.js';

const rule = await guild.autoModerationRules.create({
  name: 'No invite links',
  eventType: AutoModerationRuleEventType.MessageSend,
  triggerType: AutoModerationRuleTriggerType.Keyword,
  triggerMetadata: { keywordFilter: ['*discord.gg/*', '*discord.com/invite/*'] },
  actions: [
    { type: AutoModerationActionType.BlockMessage, metadata: { customMessage: 'Invite links are not allowed.' } },
    { type: AutoModerationActionType.SendAlertMessage, metadata: { channel: logChannelId } },
  ],
  enabled: true,
});
```

### 14.4 Edit and delete

```js
await rule.setName('No invites v2');
await rule.setEnabled(false);
await rule.delete('Policy change');
```

### 14.5 Events

```js
import { Events } from 'discord.js';

client.on(Events.AutoModerationActionExecution, (execution) => {
  console.log(execution.guild.id, execution.ruleId, execution.userId, execution.action.type);
});
```

Rule changes: `AutoModerationRuleCreate`, `AutoModerationRuleUpdate`, `AutoModerationRuleDelete`.

---

## 15. Scheduled Events

### 15.1 Properties

`id`, `guildId`, `channelId`, `creatorId`, `name`, `description`, `scheduledStartAt`, `scheduledEndAt`, `status`, `entityType`, `entityMetadata`, `userCount`, `url`.

### 15.2 Create

```js
import { GuildScheduledEventEntityType, GuildScheduledEventPrivacyLevel } from 'discord.js';

const DAY = 86_400_000;

const picnic = await guild.scheduledEvents.create({
  name: 'Community Picnic',
  scheduledStartTime: new Date(Date.now() + 7 * DAY),
  scheduledEndTime: new Date(Date.now() + 7 * DAY + 3 * 3_600_000), // required for external
  privacyLevel: GuildScheduledEventPrivacyLevel.GuildOnly,
  entityType: GuildScheduledEventEntityType.External,
  entityMetadata: { location: 'Central Park' },
});

const hangout = await guild.scheduledEvents.create({
  name: 'Voice Hangout',
  scheduledStartTime: new Date(Date.now() + DAY),
  privacyLevel: GuildScheduledEventPrivacyLevel.GuildOnly,
  entityType: GuildScheduledEventEntityType.Voice,
  channel: voiceChannel,
});
```

### 15.3 Manage

```js
import { GuildScheduledEventStatus } from 'discord.js';

await event.setName('New name');
await event.setStatus(GuildScheduledEventStatus.Active);
await event.setStatus(GuildScheduledEventStatus.Completed);
const subscribers = await event.fetchSubscribers();
await event.delete();
```

### 15.4 Events

`GuildScheduledEventCreate`, `GuildScheduledEventUpdate`, `GuildScheduledEventDelete`, `GuildScheduledEventUserAdd`, `GuildScheduledEventUserRemove`. Intent: `GuildScheduledEvents`.

---

## 16. Stickers, Emojis & Integrations

| Class | Purpose |
|---|---|
| `Sticker` | A sticker |
| `StickerPack` | Official pack |
| `GuildEmoji` | Server emoji |
| `ApplicationEmoji` | Emoji owned by your bot |
| `Integration` | Twitch, YouTube, app integrations |

```js
const sticker = await guild.stickers.create({ file: './cat.png', name: 'cool-cat', tags: '🐱' });
const emoji = await guild.emojis.create({ attachment: './party.png', name: 'party' });
await channel.send(`${emoji}`);
await emoji.delete('No longer needed');

// Works in every server the bot is in
const appEmoji = await client.application.emojis.create({ attachment: './logo.png', name: 'logo' });

const integrations = await guild.fetchIntegrations();
```

---

## 17. Webhooks

A webhook posts messages without a logged-in bot.

### 17.1 `WebhookClient`

```js
import { WebhookClient } from 'discord.js';

const webhook = new WebhookClient({ url: process.env.WEBHOOK_URL });

const sent = await webhook.send({ content: 'Build succeeded ✅', username: 'CI Bot' });
await webhook.editMessage(sent.id, { content: 'Build succeeded ✅ (edited)' });
await webhook.deleteMessage(sent.id);
```

### 17.2 Create from a bot

```js
const hook = await channel.createWebhook({ name: 'Logger' });
await hook.send('Ready.');
```

### 17.3 `send()` options

`content`, `username`, `avatarURL`, `tts`, `embeds`, `files`, `components`, `poll`, `allowedMentions`, `flags`, `threadId`, `threadName`, `appliedTags`, `withComponents`.

---

## 18. Voice — Connections, Audio & Stage Channels

Voice lives in the separate `@discordjs/voice` package. You need the `GuildVoiceStates` intent, FFmpeg on your `PATH`, and the DAVE encryption package (`@snazzah/davey`).

### 18.1 Connecting

```js
import { entersState, joinVoiceChannel, VoiceConnectionStatus } from '@discordjs/voice';

const connection = joinVoiceChannel({
  channelId: channel.id,
  guildId: channel.guild.id,
  adapterCreator: channel.guild.voiceAdapterCreator,
  selfDeaf: true,
});

await entersState(connection, VoiceConnectionStatus.Ready, 20_000);
```

### 18.2 Audio building blocks

| Item | Purpose |
|---|---|
| `createAudioPlayer()` | Plays one stream |
| `createAudioResource()` | Wraps a file or stream |
| `StreamType` | Format of the input |
| `connection.subscribe(player)` | Send audio to the channel |

### 18.3 Playback

```js
import { AudioPlayerStatus, createAudioPlayer, createAudioResource } from '@discordjs/voice';

const player = createAudioPlayer();
const resource = createAudioResource('./song.mp3', { inlineVolume: true });
resource.volume.setVolume(0.5);

connection.subscribe(player);
player.play(resource);

player.on(AudioPlayerStatus.Idle, () => connection.destroy());
player.on('error', console.error);
// player.pause(), player.unpause(), player.stop()
```

### 18.4 Streaming a URL

```js
const stream = createAudioResource('https://example.com/audio.mp3');
player.play(stream);
```

Only stream audio you have the right to use.

### 18.5 Stage playback

```js
import { ChannelType } from 'discord.js';

if (channel.type === ChannelType.GuildStageVoice) {
  await channel.guild.members.me.voice.setSuppressed(false); // needs stage moderator rights
}
```

---

# Part IV — Events & Scheduling

## 19. The Complete Event Reference

Register with `client.on(Events.Name, handler)` or `client.once(...)`. Always use the `Events` enum: typos become visible errors in an editor.

### 19.1 Lifecycle and shards

`ClientReady`, `Invalidated`, `Error`, `Warn`, `Debug`, `CacheSweep`, `Raw`, `ShardReady`, `ShardDisconnect`, `ShardReconnecting`, `ShardResume`, `ShardError`

### 19.2 Messages, reactions, polls, typing

`MessageCreate`, `MessageUpdate`, `MessageDelete`, `MessageBulkDelete`, `MessageReactionAdd`, `MessageReactionRemove`, `MessageReactionRemoveAll`, `MessageReactionRemoveEmoji`, `MessagePollVoteAdd`, `MessagePollVoteRemove`, `TypingStart`

### 19.3 Members and users

`GuildMemberAdd`, `GuildMemberRemove`, `GuildMemberUpdate`, `GuildMemberAvailable`, `GuildMembersChunk`, `GuildBanAdd`, `GuildBanRemove`, `UserUpdate`, `PresenceUpdate`

### 19.4 Guilds, channels, roles

`GuildCreate`, `GuildDelete`, `GuildUpdate`, `GuildAvailable`, `GuildUnavailable`, `GuildAuditLogEntryCreate`, `GuildIntegrationsUpdate`, `ChannelCreate`, `ChannelUpdate`, `ChannelDelete`, `ChannelPinsUpdate`, `WebhooksUpdate`, `GuildRoleCreate`, `GuildRoleUpdate`, `GuildRoleDelete`, `InviteCreate`, `InviteDelete`

### 19.5 Threads

`ThreadCreate`, `ThreadUpdate`, `ThreadDelete`, `ThreadListSync`, `ThreadMemberUpdate`, `ThreadMembersUpdate`

### 19.6 Voice

`VoiceStateUpdate`, `VoiceServerUpdate`, `VoiceChannelEffectSend`

There is no separate join or leave event:

```js
import { Events } from 'discord.js';

client.on(Events.VoiceStateUpdate, (before, after) => {
  if (!before.channelId && after.channelId) console.log('joined', after.channelId);
  else if (before.channelId && !after.channelId) console.log('left', before.channelId);
  else if (before.channelId !== after.channelId) console.log('moved');
});
```

### 19.7 Stage instances

`StageInstanceCreate`, `StageInstanceUpdate`, `StageInstanceDelete`

### 19.8 Scheduled events

`GuildScheduledEventCreate`, `GuildScheduledEventUpdate`, `GuildScheduledEventDelete`, `GuildScheduledEventUserAdd`, `GuildScheduledEventUserRemove`

### 19.9 AutoMod

`AutoModerationRuleCreate`, `AutoModerationRuleUpdate`, `AutoModerationRuleDelete`, `AutoModerationActionExecution`

### 19.10 Interactions and permissions

`InteractionCreate`, `ApplicationCommandPermissionsUpdate`

### 19.11 Expressions and soundboard

`GuildEmojiCreate`, `GuildEmojiUpdate`, `GuildEmojiDelete`, `GuildStickerCreate`, `GuildStickerUpdate`, `GuildStickerDelete`, `GuildSoundboardSoundCreate`, `GuildSoundboardSoundUpdate`, `GuildSoundboardSoundDelete`, `GuildSoundboardSoundsUpdate`, `SoundboardSounds`

### 19.12 Monetisation

`EntitlementCreate`, `EntitlementUpdate`, `EntitlementDelete`, `SubscriptionCreate`, `SubscriptionUpdate`, `SubscriptionDelete`

---

## 20. Partials & Raw Gateway Events

### 20.1 Handling partials

With partials enabled (§2.2), an object may contain little more than an ID. **Check and fetch** before reading it.

```js
import { Events } from 'discord.js';

client.on(Events.MessageReactionAdd, async (reaction, user) => {
  if (user.bot) return;
  if (reaction.partial) await reaction.fetch();
  if (reaction.message.partial) await reaction.message.fetch();

  if (reaction.message.id !== ROLE_MESSAGE_ID || reaction.emoji.name !== '✅') return;
  const member = await reaction.message.guild.members.fetch(user.id);
  await member.roles.add(ROLE_ID);
});
```

> A **deleted** message cannot be fetched. You only get its IDs.

| Event on old data | Partials needed |
|---|---|
| Message delete/edit | `Message`, `Channel` |
| Reactions | `Message`, `Channel`, `Reaction` |
| Member leave | `GuildMember` |
| Poll votes | `Poll`, `PollAnswer` |
| DMs | `Channel` |

### 20.2 The raw packet

`Events.Raw` gives every gateway packet as plain data. Use it only when no normal event exists.

```js
import { Events, GatewayDispatchEvents } from 'discord.js';

client.on(Events.Raw, (packet) => {
  if (packet.t === GatewayDispatchEvents.MessageDelete) console.log(packet.d.id);
});
```

---

## 21. Presence, Status & Activity

### 21.1 Status (`PresenceUpdateStatus`)

| Status | Meaning |
|---|---|
| `Online` | Green |
| `Idle` | Yellow moon |
| `DoNotDisturb` | Red |
| `Invisible` | Appears offline |
| `Offline` | What others see |

### 21.2 `ActivityType`

| Type | Shows |
|---|---|
| `Playing` | Playing {name} |
| `Streaming` | Streaming {name}, needs a Twitch or YouTube `url` |
| `Listening` | Listening to {name} |
| `Watching` | Watching {name} |
| `Competing` | Competing in {name} |
| `Custom` | The text in `state` |

### 21.3 Setting presence

```js
import { ActivityType, PresenceUpdateStatus } from 'discord.js';

client.user.setPresence({
  status: PresenceUpdateStatus.Idle,
  activities: [{ name: 'over the server', type: ActivityType.Watching }],
});

client.user.setActivity('Live coding', { type: ActivityType.Streaming, url: 'https://twitch.tv/yourchannel' });
client.user.setActivity({ name: 'custom', type: ActivityType.Custom, state: 'Type /help' });
```

Set it after `ClientReady`, or pass `presence` in the `Client` options.

---

## 22. Background Tasks

discord.js has no task extension. Use timers.

### 22.1 Basic loop

```js
import { Events } from 'discord.js';
import { setInterval } from 'node:timers/promises';

client.once(Events.ClientReady, async () => {
  for await (const _ of setInterval(5000)) {
    console.log('tick');
  }
});
```

### 22.2 A safe reusable loop

This version never overlaps runs and survives errors.

```js
// utils/loop.js
export function startLoop(task, ms) {
  let timer;
  let stopped = false;

  async function run() {
    try {
      await task();
    } catch (error) {
      console.error('Task failed:', error);
    }
    if (!stopped) timer = setTimeout(run, ms);
  }

  run();
  return () => {
    stopped = true;
    clearTimeout(timer);
  };
}
```

### 22.3 Lifecycle

Start loops inside `ClientReady`, keep the returned `stop` function and call it on shutdown.

### 22.4 Daily schedules

```bash
npm install node-cron
```

```js
import cron from 'node-cron';

cron.schedule('0 9 * * *', () => channel.send('Good morning!'), { timezone: 'UTC' });
```

---

# Part V — Production

## 23. Command & Event Handlers (the "Cogs" of discord.js)

Keep one command or event per file and load them automatically.

```js
// src/commands/ping.js
import { SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder().setName('ping').setDescription('Check latency');

export async function execute(interaction) {
  await interaction.reply(`🏓 ${interaction.client.ws.ping} ms`);
}
```

```js
// src/events/welcome.js
import { Events } from 'discord.js';

export const name = Events.GuildMemberAdd;

export async function execute(member) {
  await member.guild.systemChannel?.send(`Welcome ${member}!`);
}
```

The loader is in §28.

---

## 24. Error Handling

### 24.1 Error types

| Error | Meaning |
|---|---|
| `DiscordjsError`, `DiscordjsTypeError`, `DiscordjsRangeError` | Wrong use of the library (`error.code`) |
| `DiscordAPIError` | Discord rejected the request (`code`, `status`) |
| `HTTPError` | Server-side HTTP failure |
| `RateLimitError` | Thrown only if you set `rejectOnRateLimit` |

Common API codes (`RESTJSONErrorCodes`): `UnknownMessage` (10008), `MissingAccess` (50001), `CannotSendMessagesToThisUser` (50007), `MissingPermissions` (50013), `InvalidFormBodyOrContentType` (50035).

```js
import { DiscordAPIError, RESTJSONErrorCodes } from 'discord.js';

try {
  await user.send('Hello');
} catch (error) {
  if (error instanceof DiscordAPIError && error.code === RESTJSONErrorCodes.CannotSendMessagesToThisUser) {
    console.log('DMs are closed.');
  } else {
    throw error;
  }
}
```

### 24.2 Global command error handler

```js
import { MessageFlags } from 'discord.js';

export async function runSafely(command, interaction) {
  try {
    await command.execute(interaction);
  } catch (error) {
    console.error(error);
    const reply = { content: 'Something went wrong.', flags: MessageFlags.Ephemeral };
    if (interaction.replied || interaction.deferred) await interaction.followUp(reply);
    else await interaction.reply(reply);
  }
}
```

### 24.3 Process safety net

```js
import { Events } from 'discord.js';

client.on(Events.Error, console.error);
process.on('unhandledRejection', (error) => console.error('Unhandled rejection:', error));
```

---

## 25. Rate Limits, Sharding & Logging

### 25.1 Rate limits

- Discord limits requests **per route** and **globally**.
- discord.js **queues and retries** automatically.
- Avoid request loops over every member.

```js
import { RESTEvents } from 'discord.js';

client.rest.on(RESTEvents.RateLimited, (info) => console.warn('Rate limited:', info.route, info.retryAfter));
```

### 25.2 Sharding

Required from **2,500 guilds**.

```js
// shard.js
import { ShardingManager } from 'discord.js';

const manager = new ShardingManager('./src/index.js', { token: process.env.DISCORD_TOKEN, totalShards: 'auto' });
manager.on('shardCreate', (shard) => console.log(`Shard ${shard.id} started`));
await manager.spawn();
```

```js
const counts = await client.shard.fetchClientValues('guilds.cache.size');
const total = counts.reduce((sum, n) => sum + n, 0);
```

A lighter option is in-process sharding: `new Client({ shards: 'auto', intents })`.

### 25.3 Logging

```js
import { Events } from 'discord.js';

const log = (level, text) => console.log(`${new Date().toISOString()} [${level}] ${text}`);
client.on(Events.Warn, (text) => log('WARN', text));
client.on(Events.Debug, (text) => log('DEBUG', text)); // very noisy
```

---

## 26. Best Practices & Security

### 26.1 Never hard-code secrets

```
# .env
DISCORD_TOKEN=your_token_here
```

Add `.env` and `node_modules/` to `.gitignore`. If a token leaks, **reset it** immediately.

### 26.2 Least-privilege intents

Enable only what you use.

### 26.3 Check permissions on destructive commands

`setDefaultMemberPermissions()` is only a default that server admins can change. Check `interaction.memberPermissions` and `member.bannable` in code too.

### 26.4 Defer early

Call `deferReply()` before anything slow.

### 26.5 Guard against DMs

```js
if (!interaction.inCachedGuild()) return;
```

### 26.6 Limit mentions

```js
const client = new Client({
  intents: [GatewayIntentBits.Guilds],
  allowedMentions: { parse: ['users'] },
});
```

### 26.7 Shut down cleanly

```js
for (const signal of ['SIGINT', 'SIGTERM']) {
  process.once(signal, async () => {
    await client.destroy();
    process.exit(0);
  });
}
```

### 26.8 Pin versions and test safely

Commit `package-lock.json`, deploy with `npm ci`, and test with a private server and a second bot token. Never `eval` user input.

---

## 27. Troubleshooting — The 25 Most Common Errors

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `message.content` is empty | No `MessageContent` | Enable it in code and portal |
| 2 | `Used disallowed intents` | Portal toggle off | Enable the privileged intent |
| 3 | `ClientMissingIntents` | No `intents` option | Pass `intents` |
| 4 | `TokenInvalid` | Wrong or missing token | Check `.env` and `--env-file` |
| 5 | Commands do not appear | Not registered | Run `deploy.js`, reload Discord |
| 6 | "The application did not respond" | No answer within 3 s | `deferReply()` |
| 7 | `Unknown interaction` (10062) | Too late, or two bot instances | Defer; stop the duplicate |
| 8 | `InteractionAlreadyReplied` | Replied twice | `followUp()` or `editReply()` |
| 9 | `Cannot use import statement` | CommonJS mode | `"type": "module"` |
| 10 | `ReferenceError: ... is not defined` | Missing import | Import it |
| 11 | `Cannot read properties of undefined` | Cache miss | `fetch()` the object |
| 12 | `Missing Access` (50001) | Bot cannot see the channel | Fix channel permissions |
| 13 | `Missing Permissions` (50013) | Permission or role order | Grant it; move bot role up |
| 14 | `Invalid Form Body` | Limit or bad field | Read the error's field path |
| 15 | Member events silent | No `GuildMembers` | Enable it |
| 16 | Old reactions ignored | No partials | See §20 |
| 17 | Buttons stop working | Collector ended | Handle in `InteractionCreate` |
| 18 | `ephemeral` deprecation warning | Old option | `flags: MessageFlags.Ephemeral` |
| 19 | `ready` deprecation warning | Old event name | `Events.ClientReady` |
| 20 | `bulkDelete` skips messages | Older than 14 days | Delete one by one |
| 21 | Voice never becomes ready | Old Node or missing DAVE package | Node 22.12+, `@snazzah/davey` |
| 22 | No sound | FFmpeg missing or no `subscribe()` | Check both |
| 23 | Forum post fails | No starter message | Pass `message` |
| 24 | AutoMod events silent | Missing intent | `AutoModerationExecution` |
| 25 | `ShardingRequired` | Over 2,500 guilds | See §25.2 |

---

## 28. Complete Runnable Project — "Studio Bot"

Slash commands, a button, a modal, an embed, event files, a background task and error handling.

```
studio-bot/
├── .env
├── package.json
└── src/
    ├── index.js
    ├── deploy.js
    ├── load.js
    ├── commands/
    │   ├── ping.js
    │   ├── about.js
    │   └── feedback.js
    └── events/
        ├── ready.js
        └── interaction.js
```

### `package.json`

```json
{
  "name": "studio-bot",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "deploy": "node --env-file=.env src/deploy.js",
    "start": "node --env-file=.env src/index.js"
  },
  "dependencies": {
    "discord.js": "14.28.1"
  }
}
```

### `.env`

```
DISCORD_TOKEN=your_token_here
CLIENT_ID=123456789012345678
GUILD_ID=123456789012345678
```

### `src/load.js`

```js
import { readdir } from 'node:fs/promises';

export async function loadModules(folder) {
  const dir = new URL(`./${folder}/`, import.meta.url);
  const files = (await readdir(dir)).filter((file) => file.endsWith('.js'));
  return Promise.all(files.map((file) => import(new URL(file, dir))));
}
```

### `src/index.js`

```js
import { Client, Collection, Events, GatewayIntentBits } from 'discord.js';
import { loadModules } from './load.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.commands = new Collection();
for (const command of await loadModules('commands')) {
  client.commands.set(command.data.name, command);
}

for (const event of await loadModules('events')) {
  const method = event.once ? 'once' : 'on';
  client[method](event.name, event.execute);
}

client.on(Events.Error, console.error);

await client.login(process.env.DISCORD_TOKEN);
```

### `src/deploy.js`

```js
import { REST, Routes } from 'discord.js';
import { loadModules } from './load.js';

const { DISCORD_TOKEN, CLIENT_ID, GUILD_ID } = process.env;
const body = (await loadModules('commands')).map((command) => command.data.toJSON());

await new REST().setToken(DISCORD_TOKEN).put(Routes.applicationGuildCommands(CLIENT_ID, GUILD_ID), { body });
console.log(`Registered ${body.length} commands.`);
```

### `src/commands/ping.js`

```js
import { SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder().setName('ping').setDescription('Check latency');

export async function execute(interaction) {
  await interaction.reply(`🏓 ${interaction.client.ws.ping} ms`);
}
```

### `src/commands/about.js`

```js
import {
  ActionRowBuilder,
  ButtonBuilder,
  ButtonStyle,
  EmbedBuilder,
  SlashCommandBuilder,
} from 'discord.js';

export const data = new SlashCommandBuilder().setName('about').setDescription('About this bot');

export async function execute(interaction) {
  const embed = new EmbedBuilder()
    .setTitle('Studio Bot')
    .setDescription('A small, production-shaped bot.')
    .setColor(0x5865f2);

  const button = new ButtonBuilder().setCustomId('hello').setLabel('Say hi').setStyle(ButtonStyle.Primary);

  await interaction.reply({ embeds: [embed], components: [new ActionRowBuilder().addComponents(button)] });
}
```

### `src/commands/feedback.js`

```js
import {
  LabelBuilder,
  ModalBuilder,
  SlashCommandBuilder,
  TextInputBuilder,
  TextInputStyle,
} from 'discord.js';

export const data = new SlashCommandBuilder().setName('feedback').setDescription('Send feedback');

export async function execute(interaction) {
  const input = new TextInputBuilder().setCustomId('text').setStyle(TextInputStyle.Paragraph).setMaxLength(500);

  const modal = new ModalBuilder()
    .setCustomId('feedback')
    .setTitle('Feedback')
    .addLabelComponents(new LabelBuilder().setLabel('Your feedback').setTextInputComponent(input));

  await interaction.showModal(modal);
}
```

### `src/events/ready.js`

```js
import { ActivityType, Events } from 'discord.js';

export const name = Events.ClientReady;
export const once = true;

export function execute(client) {
  console.log(`Logged in as ${client.user.tag}`);

  const update = () =>
    client.user.setActivity(`${client.guilds.cache.size} servers`, { type: ActivityType.Watching });

  update();
  setInterval(update, 10 * 60 * 1000);
}
```

### `src/events/interaction.js`

```js
import { Events, MessageFlags } from 'discord.js';

export const name = Events.InteractionCreate;

export async function execute(interaction) {
  try {
    if (interaction.isChatInputCommand()) {
      await interaction.client.commands.get(interaction.commandName)?.execute(interaction);
    } else if (interaction.isButton() && interaction.customId === 'hello') {
      await interaction.reply({ content: `Hi ${interaction.user}!`, flags: MessageFlags.Ephemeral });
    } else if (interaction.isModalSubmit() && interaction.customId === 'feedback') {
      const text = interaction.fields.getTextInputValue('text');
      console.log(`Feedback from ${interaction.user.tag}: ${text}`);
      await interaction.reply({ content: 'Thanks for your feedback!', flags: MessageFlags.Ephemeral });
    }
  } catch (error) {
    console.error(error);
    if (interaction.isRepliable() && !interaction.replied && !interaction.deferred) {
      await interaction
        .reply({ content: 'Something went wrong.', flags: MessageFlags.Ephemeral })
        .catch(console.error);
    }
  }
}
```

**Run it:**

```bash
npm install
npm run deploy
npm start
```

---

## 29. Master Cheat Sheet

### 🔑 Imports

```js
import { Client, Events, GatewayIntentBits, MessageFlags } from 'discord.js';
```

### ⚙️ Bot setup

```js
const client = new Client({ intents: [GatewayIntentBits.Guilds] });
client.once(Events.ClientReady, (c) => console.log(c.user.tag));
await client.login(process.env.DISCORD_TOKEN);
```

### 📨 Send

```js
await channel.send({ content: 'hi', embeds: [embed], components: [row], files: ['./a.png'] });
await interaction.reply({ content: 'hi', flags: MessageFlags.Ephemeral });
await interaction.editReply('edited');
await interaction.followUp('later');
```

### 🎨 Embed

```js
const e = new EmbedBuilder().setTitle('T').setDescription('D').setColor('Blurple').setTimestamp();
```

### 🔘 Button

```js
new ButtonBuilder().setCustomId('ok').setLabel('OK').setStyle(ButtonStyle.Success);
```

### 🗂️ Select

```js
new StringSelectMenuBuilder().setCustomId('pick').addOptions({ label: 'A', value: 'a' });
```

### 📝 Modal

```js
new LabelBuilder().setLabel('X').setTextInputComponent(
  new TextInputBuilder().setCustomId('x').setStyle(TextInputStyle.Short),
);
await interaction.showModal(modal);
```

### 🕒 Timestamps

```js
import { time, TimestampStyles } from 'discord.js';

time(new Date(), TimestampStyles.RelativeTime); // "a few seconds ago"
```

### 📋 Permissions

```js
member.permissions.has(PermissionFlagsBits.Administrator);
channel.permissionsFor(member).has(PermissionFlagsBits.ManageMessages);
```

### 🎭 Status and activity

```js
client.user.setPresence({ status: 'dnd', activities: [{ name: 'lofi', type: ActivityType.Listening }] });
```

### 🧵 Thread and forum

```js
await channel.threads.create({ name: 'New' });
await forum.threads.create({ name: 'Post', message: { content: 'Starter' } });
```

### 🔁 Loop

```js
setInterval(() => job().catch(console.error), 5 * 60 * 1000);
```

### 🧹 Purge

```js
await channel.bulkDelete(50, true);
```

### 🛡️ Error handling

```js
client.on(Events.Error, console.error);
process.on('unhandledRejection', console.error);
```

---

## 📚 Official Resources

| Resource | URL |
|---|---|
| Documentation | https://discord.js.org/docs |
| Official guide | https://discordjs.guide |
| GitHub | https://github.com/discordjs/discord.js |
| Discord Developer Docs | https://discord.com/developers/docs |

---

## 📄 License

MIT
