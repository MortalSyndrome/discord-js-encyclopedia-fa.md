# 📘 دایره‌المعارف کامل ساخت ربات دیسکورد با JavaScript
## از مبتدی تا حرفه‌ای

**discord.js 14.28.1** · Node.js 22.13+ · پروژه‌ی آموزشی: بات **Discy** در سرور **Nova City**

- **جلد اول (فصل ۱ تا ۱۸):** دوره‌ی قدم‌به‌قدم با چالش و جواب
- **جلد دوم (فصل ۱۹ تا ۴۷):** مرجع کامل

## 📑 فهرست

- فصل ۱: اولین خط، متغیر و نوع داده
- فصل ۲: شرط و تابع
- فصل ۳: Object، Array و حلقه
- فصل ۴: async، await، خطا و ماژول
- فصل ۵: آماده‌سازی
- فصل ۶: ساخت پروژه
- فصل ۷: بات آنلاین می‌شود
- فصل ۸: دستور `/ping`
- فصل ۹: هر دستور در یک فایل
- فصل ۱۰: Embed (کارت زیبا)
- فصل ۱۱: دکمه
- فصل ۱۲: Modal (فرم)
- فصل ۱۳: kick و timeout امن
- فصل ۱۴: دیتابیس SQLite و سیستم warn
- فصل ۱۵: رویدادها، XP و خوش‌آمدگویی
- فصل ۱۶: Voice
- فصل ۱۷: مثل حرفه‌ای‌ها
- فصل ۱۸: روشن نگه داشتن ۲۴ ساعته
- فصل ۱۹: معماری، نصب و ساختار پروژه
- فصل ۲۰: Intentها و Partialها
- فصل ۲۱: Client، Manager و Cache
- فصل ۲۲: Application، Team و OAuth2
- فصل ۲۳: Guild (سرور)
- فصل ۲۴: User و GuildMember
- فصل ۲۵: کانال‌ها
- فصل ۲۶: Message، فایل، Reaction و Poll
- فصل ۲۷: مرجع Embed
- فصل ۲۸: کامپوننت‌ها (دکمه، منو، Modal، V2)
- فصل ۲۹: Application Commandها
- فصل ۳۰: Interaction
- فصل ۳۱: Permission، Role، Timeout و Audit Log
- فصل ۳۲: AutoMod
- فصل ۳۳: Scheduled Events
- فصل ۳۴: Sticker، Emoji و Integration
- فصل ۳۵: Webhook
- فصل ۳۶: Voice و صدا
- فصل ۳۷: مرجع کامل رویدادها
- فصل ۳۸: Partialها در عمل و پکت خام
- فصل ۳۹: Status و Activity
- فصل ۴۰: کارهای پس‌زمینه
- فصل ۴۱: معماری Command و Event Handler
- فصل ۴۲: مدیریت خطا
- فصل ۴۳: Rate Limit، Sharding و Logging
- فصل ۴۴: امنیت و بهترین روش‌ها
- فصل ۴۵: عیب‌یابی، ۲۵ خطای رایج
- فصل ۴۶: پروژه‌ی کامل دوم، «Studio Bot»
- فصل ۴۷: چیت‌شیت

---

# 🎓 جلد اول: دوره‌ی آموزشی

هر کد را خودت تایپ و اجرا کن. برای بخش صفر فقط Node.js لازم است (فصل ۵، بخش ۵.۲). فایل تمرین را `test.js` نام بگذار.

# بخش صفر: زبان JavaScript

برای این بخش فقط Node.js لازم است (نصبش در فصل ۵، بخش ۵.۲ آمده؛ اول همان را انجام بده). یک پوشه‌ی `practice` بساز، فایل `test.js` داخلش بگذار و با `node test.js` اجرا کن.

# فصل ۱: اولین خط، متغیر و نوع داده

## ۱.۱ چاپ کردن

```js
console.log('Hello Nova City');
```

| کاراکتر | معنی |
|---|---|
| `console` | ترمینال برنامه |
| `.` | «از داخلِ آن» |
| `log` | ابزار چاپ |
| `(` | «ورودی را می‌دهم» |
| `'` | شروع متن |
| `Hello Nova City` | خود متن |
| `'` | پایان متن |
| `)` | پایان ورودی |
| `;` | پایان دستور |

اگر `'` آخر را پاک کنی، خطای `SyntaxError` می‌گیری: Node نمی‌فهمد متن کجا تمام شده.

## ۱.۲ متغیر

متغیر یعنی جعبه‌ای که اسم دارد.

```js
const serverName = 'Nova City';
let memberCount = 2000;
memberCount = memberCount + 1;
console.log(serverName, memberCount); // Nova City 2001
```

| تکه | معنی |
|---|---|
| `const` | جعبه‌ای که محتوایش عوض نمی‌شود |
| `let` | جعبه‌ای که محتوایش می‌تواند عوض شود |
| `serverName` | اسم به سبک camelCase: کلمه‌ی دوم با حرف بزرگ |
| `=` | «بریز داخل جعبه»، نه «مساوی است» |
| `+` | جمع |
| `,` | دو چیز را جدا می‌کند |
| `//` | توضیح برای انسان؛ Node نادیده‌اش می‌گیرد |

قاعده: همیشه `const`؛ فقط اگر لازم شد `let`.

## ۱.۳ نوع داده

| نوع | مثال | توضیح |
|---|---|---|
| String | `'hello'` | متن |
| Number | `42`، `3.5` | عدد |
| Boolean | `true`، `false` | درست یا غلط |
| `undefined` | مقداری داده نشده | |
| `null` | «عمداً خالی» | |

⚠️ ID دیسکورد را همیشه **متن** بنویس: `'123456789012345678'`. عددش آن‌قدر بزرگ است که Number دقتش را از دست می‌دهد.

## ۱.۴ متن با متغیر

```js
const name = 'Sara';
const level = 7;
console.log(`${name} reached level ${level}!`);
```

علامت `` ` `` (backtick، زیر کلید Esc) اجازه می‌دهد با `${ }` متغیر را داخل متن بگذاری.

## 🧩 چالش ۱

**سناریو:** پیام «Ali has 350 coins» را با دو متغیر بساز، بعد ۵۰ سکه اضافه کن و دوباره چاپ کن.

**جواب:**

```js
const username = 'Ali';
let coins = 350;
console.log(`${username} has ${coins} coins`);
coins += 50; // same as: coins = coins + 50
console.log(`${username} has ${coins} coins`);
```

---

# فصل ۲: شرط و تابع

## ۲.۱ شرط

```js
const warnings = 3;

if (warnings >= 3) {
  console.log('Timeout this member');
} else if (warnings > 0) {
  console.log('Watch this member');
} else {
  console.log('Clean record');
}
```

| تکه | معنی |
|---|---|
| `if` | اگر |
| `( )` | شرط داخل پرانتز |
| `>=` | بزرگ‌تر یا مساوی |
| `{ }` | کارهایی که با درست بودن شرط انجام می‌شود |
| `else if` | وگرنه اگر |
| `else` | در غیر این صورت |

| عملگر | معنی |
|---|---|
| `===` / `!==` | برابر / نابرابر |
| `&&` | «و»: هر دو درست |
| `\|\|` | «یا»: یکی کافی است |
| `!` | برعکس کن |

## ۲.۲ تابع

تابع مثل دستور پخت است: یک بار می‌نویسی، بارها استفاده می‌کنی.

```js
function welcome(name) {
  return `Welcome, ${name}!`;
}

const double = (number) => number * 2;

console.log(welcome('Sara'));
console.log(double(21));
```

| تکه | معنی |
|---|---|
| `function` | تعریف تابع |
| `welcome` | اسم تابع |
| `(name)` | ورودی (parameter) |
| `return` | خروجی را تحویل بده و تمام کن |
| `welcome('Sara')` | صدا زدن تابع |
| `=>` | شکل کوتاه تابع (arrow function) |
| `*` | ضرب |

## ۲.۳ خروج زودهنگام

```js
function canKick(isModerator, targetIsOwner) {
  if (!isModerator) return false;
  if (targetIsOwner) return false;
  return true;
}
```

حالت‌های بد را اول رد کن تا کد تو در تو نشود. در بات‌ها همه‌جا از این استفاده می‌کنیم.

## 🧩 چالش ۲

**سناریو:** تابعی بنویس که با گرفتن XP، لِول را برگرداند. هر ۱۰۰ امتیاز یک لِول است.

**جواب:**

```js
function levelFromXp(xp) {
  return Math.floor(xp / 100); // round down
}

console.log(levelFromXp(250)); // 2
```

---

# فصل ۳: Object، Array و حلقه

## ۳.۱ Object

چند مشخصه‌ی یک چیز، مثل کارت عضویت:

```js
const member = {
  name: 'Sara',
  level: 7,
  roles: ['Member', 'Helper'],
};

console.log(member.name);
member.level += 1;
const { name, level } = member; // destructuring
console.log(name, level);
```

`{ }` شیء می‌سازد، `key: value` یک مشخصه است و `.` آن را می‌خواند.

## ۳.۲ Array و متدها

```js
const names = ['Ali', 'Sara', 'Reza'];

console.log(names[0]);      // first item: counting starts at 0
console.log(names.length);  // 3
names.push('Mina');

for (const name of names) {
  console.log(`Hello ${name}`);
}

const short = names.filter((name) => name.length <= 3);
const upper = names.map((name) => name.toUpperCase());
const found = names.find((name) => name.startsWith('S'));
console.log(short, upper, found);
```

| متد | کار |
|---|---|
| `push` | به آخر اضافه کن |
| `filter` | موردهای دارای شرط |
| `map` | همه را تبدیل کن |
| `find` | اولین مورد دارای شرط |
| `sort` | مرتب کن |
| `join` | به هم بچسبان و متن بساز |

## 🧩 چالش ۳

**سناریو:** سه عضو با XP داری. نام‌ها را از بیشترین XP تا کمترین چاپ کن.

**جواب:**

```js
const members = [
  { name: 'Ali', xp: 120 },
  { name: 'Sara', xp: 900 },
  { name: 'Reza', xp: 430 },
];

members.sort((a, b) => b.xp - a.xp);

const text = members.map((m, i) => `${i + 1}. ${m.name} (${m.xp})`).join('\n');
console.log(text);
```

`\n` یعنی «برو خط بعد».

---

# فصل ۴: async، await، خطا و ماژول

## ۴.۱ چرا await؟

فرستادن پیام به دیسکورد زمان می‌برد. تابع بلافاصله یک **Promise** (قول) برمی‌گرداند. `await` یعنی «تا عمل شدن قول صبر کن». بقیه‌ی برنامه در این مدت کار می‌کند.

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function countdown() {
  console.log('Starting...');
  await sleep(1000);
  console.log('Done');
}

await countdown();
```

`ms` یعنی میلی‌ثانیه (۱۰۰۰ = یک ثانیه). `async` قبل از تابع اجازه‌ی استفاده از `await` را داخلش می‌دهد. برای `await` بیرون از تابع، فایل را `test.mjs` نام بگذار.

## ۴.۲ مدیریت خطا

```js
try {
  JSON.parse('not json');
} catch (error) {
  console.log('Something failed:', error.message);
}
```

`try` امتحان می‌کند و اگر خطا رخ داد، `catch` آن را می‌گیرد و برنامه نمی‌میرد.

## ۴.۳ ماژول

```js
// math.mjs
export const add = (a, b) => a + b;
```

```js
// main.mjs
import { add } from './math.mjs';
console.log(add(2, 3));
```

`export` یعنی «بیرون بده» و `import` یعنی «بیاور».

---

# بخش اول: اولین بات

# فصل ۵: آماده‌سازی

## ۵.۱ سه بازیگر داستان

- **Discord** مثل اداره‌ی پست است: پیام‌ها را می‌برد و می‌آورد.
- **بات تو** یک برنامه است که روی کامپیوترت اجرا می‌شود. اگر برنامه را ببندی، بات آفلاین می‌شود.
- **discord.js** مترجم بین برنامه‌ی تو و دیسکورد است.

## ۵.۲ نصب Node.js

مرورگر می‌تواند JavaScript را اجرا کند. **Node.js** همین کار را بیرون از مرورگر انجام می‌دهد.

روی Void Linux:

```bash
sudo xbps-install -S nodejs
node -v
npm -v
```

| تکه | معنی |
|---|---|
| `sudo` | با دسترسی مدیر اجرا کن |
| `xbps-install` | ابزار نصب برنامه در Void |
| `-` | از اینجا یک گزینه شروع می‌شود |
| `S` | اول فهرست بسته‌ها را به‌روز کن (Sync) |
| `nodejs` | اسم بسته |
| `node -v` | نسخه (version) نصب‌شده را نشان بده |
| `npm` | مدیر بسته‌های Node؛ کتابخانه‌ها را دانلود می‌کند |

عدد `node -v` باید `v22.13` یا بالاتر باشد.

## ۵.۳ ساخت بات در Developer Portal

1. به `https://discord.com/developers/applications` برو.
2. دکمه‌ی **New Application** را بزن و اسم `Discy` را بده.
3. در صفحه‌ی **General Information** مقدار **Application ID** را کپی کن.
4. به بخش **Bot** برو، **Reset Token** را بزن و توکن را کپی کن.

> ⚠️ **توکن رمز عبور بات است.** هر کسی آن را داشته باشد کنترل بات را دارد. آن را در چت، اسکرین‌شات یا GitHub نگذار. اگر لو رفت، فوراً Reset کن.

## ۵.۴ دعوت بات به سرور

در **OAuth2 → URL Generator** این‌ها را تیک بزن:

- در Scopes: گزینه‌ی `bot` و `applications.commands`
- در Bot Permissions: گزینه‌ی `View Channels` و `Send Messages`

لینک ساخته‌شده را باز کن و سرور را انتخاب کن. برای تمرین از یک سرور تستی استفاده کن، نه خود Nova City.

## ۵.۵ گرفتن Server ID

در دیسکورد: **User Settings → Advanced → Developer Mode** را روشن کن. بعد روی اسم سرور راست‌کلیک کن و **Copy Server ID** را بزن.

---

# فصل ۶: ساخت پروژه

## ۶.۱ دستورها

```bash
mkdir discy
cd discy
npm init -y
npm pkg set type=module
npm install discord.js
```

| تکه | معنی |
|---|---|
| `mkdir` | make directory: یک پوشه بساز |
| `discy` | اسم پوشه |
| `cd` | change directory: برو داخل پوشه |
| `npm init` | پروژه را شروع کن و `package.json` بساز |
| `-y` | به همه‌ی سؤال‌ها جواب yes بده |
| `npm pkg set` | یک مقدار را داخل `package.json` بنویس |
| `type=module` | از سبک جدید `import` استفاده می‌کنم |
| `npm install discord.js` | کتابخانه را دانلود کن |

بعد از این‌ها سه چیز جدید می‌بینی: `package.json` (شناسنامه‌ی پروژه)، `package-lock.json` (نسخه‌ی دقیق کتابخانه‌ها) و `node_modules` (خود کتابخانه‌ها؛ دست نزن).

## ۶.۲ فایل `.env`

در VS Code فایلی به اسم `.env` بساز:

```
DISCORD_TOKEN=paste_your_token_here
CLIENT_ID=paste_application_id_here
GUILD_ID=paste_server_id_here
```

- نقطه‌ی اول اسم `.env` یعنی فایل مخفی است.
- `=` یعنی «این اسم، این مقدار را دارد».
- دور `=` **فاصله نگذار**.
- اسم‌ها با حروف بزرگ و `_` نوشته می‌شوند. این یک قرارداد برای تنظیمات است.
- `GUILD` همان اسم فنی «سرور» در دیسکورد است.

## ۶.۳ فایل `.gitignore`

```
node_modules/
.env
```

هر خط یعنی: Git این را نبیند. `/` آخر یعنی این یک پوشه است.

---

# فصل ۷: بات آنلاین می‌شود

## ۷.۱ کل کد

فایل `index.js`:

```js
import { Client, Events, GatewayIntentBits } from 'discord.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.login(process.env.DISCORD_TOKEN);
```

اجرا:

```bash
node --env-file=.env index.js
```

`--env-file=.env` یعنی «قبل از اجرا، مقدارهای `.env` را بخوان». دو خط تیره `--` برای گزینه‌هایی است که اسم کامل دارند. برای توقف: `Ctrl + C`.

## ۷.۲ خط ۱

```js
import { Client, Events, GatewayIntentBits } from 'discord.js';
```

| کاراکتر / کلمه | معنی و دلیل |
|---|---|
| `import` | «از جای دیگری چیزی بیاور» |
| `{` | شروع فهرست چیزهایی که می‌خواهم |
| `Client` | قالب ساخت بات |
| `,` | جداکننده‌ی آیتم‌ها |
| `Events` | فهرست اسم رویدادها |
| `GatewayIntentBits` | فهرست intentها؛ Gateway یعنی اتصال زنده به دیسکورد |
| `}` | پایان فهرست |
| `from` | «از کجا؟» |
| `'` و `'` | شروع و پایان یک متن (string) |
| `discord.js` | اسم کتابخانه؛ اینجا نقطه بخشی از اسم است |
| `;` | پایان دستور، مثل نقطه‌ی آخر جمله |

مقایسه با Python که بلدی: این همان `from discord import Client` است، با ترتیب برعکس.

## ۷.۳ خط ۲

```js
const client = new Client({ intents: [GatewayIntentBits.Guilds] });
```

| کاراکتر / کلمه | معنی و دلیل |
|---|---|
| `const` | یک اسم می‌سازم که دوباره به چیز دیگری وصل نمی‌شود |
| `client` | اسمی که خودمان انتخاب کردیم (حرف کوچک) |
| `=` | مقدار سمت راست را در اسم سمت چپ بگذار |
| `new` | از روی قالب، یک نمونه‌ی جدید بساز |
| `Client` | قالب (class)، با حرف بزرگ |
| `(` | شروع ورودی‌ها |
| `{` | شروع یک **object**: مجموعه‌ی «اسم: مقدار»، شبیه dict |
| `intents` | اسم تنظیم: کدام خبرها را می‌خواهم |
| `:` | مقدارِ این اسم در ادامه است |
| `[` | شروع **array**، شبیه list |
| `GatewayIntentBits` | فهرست intentها |
| `.` | «از داخلش بردار» |
| `Guilds` | خبرهای مربوط به سرور و کانال‌ها |
| `]` | پایان array |
| `}` | پایان object |
| `)` | پایان ورودی‌ها |
| `;` | پایان دستور |

ترتیب بسته شدن همیشه برعکس باز شدن است: `({[` و بعد `]})`.

## ۷.۴ بلوک رویداد

```js
client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});
```

| کاراکتر / کلمه | معنی و دلیل |
|---|---|
| `client` | بات |
| `.` | دسترسی به چیزی داخل آن |
| `once` | «فقط **یک بار** گوش بده» |
| `(` | شروع ورودی‌ها |
| `Events.ClientReady` | رویداد «بات آماده شد» |
| `,` | ورودی دوم |
| `(readyClient)` | تابع یک ورودی می‌گیرد: باتِ آماده. اسمش دلخواه است |
| `=>` | arrow: «با این ورودی، کارِ بعدی را بکن» |
| `{` | شروع بدنه‌ی تابع |
| `console` | ترمینال برنامه |
| `log` | چاپ کن، مثل `print` |
| `` ` `` | backtick: متنی که می‌شود داخلش متغیر گذاشت، مثل f-string |
| `${` | از اینجا کد است نه متن |
| `readyClient.user.tag` | بات ← حساب کاربری آن ← اسمش |
| `}` | پایان کدِ داخل متن |
| `` ` `` | پایان متن |
| `)` | پایان `log` |
| `;` | پایان دستور |
| `}` | پایان بدنه‌ی تابع |
| `)` | پایان `once` |
| `;` | پایان دستور |

دو فاصله‌ی اول خط (indent) برای خوانایی است. برخلاف Python اجباری نیست، ولی همیشه رعایتش کن.

## ۷.۵ خط آخر

```js
client.login(process.env.DISCORD_TOKEN);
```

| تکه | معنی |
|---|---|
| `client.login` | وصل شو |
| `(` `)` | ورودی تابع |
| `process` | همین برنامه‌ی در حال اجرا |
| `.env` | تنظیمات محیطی برنامه |
| `.DISCORD_TOKEN` | مقداری که در فایل `.env` نوشتیم |

## 🧩 چالش ۴

**سناریو:** مدیر Nova City می‌خواهد بعد از آنلاین شدن Discy، در ترمینال ببیند بات در چند سرور است.

راهنمایی: تعداد سرورها در `readyClient.guilds.cache.size` است. اول خودت بنویس.

**جواب کامل:**

```js
import { Client, Events, GatewayIntentBits } from 'discord.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
  console.log(`Serving ${readyClient.guilds.cache.size} server(s)`);
});

client.login(process.env.DISCORD_TOKEN);
```

---

# فصل ۸: دستور `/ping`

Slash command دو مرحله دارد:

1. **ثبت:** به دیسکورد می‌گوییم چنین دستوری وجود دارد.
2. **پاسخ:** وقتی کسی آن را زد، بات جواب می‌دهد.

مثل رستوران: اول اسم غذا را در منو می‌نویسی، بعد وقتی سفارش دادند آن را می‌پزی.

## ۸.۱ ثبت دستور: `deploy.js`

```js
import { REST, Routes, SlashCommandBuilder } from 'discord.js';

const ping = new SlashCommandBuilder()
  .setName('ping')
  .setDescription('Check if Discy is alive');

const rest = new REST().setToken(process.env.DISCORD_TOKEN);

await rest.put(
  Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
  { body: [ping.toJSON()] },
);

console.log('Command registered.');
```

| تکه | معنی |
|---|---|
| `REST` | راه فرستادن درخواست تکی به دیسکورد (بدون اتصال زنده) |
| `Routes` | آدرس‌های آماده‌ی API |
| `SlashCommandBuilder` | سازنده‌ی تعریف دستور |
| `.setName('ping')` | اسم دستور؛ باید با حروف کوچک و بدون فاصله باشد |
| `.setDescription(...)` | توضیحی که کاربر زیر دستور می‌بیند |
| `.` در اول خط | ادامه‌ی خط قبل است (chaining) |
| `setToken` | بگو با کدام بات هستی |
| `await` | صبر کن تا این کار تمام شود |
| `put` | «فهرست دستورها را **جایگزین** کن» |
| `applicationGuildCommands(a, b)` | آدرس دستورهای بات `a` در سرور `b` |
| `body` | محتوای درخواست |
| `[ ]` | فهرست دستورها |
| `toJSON()` | تبدیل به شکلی که دیسکورد می‌فهمد؛ `()` یعنی اجرایش کن |
| `,` بعد از آخرین ورودی | مجاز است و اضافه کردن خط بعدی را راحت می‌کند |

```bash
node --env-file=.env deploy.js
```

فقط وقتی اسم، توضیح یا ورودی‌های دستور تغییر کرد دوباره اجرایش کن.

## ۸.۲ پاسخ دادن: `index.js`

```js
import { Client, Events, GatewayIntentBits } from 'discord.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'ping') {
    await interaction.reply('Pong!');
  }
});

client.login(process.env.DISCORD_TOKEN);
```

| تکه | معنی |
|---|---|
| `on` | **هر بار** گوش بده (فرقش با `once`) |
| `InteractionCreate` | کسی با بات تعامل کرد |
| `async` | داخل این تابع می‌خواهم از `await` استفاده کنم |
| `interaction` | اطلاعات همین تعامل: چه کسی، کجا، چه دستوری |
| `if` | اگر |
| `!` | «نه» |
| `isChatInputCommand()` | آیا slash command است؟ |
| `return` | از تابع خارج شو |
| `===` | دقیقاً برابر است؟ (`=` یعنی مقدار دادن، `===` یعنی مقایسه) |
| `await` | منتظر بمان تا پیام فرستاده شود |
| `reply` | جواب بده |

> دیسکورد فقط **۳ ثانیه** برای جواب اول صبر می‌کند.

## 🧩 چالش ۵

**سناریو:** عضوهای Nova City می‌گویند بات کند است. `/ping` باید تأخیر اتصال را هم نشان بدهد.

راهنمایی: تأخیر در `client.ws.ping` است.

**جواب کامل `index.js`:**

```js
import { Client, Events, GatewayIntentBits } from 'discord.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'ping') {
    await interaction.reply(`Pong! ${client.ws.ping} ms`);
  }
});

client.login(process.env.DISCORD_TOKEN);
```

در چند ثانیه‌ی اول ممکن است عدد `-1` ببینی، چون هنوز اندازه‌گیری نشده.

---

# فصل ۹: هر دستور در یک فایل

اگر ۵۰ دستور را در `index.js` بنویسی، پیدا کردن هیچ‌چیز ممکن نیست. ساختار جدید (شبیه Cog در `discord.py`):

```
discy/
├── .env
├── .gitignore
├── package.json
├── index.js
├── deploy.js
├── load.js
└── commands/
    ├── ping.js
    └── server.js
```

## ۹.۱ `commands/ping.js`

```js
import { SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('ping')
  .setDescription('Check if Discy is alive');

export async function execute(interaction) {
  await interaction.reply(`Pong! ${interaction.client.ws.ping} ms`);
}
```

| تکه | معنی |
|---|---|
| `export` | «فایل‌های دیگر اجازه دارند این را `import` کنند» |
| `data` | تعریف دستور |
| `function` | تعریف تابع |
| `execute` | کاری که هنگام اجرای دستور انجام می‌شود |
| `interaction.client` | خود بات، از داخل interaction |

## ۹.۲ `load.js`

```js
import { readdir } from 'node:fs/promises';

export async function loadCommands() {
  const folder = new URL('./commands/', import.meta.url);
  const files = await readdir(folder);
  const jsFiles = files.filter((file) => file.endsWith('.js'));
  return Promise.all(jsFiles.map((file) => import(new URL(file, folder))));
}
```

| تکه | معنی |
|---|---|
| `node:fs/promises` | ابزار داخلی Node برای کار با فایل (fs یعنی file system) |
| `readdir` | اسم فایل‌های یک پوشه را بخوان |
| `new URL(a, b)` | آدرس `a` را نسبت به `b` حساب کن |
| `./` | «همین پوشه» |
| `import.meta.url` | آدرس همین فایل |
| `filter` | فقط موردهایی که شرط را دارند نگه دار |
| `endsWith('.js')` | آیا اسم با `.js` تمام می‌شود؟ |
| `map` | روی هر مورد یک کار انجام بده و نتیجه‌ها را جمع کن |
| `import(...)` | فایل را همین الان بارگذاری کن |
| `Promise.all` | صبر کن تا **همه** تمام شوند |
| `return` | نتیجه را تحویل بده |

## ۹.۳ `deploy.js` جدید

```js
import { REST, Routes } from 'discord.js';
import { loadCommands } from './load.js';

const commands = await loadCommands();
const body = commands.map((command) => command.data.toJSON());

const rest = new REST().setToken(process.env.DISCORD_TOKEN);

await rest.put(
  Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
  { body },
);

console.log(`Registered ${body.length} command(s).`);
```

`{ body }` کوتاه‌شده‌ی `{ body: body }` است. `length` یعنی تعداد موردها.

## ۹.۴ `index.js` جدید

```js
import { Client, Collection, Events, GatewayIntentBits, MessageFlags } from 'discord.js';
import { loadCommands } from './load.js';

const client = new Client({ intents: [GatewayIntentBits.Guilds] });
const commands = new Collection();

for (const command of await loadCommands()) {
  commands.set(command.data.name, command);
}

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  const command = commands.get(interaction.commandName);
  if (!command) return;

  try {
    await command.execute(interaction);
  } catch (error) {
    console.error(error);
    if (!interaction.replied && !interaction.deferred) {
      await interaction.reply({ content: 'Something went wrong.', flags: MessageFlags.Ephemeral });
    }
  }
});

client.login(process.env.DISCORD_TOKEN);
```

| تکه | معنی |
|---|---|
| `Collection` | دفترچه‌ی «کلید ← مقدار»، مثل dict |
| `for (const x of y)` | برای هر `x` داخل `y` |
| `set(key, value)` | ذخیره کن |
| `get(key)` | پیدا کن |
| `try { }` | این کار را امتحان کن |
| `catch (error) { }` | اگر خطا داد، به‌جای خاموش شدن این کار را بکن |
| `&&` | «و» |
| `replied` / `deferred` | قبلاً جواب داده‌ایم؟ / گفته‌ایم «صبر کن»؟ |
| `MessageFlags.Ephemeral` | پیام را فقط همان کاربر ببیند |

## 🧩 چالش ۶

**سناریو:** مدیر Nova City دستور `/server` می‌خواهد که اسم سرور و تعداد اعضا را **فقط به خود درخواست‌کننده** نشان بدهد.

راهنمایی: `interaction.guild.name` و `interaction.guild.memberCount`. این دستور نباید در DM کار کند.

**جواب کامل `commands/server.js`:**

```js
import { InteractionContextType, MessageFlags, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('server')
  .setDescription('Show server information')
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const { name, memberCount } = interaction.guild;

  await interaction.reply({
    content: `${name} has ${memberCount} members.`,
    flags: MessageFlags.Ephemeral,
  });
}
```

`const { name, memberCount } = ...` یعنی این دو مقدار را از داخل object بیرون بکش.

بعد اجرا کن:

```bash
node --env-file=.env deploy.js
node --env-file=.env index.js
```

---

# بخش دوم: ظاهر و تعامل

از اینجا هر دستور جدید را در پوشه‌ی `commands` بساز و بعد `deploy.js` و `index.js` را دوباره اجرا کن. `index.js` فصل ۹ همه را خودکار پیدا می‌کند.

# فصل ۱۰: Embed (کارت زیبا)

### 📄 `commands/rules.js`

```js
import { EmbedBuilder, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder().setName('rules').setDescription('Show the server rules');

export async function execute(interaction) {
  const embed = new EmbedBuilder()
    .setTitle('Nova City Rules')
    .setColor(0x5865f2)
    .addFields(
      { name: '1. Be kind', value: 'No insults or harassment.' },
      { name: '2. No spam', value: 'Keep channels clean.' },
    )
    .setFooter({ text: 'Discy' })
    .setTimestamp();

  await interaction.reply({ embeds: [embed] });
}
```

| تکه | معنی |
|---|---|
| `EmbedBuilder` | سازنده‌ی کارت |
| `0x5865f2` | رنگ؛ `0x` یعنی عدد مبنای ۱۶، همان کد رنگ بدون `#` |
| `addFields` | ردیف‌های «عنوان + متن» |
| `embeds: [embed]` | آرایه است، چون هر پیام تا ۱۰ کارت می‌گیرد |

محدودیت‌ها: عنوان ۲۵۶، توضیح ۴۰۹۶، متن هر field ۱۰۲۴ کاراکتر و حداکثر ۲۵ field.

## 🧩 چالش ۷

**سناریو:** دستور `/profile` با ورودی اختیاری `user` بساز که اسم، عکس و تاریخ ساخت حساب را نشان دهد.

### 📄 `commands/profile.js`

```js
import { EmbedBuilder, SlashCommandBuilder, TimestampStyles, time } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('profile')
  .setDescription('Show a user profile')
  .addUserOption((option) => option.setName('user').setDescription('Whose profile'));

export async function execute(interaction) {
  const user = interaction.options.getUser('user') ?? interaction.user;

  const embed = new EmbedBuilder()
    .setTitle(user.displayName)
    .setThumbnail(user.displayAvatarURL({ size: 256 }))
    .addFields({ name: 'Account created', value: time(user.createdAt, TimestampStyles.LongDate) });

  await interaction.reply({ embeds: [embed] });
}
```

`??` یعنی «اگر سمت چپ خالی بود، سمت راست». `(option) => ...` تابعی است که تنظیمات ورودی را می‌گیرد.

---

# فصل ۱۱: دکمه

**سناریو:** رأی‌گیری برای شب بازی Nova City.

### 📄 `commands/gamenight.js`

```js
import { ActionRowBuilder, ButtonBuilder, ButtonStyle, MessageFlags, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder().setName('gamenight').setDescription('Who is joining tonight?');

export async function execute(interaction) {
  const joined = new Set();
  const button = new ButtonBuilder().setCustomId('join').setLabel('I am in').setStyle(ButtonStyle.Success);
  const row = new ActionRowBuilder().addComponents(button);

  const response = await interaction.reply({
    content: 'Game night! Players: 0',
    components: [row],
    withResponse: true,
  });

  const collector = response.resource.message.createMessageComponentCollector({ time: 60_000 });

  collector.on('collect', async (click) => {
    if (joined.has(click.user.id)) {
      await click.reply({ content: 'You already joined.', flags: MessageFlags.Ephemeral });
      return;
    }
    joined.add(click.user.id);
    await click.update(`Game night! Players: ${joined.size}`);
  });

  collector.on('end', async () => {
    button.setDisabled(true);
    await interaction.editReply({ components: [row] }).catch(console.error);
  });
}
```

| تکه | معنی |
|---|---|
| `Set` | فهرستی که تکراری قبول نمی‌کند |
| `setCustomId` | اسم مخفی دکمه |
| `ActionRowBuilder` | ردیف؛ دکمه باید داخل ردیف باشد |
| `withResponse: true` | پیام ساخته‌شده را به من برگردان |
| `collector` | گوش‌به‌زنگِ کلیک‌ها |
| `60_000` | شصت هزار میلی‌ثانیه؛ `_` فقط برای خوانایی است |
| `update` | همان پیام را تغییر بده |

نکته: collector فقط تا وقتی بات روشن است کار می‌کند.

## 🧩 چالش ۸

**سناریو:** دکمه‌ی دومی به اسم «Leave» اضافه کن.

**راه حل کامل `commands/gamenight.js`:**

```js
import { ActionRowBuilder, ButtonBuilder, ButtonStyle, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder().setName('gamenight').setDescription('Who is joining tonight?');

export async function execute(interaction) {
  const joined = new Set();
  const row = new ActionRowBuilder().addComponents(
    new ButtonBuilder().setCustomId('join').setLabel('I am in').setStyle(ButtonStyle.Success),
    new ButtonBuilder().setCustomId('leave').setLabel('Leave').setStyle(ButtonStyle.Danger),
  );

  const response = await interaction.reply({
    content: 'Game night! Players: 0',
    components: [row],
    withResponse: true,
  });

  const collector = response.resource.message.createMessageComponentCollector({ time: 60_000 });

  collector.on('collect', async (click) => {
    if (click.customId === 'join') joined.add(click.user.id);
    else joined.delete(click.user.id);
    await click.update(`Game night! Players: ${joined.size}`);
  });

  collector.on('end', async () => {
    await interaction.editReply({ components: [] }).catch(console.error);
  });
}
```

---

# فصل ۱۲: Modal (فرم)

### 📄 `commands/suggest.js`

```js
import {
  LabelBuilder,
  MessageFlags,
  ModalBuilder,
  SlashCommandBuilder,
  TextInputBuilder,
  TextInputStyle,
} from 'discord.js';

export const data = new SlashCommandBuilder().setName('suggest').setDescription('Send a suggestion');

export async function execute(interaction) {
  const id = `suggest:${interaction.id}`;
  const input = new TextInputBuilder().setCustomId('idea').setStyle(TextInputStyle.Paragraph).setMaxLength(500);
  const modal = new ModalBuilder()
    .setCustomId(id)
    .setTitle('Suggestion')
    .addLabelComponents(new LabelBuilder().setLabel('Your idea').setTextInputComponent(input));

  await interaction.showModal(modal);

  const submit = await interaction
    .awaitModalSubmit({ filter: (i) => i.customId === id, time: 120_000 })
    .catch(() => null);
  if (!submit) return;

  const idea = submit.fields.getTextInputValue('idea');
  console.log(`Suggestion from ${submit.user.tag}: ${idea}`);
  await submit.reply({ content: 'Thanks! Your idea was saved to the log.', flags: MessageFlags.Ephemeral });
}
```

`filter` مطمئن می‌شود فرمِ همین دفعه را گرفته‌ایم. `.catch(() => null)` یعنی اگر وقت تمام شد، به‌جای خطا `null` بده.

---

# بخش سوم: مدیریت و دیتابیس

# فصل ۱۳: kick و timeout امن

دو قانون: **کاربر** باید اجازه داشته باشد و **نقش بات** باید بالاتر از نقش هدف باشد. در دعوت بات، اجازه‌ی `Kick Members` و `Timeout Members` را هم بده.

### 📄 `utils/checks.js`

```js
export function checkTarget(interaction, target) {
  if (!target) return 'That user is not in this server.';
  if (target.id === interaction.user.id) return 'You cannot do that to yourself.';

  const isOwner = interaction.user.id === interaction.guild.ownerId;
  const higher = interaction.member.roles.highest.comparePositionTo(target.roles.highest) > 0;
  if (!isOwner && !higher) return 'That member has an equal or higher role than you.';

  if (!target.manageable) return 'My role is too low for that member.';
  return null;
}
```

تابع یا متن خطا را برمی‌گرداند یا `null` (یعنی مشکلی نیست).

### 📄 `commands/kick.js`

```js
import { InteractionContextType, MessageFlags, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';
import { checkTarget } from '../utils/checks.js';

export const data = new SlashCommandBuilder()
  .setName('kick')
  .setDescription('Kick a member')
  .addUserOption((o) => o.setName('member').setDescription('Who').setRequired(true))
  .addStringOption((o) => o.setName('reason').setDescription('Why'))
  .setDefaultMemberPermissions(PermissionFlagsBits.KickMembers)
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const target = interaction.options.getMember('member');
  const reason = interaction.options.getString('reason') ?? 'No reason given';

  const problem = checkTarget(interaction, target);
  if (problem) {
    await interaction.reply({ content: problem, flags: MessageFlags.Ephemeral });
    return;
  }

  await target.kick(reason);
  await interaction.reply(`Kicked **${target.user.tag}**. Reason: ${reason}`);
}
```

`..` یعنی «یک پوشه برگرد بالا». `**متن**` در دیسکورد متن را پررنگ می‌کند.

## 🧩 چالش ۹

**سناریو:** دستور `/mute` بساز که عضو را برای چند دقیقه timeout کند.

### 📄 `commands/mute.js`

```js
import { InteractionContextType, MessageFlags, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';
import { checkTarget } from '../utils/checks.js';

export const data = new SlashCommandBuilder()
  .setName('mute')
  .setDescription('Timeout a member')
  .addUserOption((o) => o.setName('member').setDescription('Who').setRequired(true))
  .addIntegerOption((o) =>
    o.setName('minutes').setDescription('How long').setMinValue(1).setMaxValue(40320).setRequired(true),
  )
  .setDefaultMemberPermissions(PermissionFlagsBits.ModerateMembers)
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const target = interaction.options.getMember('member');
  const minutes = interaction.options.getInteger('minutes', true);

  const problem = checkTarget(interaction, target);
  if (problem || !target.moderatable) {
    await interaction.reply({ content: problem ?? 'I cannot timeout that member.', flags: MessageFlags.Ephemeral });
    return;
  }

  await target.timeout(minutes * 60_000);
  await interaction.reply(`Muted **${target.user.tag}** for ${minutes} minutes.`);
}
```

`40320` دقیقه یعنی ۲۸ روز، سقف دیسکورد.

---

# فصل ۱۴: دیتابیس SQLite و سیستم warn

اگر هشدارها را در متغیر نگه داری، با خاموش شدن بات پاک می‌شوند. **SQLite** یک دیتابیس داخل یک فایل است و Node خودش آن را دارد (Node 22.13 به بالا؛ ممکن است هشدار `ExperimentalWarning` ببینی).

| مفهوم | تشبیه |
|---|---|
| table | یک برگه‌ی Excel |
| column | ستون |
| row | یک ردیف داده |

### 📄 `db.js`

```js
import { DatabaseSync } from 'node:sqlite';

export const db = new DatabaseSync('discy.db');

db.exec(`
  CREATE TABLE IF NOT EXISTS warnings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    guild_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    reason TEXT NOT NULL
  );
  CREATE TABLE IF NOT EXISTS levels (
    guild_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    xp INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (guild_id, user_id)
  );
`);
```

| تکه SQL | معنی |
|---|---|
| `CREATE TABLE IF NOT EXISTS` | اگر جدول نیست، بساز |
| `INTEGER` / `TEXT` | عدد صحیح / متن |
| `PRIMARY KEY` | شناسه‌ی یکتای هر ردیف |
| `AUTOINCREMENT` | شماره‌ی خودکار |
| `NOT NULL` | خالی نماند |
| `DEFAULT 0` | مقدار اولیه |

`discy.db` را به `.gitignore` اضافه کن.

### 📄 `commands/warn.js`

```js
import { InteractionContextType, MessageFlags, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';
import { db } from '../db.js';
import { checkTarget } from '../utils/checks.js';

export const data = new SlashCommandBuilder()
  .setName('warn')
  .setDescription('Warn a member')
  .addUserOption((o) => o.setName('member').setDescription('Who').setRequired(true))
  .addStringOption((o) => o.setName('reason').setDescription('Why').setRequired(true))
  .setDefaultMemberPermissions(PermissionFlagsBits.ModerateMembers)
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const target = interaction.options.getMember('member');
  const reason = interaction.options.getString('reason', true);

  const problem = checkTarget(interaction, target);
  if (problem) {
    await interaction.reply({ content: problem, flags: MessageFlags.Ephemeral });
    return;
  }

  db.prepare('INSERT INTO warnings (guild_id, user_id, reason) VALUES (?, ?, ?)')
    .run(interaction.guildId, target.id, reason);

  const { total } = db
    .prepare('SELECT COUNT(*) AS total FROM warnings WHERE guild_id = ? AND user_id = ?')
    .get(interaction.guildId, target.id);

  let extra = '';
  if (total >= 3 && target.moderatable) {
    await target.timeout(60 * 60_000, 'Reached 3 warnings');
    extra = ' Timed out for 1 hour.';
  }

  await interaction.reply(`Warned **${target.user.tag}** (${total} total).${extra}`);
}
```

| تکه | معنی |
|---|---|
| `INSERT INTO` | ردیف جدید اضافه کن |
| `?` | جای خالی امن؛ مقدارها در `run` داده می‌شوند |
| `prepare` | دستور SQL را آماده کن |
| `run` / `get` / `all` | اجرا / یک ردیف / همه‌ی ردیف‌ها |
| `SELECT COUNT(*) AS total` | ردیف‌ها را بشمار و اسمش را `total` بگذار |
| `WHERE` | فقط ردیف‌هایی که... |

> ⚠️ هرگز ورودی کاربر را با `${}` داخل SQL نگذار. این راهِ حمله‌ی **SQL Injection** است. همیشه `?`.

## 🧩 چالش ۱۰

**سناریو:** دستور `/warnings` فهرست هشدارهای یک عضو را نشان دهد.

### 📄 `commands/warnings.js`

```js
import { InteractionContextType, MessageFlags, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';
import { db } from '../db.js';

export const data = new SlashCommandBuilder()
  .setName('warnings')
  .setDescription('List warnings of a member')
  .addUserOption((o) => o.setName('member').setDescription('Who').setRequired(true))
  .setDefaultMemberPermissions(PermissionFlagsBits.ModerateMembers)
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const user = interaction.options.getUser('member', true);
  const rows = db
    .prepare('SELECT id, reason FROM warnings WHERE guild_id = ? AND user_id = ? ORDER BY id DESC LIMIT 10')
    .all(interaction.guildId, user.id);

  const list = rows.map((row) => `#${row.id}: ${row.reason}`).join('\n') || 'No warnings.';

  await interaction.reply({
    content: list.slice(0, 2000),
    flags: MessageFlags.Ephemeral,
    allowedMentions: { parse: [] },
  });
}
```

`slice(0, 2000)` چون هر پیام حداکثر ۲۰۰۰ کاراکتر است. `allowedMentions` جلوی ping شدن افراد از داخل متن دلیل را می‌گیرد.

---

# فصل ۱۵: رویدادها، XP و خوش‌آمدگویی

دستور را کاربر صدا می‌زند، ولی **رویداد** خودش اتفاق می‌افتد. برای هر رویداد یک فایل می‌سازیم.

قبل از ادامه: در Developer Portal، بخش Bot، گزینه‌ی **Server Members Intent** را روشن کن.

### 📄 `events/xp.js`

```js
import { Events } from 'discord.js';
import { db } from '../db.js';

export const name = Events.MessageCreate;

const lastGain = new Map();

export function execute(message) {
  if (message.author.bot || !message.inGuild()) return;

  const key = `${message.guildId}:${message.author.id}`;
  if (Date.now() - (lastGain.get(key) ?? 0) < 60_000) return;
  lastGain.set(key, Date.now());

  db.prepare(`
    INSERT INTO levels (guild_id, user_id, xp) VALUES (?, ?, 15)
    ON CONFLICT (guild_id, user_id) DO UPDATE SET xp = xp + 15
  `).run(message.guildId, message.author.id);
}
```

هر کاربر دقیقه‌ای یک بار XP می‌گیرد تا spam فایده نداشته باشد. `Date.now()` زمان فعلی به میلی‌ثانیه است. `ON CONFLICT ... DO UPDATE` یعنی «اگر ردیف از قبل هست، به‌جای ساختن، به‌روزش کن».

### 📄 `events/welcome.js`

```js
import { Events } from 'discord.js';

export const name = Events.GuildMemberAdd;

export async function execute(member) {
  await member.guild.systemChannel?.send(`Welcome to Nova City, ${member}!`);
}
```

`?.` یعنی «اگر وجود داشت ادامه بده، وگرنه هیچ کاری نکن».

### 📄 `commands/leaderboard.js`

```js
import { EmbedBuilder, InteractionContextType, SlashCommandBuilder } from 'discord.js';
import { db } from '../db.js';

export const data = new SlashCommandBuilder()
  .setName('leaderboard')
  .setDescription('Top 10 members')
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const rows = db
    .prepare('SELECT user_id, xp FROM levels WHERE guild_id = ? ORDER BY xp DESC LIMIT 10')
    .all(interaction.guildId);

  const text = rows
    .map((row, i) => `${i + 1}. <@${row.user_id}>: level ${Math.floor(row.xp / 100)} (${row.xp} XP)`)
    .join('\n');

  const embed = new EmbedBuilder().setTitle('Leaderboard').setDescription(text || 'Nobody has XP yet.');
  await interaction.reply({ embeds: [embed] });
}
```

`<@ID>` شکل خام mention است.

## ۱۵.۱ بارگذاری رویدادها

نسخه‌ی نهایی دو فایل:

### 📄 `load.js`

```js
import { readdir } from 'node:fs/promises';

export async function loadFolder(name) {
  const folder = new URL(`./${name}/`, import.meta.url);
  const files = await readdir(folder);
  const jsFiles = files.filter((file) => file.endsWith('.js'));
  return Promise.all(jsFiles.map((file) => import(new URL(file, folder))));
}

export const loadCommands = () => loadFolder('commands');
```

### 📄 `index.js`

```js
import { Client, Collection, Events, GatewayIntentBits, MessageFlags } from 'discord.js';
import { loadCommands, loadFolder } from './load.js';

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMembers,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.GuildVoiceStates,
  ],
});

const commands = new Collection();
for (const command of await loadCommands()) {
  commands.set(command.data.name, command);
}

for (const event of await loadFolder('events')) {
  client.on(event.name, async (...args) => {
    try {
      await event.execute(...args);
    } catch (error) {
      console.error(error);
    }
  });
}

client.once(Events.ClientReady, (readyClient) => {
  console.log(`Logged in as ${readyClient.user.tag}`);
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  const command = commands.get(interaction.commandName);
  if (!command) return;

  try {
    await command.execute(interaction);
  } catch (error) {
    console.error(error);
    const reply = { content: 'Something went wrong.', flags: MessageFlags.Ephemeral };
    const send = interaction.replied || interaction.deferred
      ? interaction.followUp(reply)
      : interaction.reply(reply);
    await send.catch(console.error);
  }
});

client.on(Events.Error, console.error);

client.login(process.env.DISCORD_TOKEN);
```

| تکه | معنی |
|---|---|
| `...args` | «همه‌ی ورودی‌ها، هر تعداد که بود» |
| `a ? b : c` | اگر `a` درست بود `b` وگرنه `c` |

---

# بخش چهارم: حرفه‌ای

# فصل ۱۶: Voice

```bash
npm install @discordjs/voice @snazzah/davey opusscript
sudo xbps-install -S ffmpeg
```

یک فایل صوتی که حق استفاده‌اش را داری با اسم `intro.mp3` کنار `index.js` بگذار و به بات اجازه‌ی `Connect` و `Speak` بده.

### 📄 `commands/intro.js`

```js
import { InteractionContextType, MessageFlags, SlashCommandBuilder } from 'discord.js';
import {
  AudioPlayerStatus,
  VoiceConnectionStatus,
  createAudioPlayer,
  createAudioResource,
  entersState,
  getVoiceConnection,
  joinVoiceChannel,
} from '@discordjs/voice';

export const data = new SlashCommandBuilder()
  .setName('intro')
  .setDescription('Play the Nova City intro')
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const channel = interaction.member.voice.channel;
  if (!channel) {
    await interaction.reply({ content: 'Join a voice channel first.', flags: MessageFlags.Ephemeral });
    return;
  }
  if (getVoiceConnection(channel.guild.id)) {
    await interaction.reply({ content: 'I am already playing.', flags: MessageFlags.Ephemeral });
    return;
  }

  await interaction.deferReply();

  const connection = joinVoiceChannel({
    channelId: channel.id,
    guildId: channel.guild.id,
    adapterCreator: channel.guild.voiceAdapterCreator,
  });

  try {
    await entersState(connection, VoiceConnectionStatus.Ready, 20_000);
  } catch (error) {
    connection.destroy();
    throw error;
  }

  const player = createAudioPlayer();
  connection.subscribe(player);
  player.on('error', console.error);
  player.once(AudioPlayerStatus.Idle, () => connection.destroy());
  player.play(createAudioResource('./intro.mp3'));

  await interaction.editReply('Playing the intro.');
}
```

`deferReply` لازم است، چون وصل شدن ممکن است بیشتر از ۳ ثانیه طول بکشد.

---

# فصل ۱۷: مثل حرفه‌ای‌ها

## ۱۷.۱ Git

```bash
git init
git add .
git commit -m "feat: first version of Discy"
```

قبل از `git add` مطمئن شو `.env` و `discy.db` در `.gitignore` هستند.

## ۱۷.۲ خاموش شدن تمیز

این را به `index.js` اضافه کن:

```js
for (const signal of ['SIGINT', 'SIGTERM']) {
  process.once(signal, async () => {
    await client.destroy();
    process.exit(0);
  });
}
```

## ۱۷.۳ چک‌لیست امنیت و کیفیت

- توکن فقط در `.env` است. اگر لو رفت، Reset کن.
- فقط intent و permissionهای لازم را فعال کن و هیچ‌وقت `Administrator` نده.
- ورودی کاربر را بررسی کن و در SQL فقط از `?` استفاده کن.
- هر کار طولانی‌تر از ۳ ثانیه: `deferReply`.
- از `discy.db` مرتب نسخه‌ی پشتیبان بگیر.
- یک بات جدا برای تست داشته باش.
- از ۲۵۰۰ سرور به بالا **Sharding** لازم است (`ShardingManager`).

---

# فصل ۱۸: روشن نگه داشتن ۲۴ ساعته

روی یک سرور لینوکسی (VPS) پروژه را ببر و با **pm2** اجرا کن:

```bash
npm ci --omit=dev
sudo npm install -g pm2
pm2 start index.js --name discy --node-args="--env-file=.env"
pm2 logs discy
pm2 save
pm2 startup
```

`pm2 startup` دستوری چاپ می‌کند که باید اجرایش کنی تا بعد از ریستارت سرور، بات خودکار بالا بیاید (روی توزیع‌های دارای systemd). `npm ci` دقیقاً نسخه‌های `package-lock.json` را نصب می‌کند.

## 🏁 چالش آخر

**سناریو:** مدیر Nova City دستور `/rank` می‌خواهد تا هر کس XP و لِول خودش را خصوصی ببیند.

### 📄 `commands/rank.js`

```js
import { InteractionContextType, MessageFlags, SlashCommandBuilder } from 'discord.js';
import { db } from '../db.js';

export const data = new SlashCommandBuilder()
  .setName('rank')
  .setDescription('Show your level')
  .setContexts(InteractionContextType.Guild);

export async function execute(interaction) {
  const row = db
    .prepare('SELECT xp FROM levels WHERE guild_id = ? AND user_id = ?')
    .get(interaction.guildId, interaction.user.id);
  const xp = row?.xp ?? 0;

  await interaction.reply({
    content: `Level ${Math.floor(xp / 100)} with ${xp} XP.`,
    flags: MessageFlags.Ephemeral,
  });
}
```

---

## 🛠 اگر کار نکرد

| مشکل | علت | راه حل |
|---|---|---|
| `TokenInvalid` | توکن غلط | `.env` |
| `Used disallowed intents` | intent در پورتال خاموش است | فصل ۱۵ |
| دستور دیده نمی‌شود | ثبت نشده | `deploy.js` و Reload |
| `Missing Permissions` | اجازه یا ترتیب نقش | نقش بات را بالا ببر |
| `Cannot find module` | مسیر `import` یا نصب | `./` و `../` را بررسی کن |
| `No such built-in module: node:sqlite` | Node قدیمی | 22.13 به بالا |
| صدا پخش نمی‌شود | ffmpeg نیست | فصل ۱۶ |
| `The application did not respond` | بات خاموش یا کند | ترمینال را بخوان |

**تمرین نهایی بدون جواب آماده:** دستور `/unwarn` با ورودی شماره‌ی هشدار (`DELETE FROM warnings WHERE id = ? AND guild_id = ?`). کدت را بفرست تا بررسی کنم.

---

# 📚 جلد دوم: دایره‌المعارف

دوره را تمام کردی. این جلد **مرجع** است: هر وقت چیزی لازم شد، فصلش را باز کن. مثال‌ها فرض می‌کنند متغیرهایی مثل `client`، `guild`، `channel` و `member` از قبل وجود دارند.

# فصل ۱۹: معماری، نصب و ساختار پروژه

discord.js سه ستون دارد: **Client** (اتصال بات)، **Event** (خبرهای دیسکورد) و **Manager** (نگهدارنده‌ی cache و رابط API).

```bash
npm init -y
npm pkg set type=module
npm install discord.js

# Voice support (FFmpeg must also be installed on your system)
npm install @discordjs/voice @snazzah/davey opusscript
```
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

# فصل ۲۰: Intentها و Partialها

Intent یعنی «کدام دسته از خبرها را بفرست». سه مورد ⭐ ممتازند و باید در پورتال هم روشن شوند.

| Intent | خبرها |
|---|---|
| `Guilds` | سرور، کانال، نقش، thread |
| `GuildMembers` ⭐ | ورود، خروج و تغییر اعضا |
| `GuildModeration` | ban و audit log |
| `GuildExpressions` | ایموجی، استیکر، soundboard |
| `GuildIntegrations` / `GuildWebhooks` / `GuildInvites` | اتصال‌ها / وب‌هوک / دعوت‌نامه |
| `GuildVoiceStates` | ورود و خروج voice |
| `GuildPresences` ⭐ | وضعیت آنلاین و فعالیت |
| `GuildMessages` / `DirectMessages` | پیام سرور / پیام خصوصی |
| `GuildMessageReactions` / `DirectMessageReactions` | واکنش‌ها |
| `GuildMessageTyping` / `DirectMessageTyping` | در حال تایپ |
| `MessageContent` ⭐ | متن، فایل و embed پیام |
| `GuildScheduledEvents` | رویدادهای زمان‌بندی‌شده |
| `AutoModerationConfiguration` / `AutoModerationExecution` | تغییر قانون / اجرای قانون |
| `GuildMessagePolls` / `DirectMessagePolls` | رأی نظرسنجی |

**Partial** یعنی شیء ناقص. بدون آن، رویداد مربوط به چیزی که در cache نیست نادیده گرفته می‌شود.

```js
import { Client, GatewayIntentBits, Partials } from 'discord.js';

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages, GatewayIntentBits.GuildMessageReactions],
  partials: [Partials.Message, Partials.Channel, Partials.Reaction],
});
```

# فصل ۲۱: Client، Manager و Cache

| کلاس | کاربرد |
|---|---|
| `Client` | بات متصل به Gateway |
| `REST` | فقط درخواست HTTP |
| `WebhookClient` | وب‌هوک بدون بات |
| `ShardingManager` | اجرای چند پردازه |

| عضو Client | معنی |
|---|---|
| `user`, `application` | حساب و اپلیکیشن بات |
| `guilds`, `channels`, `users` | Managerها |
| `ws.ping`, `uptime`, `isReady()` | تأخیر، مدت روشن بودن، آمادگی |
| `login()`, `destroy()` | وصل و قطع |

`cache` حافظه‌ی محلی و فوری است (ممکن است `undefined` بدهد). `fetch` اگر لازم باشد از API می‌پرسد و `await` می‌خواهد.

```js
const cached = client.channels.cache.get(channelId);    // instant, may be undefined
const fresh = await client.channels.fetch(channelId);   // cache first, then API
const forced = await client.users.fetch(userId, { force: true }); // always API
```

`Collection` همان `Map` است با متدهای `filter`، `find`، `map`، `some`، `reduce`، `first` و `random`.

```js
const bots = guild.members.cache.filter((member) => member.user.bot);
const admin = guild.roles.cache.find((role) => role.name === 'Admin');
const names = guild.channels.cache.map((c) => c.name);
```

# فصل ۲۲: Application، Team و OAuth2

`ClientApplication` شناسنامه‌ی بات است: `name`، `description`، `owner`، `commands`، `emojis`. اگر مالک یک تیم باشد، `owner` از نوع `Team` با `members` است.

```js
const app = await client.application.fetch();
console.log(app.name, app.owner);
```

ساخت لینک دعوت با scope و permission:

```js
import { OAuth2Scopes, PermissionFlagsBits } from 'discord.js';

const url = client.generateInvite({
  scopes: [OAuth2Scopes.Bot, OAuth2Scopes.ApplicationsCommands],
  permissions: [PermissionFlagsBits.ViewChannel, PermissionFlagsBits.SendMessages],
});
```

# فصل ۲۳: Guild (سرور)

| مشخصه | معنی |
|---|---|
| `id`, `name`, `description`, `ownerId` | پایه |
| `memberCount`, `createdAt` | تعداد اعضا، تاریخ ساخت |
| `premiumTier`, `premiumSubscriptionCount` | سطح و تعداد boost |
| `verificationLevel`, `explicitContentFilter`, `mfaLevel` | امنیت |
| `systemChannel`, `rulesChannel`, `afkChannel` | کانال‌های ویژه |
| `features`, `preferredLocale`, `vanityURLCode` | قابلیت‌ها، زبان، لینک اختصاصی |

| Manager | محتوا |
|---|---|
| `members`, `roles`, `channels` | اعضا، نقش‌ها، کانال‌ها |
| `bans`, `invites` | بن‌ها، دعوت‌ها |
| `emojis`, `stickers` | ایموجی و استیکر |
| `scheduledEvents`, `stageInstances`, `autoModerationRules` | رویداد، stage، AutoMod |

| متد | کار |
|---|---|
| `edit()`, `leave()` | ویرایش، خروج بات |
| `fetchOwner()` | مالک |
| `members.fetch()`, `members.search()` | گرفتن و جستجوی اعضا |
| `members.ban()`, `unban()`, `prune()` | بن، رفع بن، پاکسازی غیرفعال‌ها |
| `channels.create()`, `roles.create()` | ساخت |
| `fetchAuditLogs()`, `fetchWebhooks()` | گزارش‌ها، وب‌هوک‌ها |
| `iconURL()`, `bannerURL()` | تصاویر |

# فصل ۲۴: User و GuildMember

`User` حساب سراسری است و `GuildMember` همان فرد داخل یک سرور. از member با `member.user` به User می‌رسی.

| User | معنی |
|---|---|
| `id`, `username`, `globalName`, `displayName` | هویت |
| `bot`, `createdAt` | بات بودن، تاریخ ساخت |
| `displayAvatarURL()`, `send()` | عکس، پیام خصوصی |

| GuildMember | معنی |
|---|---|
| `nickname`, `joinedAt`, `premiumSince` | نام مستعار، ورود، boost |
| `roles.cache`, `roles.highest`, `permissions` | نقش و اجازه |
| `voice`, `presence` | وضعیت صدا و آنلاین |
| `manageable`, `kickable`, `bannable`, `moderatable` | آیا بات زورش می‌رسد؟ |
| `setNickname()`, `edit()` | تغییر |
| `kick()`, `ban()`, `timeout()` | مدیریت |
| `roles.add()`, `roles.remove()` | دادن و گرفتن نقش |
| `voice.setChannel()`, `setMute()`, `setDeaf()` | کنترل voice |

# فصل ۲۵: کانال‌ها

| `ChannelType` | نوع |
|---|---|
| `GuildText`, `GuildAnnouncement` | متنی، اعلانات |
| `GuildVoice`, `GuildStageVoice` | صوتی، stage |
| `GuildCategory` | دسته |
| `GuildForum`, `GuildMedia` | انجمن، رسانه |
| `PublicThread`, `PrivateThread`, `AnnouncementThread` | threadها |
| `DM`, `GroupDM`, `GuildDirectory` | خصوصی، گروهی، فهرست |

بررسی نوع: `isTextBased()`، `isVoiceBased()`، `isThread()`، `isSendable()`.

**کانال متنی:** ساخت، ارسال، خواندن تاریخچه و حذف گروهی (فقط پیام‌های جوان‌تر از ۱۴ روز).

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

**Voice:** `members`، `joinable`، `speakable`، `setBitrate()`، `setUserLimit()`، `setRTCRegion()`.

**Stage:** سخنران و شنونده دارد. `StageInstance` جلسه‌ی زنده‌ی آن است.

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

**Forum:** هر پست یک thread است و پیام اول اجباری است. `send()` ندارد.

```js
const post = await forum.threads.create({
  name: 'Bug report: login fails',
  message: { content: 'Steps to reproduce: ...' }, // required
  appliedTags: forum.availableTags.slice(0, 1).map((tag) => tag.id),
});
console.log(`${post}`);
```

**Thread:** گفتگوی فرعی که بعد از مدتی بایگانی می‌شود. متدهای دیگر: `fetchStarterMessage()`، `threads.fetchActive()`، `threads.fetchArchived()`.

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

# فصل ۲۶: Message، فایل، Reaction و Poll

| مشخصه‌ی پیام | معنی |
|---|---|
| `content`, `cleanContent` | متن خام و خوانا |
| `author`, `member`, `channel`, `guild` | چه کسی و کجا |
| `attachments`, `embeds`, `stickers`, `components` | ضمیمه‌ها |
| `mentions`, `reactions`, `reference`, `poll` | اشاره، واکنش، پاسخ، نظرسنجی |
| `createdAt`, `editedAt`, `url`, `pinned` | زمان، لینک، پین |
| `editable`, `deletable`, `pinnable` | اجازه‌ی بات |

| متد | کار |
|---|---|
| `reply()`, `edit()`, `delete()` | پاسخ، ویرایش، حذف |
| `react()`, `reactions.removeAll()` | واکنش |
| `pin()`, `unpin()` | پین |
| `forward()`, `crosspost()`, `startThread()`, `fetch()` | فوروارد، انتشار، thread، به‌روزرسانی |

ارسال و دریافت فایل:

```js
import { AttachmentBuilder } from 'discord.js';

const file = new AttachmentBuilder(Buffer.from('Hello'), { name: 'hello.txt' });
await channel.send({ files: [file] });

for (const attachment of message.attachments.values()) {
  console.log(attachment.name, attachment.size, attachment.contentType, attachment.url);
  const bytes = Buffer.from(await (await fetch(attachment.url)).arrayBuffer());
}
```

منتظر واکنش ماندن (نیازمند intent واکنش):

```js
const collected = await message.awaitReactions({
  filter: (reaction, user) => reaction.emoji.name === '✅' && !user.bot,
  max: 1,
  time: 30_000,
});
```

نظرسنجی؛ `duration` بر حسب ساعت است:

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

# فصل ۲۷: مرجع Embed

| بخش | سقف |
|---|---|
| title / description | ۲۵۶ / ۴۰۹۶ |
| fields | ۲۵ |
| نام / مقدار field | ۲۵۶ / ۱۰۲۴ |
| footer / author | ۲۰۴۸ / ۲۵۶ |
| مجموع متن / تعداد embed در پیام | ۶۰۰۰ / ۱۰ |

متدها: `setTitle`، `setDescription`، `setURL`، `setColor`، `setTimestamp`، `setAuthor`، `setFooter`، `setThumbnail`، `setImage`، `addFields`، `setFields`، `spliceFields`، `EmbedBuilder.from`.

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

# فصل ۲۸: کامپوننت‌ها (دکمه، منو، Modal، V2)

| `ButtonStyle` | کاربرد |
|---|---|
| `Primary` / `Secondary` | اصلی / فرعی |
| `Success` / `Danger` | تأیید / خطرناک |
| `Link` | باز کردن آدرس، بدون interaction |
| `Premium` | خرید |

دکمه با انتظار برای کلیک همان کاربر:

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

انواع منو: `StringSelectMenuBuilder`، `UserSelectMenuBuilder`، `RoleSelectMenuBuilder`، `ChannelSelectMenuBuilder`، `MentionableSelectMenuBuilder`.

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

**قانون چیدمان:** حداکثر ۵ ردیف؛ هر ردیف ۵ دکمه یا ۱ منو. `customId` تا ۱۰۰ کاراکتر.

**Modal:** فرم پاپ‌آپ. استایل ورودی `Short` یا `Paragraph` است.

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

**Components V2:** چیدمان جدید؛ همراه آن `content` و `embeds` قابل استفاده نیست.

```js
import { ContainerBuilder, MessageFlags, SeparatorBuilder, TextDisplayBuilder } from 'discord.js';

const container = new ContainerBuilder()
  .setAccentColor(0x5865f2)
  .addTextDisplayComponents(new TextDisplayBuilder().setContent('## Release notes'))
  .addSeparatorComponents(new SeparatorBuilder())
  .addTextDisplayComponents(new TextDisplayBuilder().setContent('Version 2 is out.'));

await channel.send({ components: [container], flags: MessageFlags.IsComponentsV2 });
```

# فصل ۲۹: Application Commandها

دو مرحله: **ثبت** تعریف دستور و **پاسخ** به آن.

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

دستور راست‌کلیک روی پیام یا کاربر:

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

| ورودی | خواندن |
|---|---|
| `addStringOption` / `addIntegerOption` / `addNumberOption` | `getString` / `getInteger` / `getNumber` |
| `addBooleanOption` / `addUserOption` | `getBoolean` / `getUser`, `getMember` |
| `addChannelOption` / `addRoleOption` | `getChannel` / `getRole` |
| `addMentionableOption` / `addAttachmentOption` | `getMentionable` / `getAttachment` |
| `addSubcommand` | `getSubcommand` |

**Autocomplete:** پیشنهاد زنده هنگام تایپ (حداکثر ۲۵). در `InteractionCreate` باید `isAutocomplete()` را هم هندل کنی.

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

اجازه و محل اجرا:

```js
import { Collection, InteractionContextType, PermissionFlagsBits, SlashCommandBuilder } from 'discord.js';

export const data = new SlashCommandBuilder()
  .setName('clean')
  .setDescription('Delete recent messages')
  .setDefaultMemberPermissions(PermissionFlagsBits.ManageMessages)
  .setContexts(InteractionContextType.Guild);
```

Cooldown دستی:

```js
const cooldowns = new Collection();

export function secondsLeft(key, seconds) {
  const until = cooldowns.get(key) ?? 0;
  if (Date.now() < until) return Math.ceil((until - Date.now()) / 1000);
  cooldowns.set(key, Date.now() + seconds * 1000);
  return 0;
}
```

ثبت سراسری یا مخصوص یک سرور:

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

# فصل ۳۰: Interaction

| تشخیص | نوع |
|---|---|
| `isChatInputCommand()`, `isContextMenuCommand()`, `isAutocomplete()` | دستورها |
| `isButton()`, `isAnySelectMenu()`, `isModalSubmit()` | کامپوننت‌ها |

| متد | کار |
|---|---|
| `reply`, `deferReply`, `editReply`, `followUp` | پاسخ، «در حال فکر»، ویرایش، پیام بعدی |
| `fetchReply`, `deleteReply` | خواندن و حذف |
| `update`, `deferUpdate` | تغییر پیام کامپوننت |
| `showModal` | باز کردن فرم؛ باید اولین پاسخ باشد |

```js
import { MessageFlags } from 'discord.js';

await interaction.deferReply({ flags: MessageFlags.Ephemeral });
await new Promise((resolve) => setTimeout(resolve, 5000)); // slow work
await interaction.editReply('Done!');
await interaction.followUp({ content: 'One more thing.', flags: MessageFlags.Ephemeral });
```

مهلت پاسخ اول **۳ ثانیه** و عمر توکن **۱۵ دقیقه** است.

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

# فصل ۳۱: Permission، Role، Timeout و Audit Log

| Flag | اجازه |
|---|---|
| `Administrator` | همه‌چیز |
| `ViewChannel`, `SendMessages`, `ReadMessageHistory` | دیدن، نوشتن، تاریخچه |
| `ManageGuild`, `ManageChannels`, `ManageRoles` | مدیریت |
| `KickMembers`, `BanMembers`, `ModerateMembers` | اخراج، بن، timeout |
| `ManageMessages`, `PinMessages` | مدیریت و پین پیام |
| `Connect`, `Speak`, `MoveMembers` | voice |

```js
import { PermissionFlagsBits } from 'discord.js';

member.permissions.has(PermissionFlagsBits.Administrator);
channel.permissionsFor(member)?.has(PermissionFlagsBits.AttachFiles);

await channel.permissionOverwrites.edit(guild.roles.everyone, { SendMessages: false });
```

**نقش‌ها:** بات فقط نقش‌های پایین‌تر از بالاترین نقش خودش را مدیریت می‌کند.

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

**Timeout** حداکثر ۲۸ روز است.

```js
await member.timeout(60 * 60 * 1000, 'Spamming'); // 1 hour
await member.timeout(null);                       // remove
```

**Audit log:** چه کسی چه کاری کرد.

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

# فصل ۳۲: AutoMod

سه جزء دارد: **Rule** (قانون)، **Trigger** (چه چیزی) و **Action** (چه کاری).

| Trigger | تشخیص |
|---|---|
| `Keyword` | کلمه و regex |
| `KeywordPreset` | فهرست آماده‌ی دیسکورد |
| `Spam`, `MentionSpam` | اسپم، mention زیاد |
| `MemberProfile` | نام و پروفایل |

| Action | کار |
|---|---|
| `BlockMessage` | مسدود کردن پیام |
| `SendAlertMessage` | هشدار به کانال |
| `Timeout` | سکوت موقت |
| `BlockMemberInteraction` | محدود کردن تعامل |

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
```js
await rule.setName('No invites v2');
await rule.setEnabled(false);
await rule.delete('Policy change');
```
```js
import { Events } from 'discord.js';

client.on(Events.AutoModerationActionExecution, (execution) => {
  console.log(execution.guild.id, execution.ruleId, execution.userId, execution.action.type);
});
```

# فصل ۳۳: Scheduled Events

سه نوع: voice، stage و external. نوع external مکان و زمان پایان می‌خواهد. مشخصه‌ها: `name`، `description`، `scheduledStartAt`، `status`، `entityType`، `userCount`، `url`.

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
```js
import { GuildScheduledEventStatus } from 'discord.js';

await event.setName('New name');
await event.setStatus(GuildScheduledEventStatus.Active);
await event.setStatus(GuildScheduledEventStatus.Completed);
const subscribers = await event.fetchSubscribers();
await event.delete();
```

# فصل ۳۴: Sticker، Emoji و Integration

`GuildEmoji` مال سرور است و `ApplicationEmoji` مال بات (همه‌جا کار می‌کند). Integration اتصال سرویس‌هایی مثل Twitch است.

```js
const sticker = await guild.stickers.create({ file: './cat.png', name: 'cool-cat', tags: '🐱' });
const emoji = await guild.emojis.create({ attachment: './party.png', name: 'party' });
await channel.send(`${emoji}`);
await emoji.delete('No longer needed');

// Works in every server the bot is in
const appEmoji = await client.application.emojis.create({ attachment: './logo.png', name: 'logo' });

const integrations = await guild.fetchIntegrations();
```

# فصل ۳۵: Webhook

آدرسی که با آن بدون بات پیام می‌فرستی. **آدرس وب‌هوک هم مثل توکن محرمانه است.**

```js
import { WebhookClient } from 'discord.js';

const webhook = new WebhookClient({ url: process.env.WEBHOOK_URL });

const sent = await webhook.send({ content: 'Build succeeded ✅', username: 'CI Bot' });
await webhook.editMessage(sent.id, { content: 'Build succeeded ✅ (edited)' });
await webhook.deleteMessage(sent.id);
```
```js
const hook = await channel.createWebhook({ name: 'Logger' });
await hook.send('Ready.');
```

گزینه‌های `send`: `content`، `username`، `avatarURL`، `embeds`، `files`، `components`، `threadId`، `flags`.

# فصل ۳۶: Voice و صدا

نیازها: پکیج `@discordjs/voice`، رمزنگاری DAVE، FFmpeg و intent `GuildVoiceStates`.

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

`AudioPlayer` پخش می‌کند، `AudioResource` منبع صداست و `subscribe` آن‌ها را به کانال وصل می‌کند.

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

پخش از آدرس (فقط صدایی که حق استفاده‌اش را داری):

```js
const stream = createAudioResource('https://example.com/audio.mp3');
player.play(stream);
```

سخنران شدن در stage:

```js
import { ChannelType } from 'discord.js';

if (channel.type === ChannelType.GuildStageVoice) {
  await channel.guild.members.me.voice.setSuppressed(false); // needs stage moderator rights
}
```

# فصل ۳۷: مرجع کامل رویدادها

ثبت با `client.on(Events.Name, handler)` یا `once`.

| دسته | رویدادها |
|---|---|
| چرخه‌ی عمر | `ClientReady`, `Invalidated`, `Error`, `Warn`, `Debug`, `CacheSweep`, `Raw` |
| Shard | `ShardReady`, `ShardDisconnect`, `ShardReconnecting`, `ShardResume`, `ShardError` |
| پیام | `MessageCreate`, `MessageUpdate`, `MessageDelete`, `MessageBulkDelete`, `TypingStart` |
| واکنش و poll | `MessageReactionAdd`, `MessageReactionRemove`, `MessageReactionRemoveAll`, `MessageReactionRemoveEmoji`, `MessagePollVoteAdd`, `MessagePollVoteRemove` |
| اعضا | `GuildMemberAdd`, `GuildMemberRemove`, `GuildMemberUpdate`, `GuildMemberAvailable`, `GuildMembersChunk`, `GuildBanAdd`, `GuildBanRemove`, `UserUpdate`, `PresenceUpdate` |
| سرور | `GuildCreate`, `GuildDelete`, `GuildUpdate`, `GuildAvailable`, `GuildUnavailable`, `GuildAuditLogEntryCreate`, `GuildIntegrationsUpdate` |
| کانال و نقش | `ChannelCreate`, `ChannelUpdate`, `ChannelDelete`, `ChannelPinsUpdate`, `WebhooksUpdate`, `GuildRoleCreate`, `GuildRoleUpdate`, `GuildRoleDelete`, `InviteCreate`, `InviteDelete` |
| Thread | `ThreadCreate`, `ThreadUpdate`, `ThreadDelete`, `ThreadListSync`, `ThreadMemberUpdate`, `ThreadMembersUpdate` |
| Voice و Stage | `VoiceStateUpdate`, `VoiceServerUpdate`, `VoiceChannelEffectSend`, `StageInstanceCreate`, `StageInstanceUpdate`, `StageInstanceDelete` |
| رویداد سرور | `GuildScheduledEventCreate`, `GuildScheduledEventUpdate`, `GuildScheduledEventDelete`, `GuildScheduledEventUserAdd`, `GuildScheduledEventUserRemove` |
| AutoMod | `AutoModerationRuleCreate`, `AutoModerationRuleUpdate`, `AutoModerationRuleDelete`, `AutoModerationActionExecution` |
| Interaction | `InteractionCreate`, `ApplicationCommandPermissionsUpdate` |
| ایموجی و صدا | `GuildEmojiCreate`, `GuildEmojiUpdate`, `GuildEmojiDelete`, `GuildStickerCreate`, `GuildStickerUpdate`, `GuildStickerDelete`, `GuildSoundboardSoundCreate`, `GuildSoundboardSoundUpdate`, `GuildSoundboardSoundDelete`, `GuildSoundboardSoundsUpdate`, `SoundboardSounds` |
| درآمد | `EntitlementCreate`, `EntitlementUpdate`, `EntitlementDelete`, `SubscriptionCreate`, `SubscriptionUpdate`, `SubscriptionDelete` |

رویداد جدای ورود و خروج voice وجود ندارد؛ خودت تشخیص می‌دهی:

```js
import { Events } from 'discord.js';

client.on(Events.VoiceStateUpdate, (before, after) => {
  if (!before.channelId && after.channelId) console.log('joined', after.channelId);
  else if (before.channelId && !after.channelId) console.log('left', before.channelId);
  else if (before.channelId !== after.channelId) console.log('moved');
});
```

# فصل ۳۸: Partialها در عمل و پکت خام

اول `partial` را بررسی و بعد `fetch` کن. پیام حذف‌شده قابل fetch نیست.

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

`Events.Raw` داده‌ی خام Gateway است؛ فقط وقتی رویداد آماده‌ای نیست:

```js
import { Events, GatewayDispatchEvents } from 'discord.js';

client.on(Events.Raw, (packet) => {
  if (packet.t === GatewayDispatchEvents.MessageDelete) console.log(packet.d.id);
});
```

# فصل ۳۹: Status و Activity

وضعیت‌ها: `Online`، `Idle`، `DoNotDisturb`، `Invisible`. فعالیت‌ها: `Playing`، `Streaming`، `Listening`، `Watching`، `Competing`، `Custom`.

```js
import { ActivityType, PresenceUpdateStatus } from 'discord.js';

client.user.setPresence({
  status: PresenceUpdateStatus.Idle,
  activities: [{ name: 'over the server', type: ActivityType.Watching }],
});

client.user.setActivity('Live coding', { type: ActivityType.Streaming, url: 'https://twitch.tv/yourchannel' });
client.user.setActivity({ name: 'custom', type: ActivityType.Custom, state: 'Type /help' });
```

# فصل ۴۰: کارهای پس‌زمینه

حلقه‌ی ساده:

```js
import { Events } from 'discord.js';
import { setInterval } from 'node:timers/promises';

client.once(Events.ClientReady, async () => {
  for await (const _ of setInterval(5000)) {
    console.log('tick');
  }
});
```

حلقه‌ی امن که اجراها روی هم نمی‌افتند و با خطا متوقف نمی‌شود:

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

زمان‌بندی روزانه با cron. رشته‌ی `'0 9 * * *'` یعنی «دقیقه ۰، ساعت ۹، هر روز»:

```bash
npm install node-cron
```
```js
import cron from 'node-cron';

cron.schedule('0 9 * * *', () => channel.send('Good morning!'), { timezone: 'UTC' });
```

# فصل ۴۱: معماری Command و Event Handler

هر دستور و رویداد در یک فایل؛ همان کار Cog در `discord.py`.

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

# فصل ۴۲: مدیریت خطا

| خطا | معنی |
|---|---|
| `DiscordjsError` | استفاده‌ی غلط از کتابخانه |
| `DiscordAPIError` | دیسکورد رد کرد (`code`، `status`) |
| `HTTPError` | خطای سمت سرور |
| `RateLimitError` | فقط با `rejectOnRateLimit` |

کدهای رایج: `10008` پیام نیست، `50001` دسترسی نیست، `50007` DM بسته، `50013` اجازه نیست، `50035` ورودی نامعتبر.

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

هندلر سراسری دستورها:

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

تور ایمنی پردازه:

```js
import { Events } from 'discord.js';

client.on(Events.Error, console.error);
process.on('unhandledRejection', (error) => console.error('Unhandled rejection:', error));
```

# فصل ۴۳: Rate Limit، Sharding و Logging

دیسکورد تعداد درخواست را محدود می‌کند. discord.js خودش صف می‌بندد؛ تو حلقه‌ی درخواست روی همه‌ی اعضا نساز.

```js
import { RESTEvents } from 'discord.js';

client.rest.on(RESTEvents.RateLimited, (info) => console.warn('Rate limited:', info.route, info.retryAfter));
```

از ۲۵۰۰ سرور به بالا sharding اجباری است:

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

ثبت لاگ:

```js
import { Events } from 'discord.js';

const log = (level, text) => console.log(`${new Date().toISOString()} [${level}] ${text}`);
client.on(Events.Warn, (text) => log('WARN', text));
client.on(Events.Debug, (text) => log('DEBUG', text)); // very noisy
```

# فصل ۴۴: امنیت و بهترین روش‌ها

توکن در `.env`:

```
# .env
DISCORD_TOKEN=your_token_here
```

دستور فقط در سرور:

```js
if (!interaction.inCachedGuild()) return;
```

محدود کردن mention تا کسی با بات `@everyone` نزند:

```js
const client = new Client({
  intents: [GatewayIntentBits.Guilds],
  allowedMentions: { parse: ['users'] },
});
```

خاموش شدن تمیز:

```js
for (const signal of ['SIGINT', 'SIGTERM']) {
  process.once(signal, async () => {
    await client.destroy();
    process.exit(0);
  });
}
```

همچنین: کمترین intent و permission، `deferReply` برای کار کند، بررسی اجازه در خود کد، `npm ci` در سرور و هرگز `eval` روی ورودی کاربر.

# فصل ۴۵: عیب‌یابی، ۲۵ خطای رایج

| # | مشکل | راه حل |
|---|---|---|
| ۱ | `content` خالی است | `MessageContent` را روشن کن |
| ۲ | `Used disallowed intents` | intent را در پورتال روشن کن |
| ۳ | `ClientMissingIntents` | `intents` بده |
| ۴ | `TokenInvalid` | `.env` و `--env-file` |
| ۵ | دستور دیده نمی‌شود | `deploy.js` و Reload |
| ۶ | `The application did not respond` | `deferReply()` |
| ۷ | `Unknown interaction` | دیر جواب دادی یا دو نسخه‌ی بات روشن است |
| ۸ | `InteractionAlreadyReplied` | `followUp()` |
| ۹ | `Cannot use import statement` | `"type": "module"` |
| ۱۰ | `is not defined` | `import` جا افتاده |
| ۱۱ | `Cannot read properties of undefined` | `fetch()` کن |
| ۱۲ | `Missing Access` | اجازه‌ی دیدن کانال |
| ۱۳ | `Missing Permissions` | اجازه یا ترتیب نقش |
| ۱۴ | `Invalid Form Body` | سقف‌ها و مسیر field خطا |
| ۱۵ | رویداد عضو نمی‌آید | `GuildMembers` |
| ۱۶ | واکنش پیام قدیمی نادیده است | Partials |
| ۱۷ | دکمه از کار می‌افتد | در `InteractionCreate` هندل کن |
| ۱۸ | هشدار `ephemeral` | `flags: MessageFlags.Ephemeral` |
| ۱۹ | هشدار `ready` | `Events.ClientReady` |
| ۲۰ | `bulkDelete` ناقص | پیام بالای ۱۴ روز |
| ۲۱ | voice آماده نمی‌شود | Node جدید و `@snazzah/davey` |
| ۲۲ | صدا ندارد | FFmpeg و `subscribe()` |
| ۲۳ | پست forum خطا می‌دهد | `message` بده |
| ۲۴ | رویداد AutoMod نمی‌آید | `AutoModerationExecution` |
| ۲۵ | `ShardingRequired` | فصل ۴۳ |

# فصل ۴۶: پروژه‌ی کامل دوم، «Studio Bot»

یک اسکلت تمیز و مستقل برای شروع پروژه‌های بعدی. **آن را در پوشه‌ی جدا بساز.**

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
```bash
npm install
npm run deploy
npm start
```

# فصل ۴۷: چیت‌شیت

**Import و راه‌اندازی**
```js
import { Client, Events, GatewayIntentBits, MessageFlags } from 'discord.js';
```
```js
const client = new Client({ intents: [GatewayIntentBits.Guilds] });
client.once(Events.ClientReady, (c) => console.log(c.user.tag));
await client.login(process.env.DISCORD_TOKEN);
```

**ارسال**
```js
await channel.send({ content: 'hi', embeds: [embed], components: [row], files: ['./a.png'] });
await interaction.reply({ content: 'hi', flags: MessageFlags.Ephemeral });
await interaction.editReply('edited');
await interaction.followUp('later');
```

**Embed، دکمه، منو، Modal**
```js
const e = new EmbedBuilder().setTitle('T').setDescription('D').setColor('Blurple').setTimestamp();
```
```js
new ButtonBuilder().setCustomId('ok').setLabel('OK').setStyle(ButtonStyle.Success);
```
```js
new StringSelectMenuBuilder().setCustomId('pick').addOptions({ label: 'A', value: 'a' });
```
```js
new LabelBuilder().setLabel('X').setTextInputComponent(
  new TextInputBuilder().setCustomId('x').setStyle(TextInputStyle.Short),
);
await interaction.showModal(modal);
```

**زمان، اجازه، وضعیت**
```js
import { time, TimestampStyles } from 'discord.js';

time(new Date(), TimestampStyles.RelativeTime); // "a few seconds ago"
```
```js
member.permissions.has(PermissionFlagsBits.Administrator);
channel.permissionsFor(member).has(PermissionFlagsBits.ManageMessages);
```
```js
client.user.setPresence({ status: 'dnd', activities: [{ name: 'lofi', type: ActivityType.Listening }] });
```

**Thread، حلقه، پاکسازی، خطا**
```js
await channel.threads.create({ name: 'New' });
await forum.threads.create({ name: 'Post', message: { content: 'Starter' } });
```
```js
setInterval(() => job().catch(console.error), 5 * 60 * 1000);
```
```js
await channel.bulkDelete(50, true);
```
```js
client.on(Events.Error, console.error);
process.on('unhandledRejection', console.error);
```

## منابع رسمی

- https://discord.js.org/docs
- https://discordjs.guide
- https://discord.com/developers/docs
