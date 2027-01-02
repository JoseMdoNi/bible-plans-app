<p align="center">
  <img src="docs/images/cover.png" alt="YOUS Bible App" width="100%">
</p>

<p align="center"><b>English</b> · <a href="README.it.md">Italiano</a></p>

<p align="center">
  <a href="https://bibleapp.yousmilano.com"><img src="https://img.shields.io/badge/Live-bibleapp.yousmilano.com-D9F21C?style=for-the-badge&labelColor=0B0D10" alt="bibleapp.yousmilano.com"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-0B0D10" alt="Next.js 16">
  <img src="https://img.shields.io/badge/TypeScript-3178C6" alt="TypeScript">
  <img src="https://img.shields.io/badge/Supabase-Postgres-3ECF8E" alt="Supabase Postgres">
  <img src="https://img.shields.io/badge/Tailwind-4-06B6D4" alt="Tailwind 4">
  <img src="https://img.shields.io/badge/PWA-iPhone_%2B_Android-FF2E88" alt="PWA">
</p>

# YOUS Bible App

The app young people at **YOUS Milano**, a church in Milan, use to read the Bible every day with their small group. It is live and used by real people.

> This is the project's **showcase**: vision, features, engineering decisions and code excerpts. The full code is private because the app is in use.

**On this page:** [Vision](#vision) · [My role](#my-role) · [Reading every day](#reading-every-day) · [Plans](#plans) · [Studying the Bible](#studying-the-bible) · [The passport](#the-passport) · [Tablet and desktop](#tablet-and-desktop) · [Leading](#leading-roles-and-panel) · [Technology](#technology)

## Vision

Reading the Bible alone is hard: you start with enthusiasm and stop after two weeks. In a group, someone is waiting for you, asks what you think and notices when you are missing.

**The goal** is for every young person to open the Bible each day, understand what they read and talk about it with their group. At YOUS these groups are called **Life**, and the app is built around them.

Four ideas follow from that and guide every choice:

1. **Together.** The group reads the same passage on the same day.
2. **One step a day.** Open the app and you see what to read today, plan by plan. One tap and you are in the text.
3. **Encourage whoever falls behind.** You can always catch up, late readers still earn the stamp, and no achievement rewards skipping.
4. **Understand, don't just tick.** Context, questions and the original text sit next to the passage.

Keeping you company is **Lo Yous**, a character whose mood changes: it reads with you, celebrates milestones and worries when you disappear.

## My role

I came up with the project and led it from the first idea to release: product rules, visual direction, content, testing, launch and the improvements that followed, listening to the people who use it.

## Reading every day

| Today | A day of the plan | The reading |
|:---:|:---:|:---:|
| <img src="docs/images/oggi.jpg" alt="Today page: each plan with its passages and comments" width="250"> | <img src="docs/images/giorno.jpg" alt="A day of a plan with friends: days in a row, who takes part and what to read" width="250"> | <img src="docs/images/lettura.jpg" alt="Genesis 4 in full screen" width="250"> |
| **The group's comments** | **The end of a plan** | **A verse** |
| <img src="docs/images/commenti.jpg" alt="The group's comments after the reading" width="250"> | <img src="docs/images/fine-lettura.jpg" alt="Lo Yous celebrates the end of a plan with the stamp and achievements" width="250"> | <img src="docs/images/versetto.jpg" alt="Tools on a verse: colours, note, save, copy, compare" width="250"> |

- **Today** shows each plan with its own path: the day's passages and, at the end, the comments. Start with whichever you like; what you have read stays marked.
- **One screen at a time.** Inside a plan you move downwards: first the day, then one passage per screen, then the comments, then the end. At the bottom of a passage, pull once more to reach the next one.
- **Just the day's verses.** If today is Mark 2:1-12 you see those verses, with the whole chapter one tap away.
- **Pick up at the verse.** Stop halfway and you start again where you were, even on another device.
- **The day is completed together.** In shared plans it closes once you pass through the group's comments: reading them is part of the reading, writing is optional. At the end Lo Yous celebrates, shows the stamps and achievements you just earned and offers the day to catch up on.
- After the reading people **comment**, reply and react with "Amen". In a Life plan, only the group sees it.
- Any verse can be **highlighted, annotated, saved, copied or compared**. Notes and highlights are visible only to their author.
- **Reminders** arrive at the time you choose: at most three a day, never at night.
- On first login everyone picks **the name or nickname they go by**; leaders always see the full name too.
- The app is in **Italian and English**.

## Plans

| Creating a plan | Normal or intense | Current plans | A personal topic |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/nuovo-piano.jpg" alt="First step: who the plan is for" width="250"> | <img src="docs/images/normale-intenso.jpg" alt="Normal and intense versions compared on a calendar" width="250"> | <img src="docs/images/piani.jpg" alt="List of current plans" width="250"> | <img src="docs/images/personali.jpg" alt="Personal plan areas" width="250"> |

There are **45 ready-made group plans**, 35 personal ones and one that covers the whole Bible in a year.

| Plan | For whom | What it is |
|---|---|---|
| **By book** | Life, group or alone | 29 journeys joining related books: Luke and Acts, or Daniel and Revelation |
| **By theme** | Life, group or alone | 16 journeys: the Gospels in chronological order, the parables, the story of Joseph, leading like Jesus |
| **Personal** | Alone, in private | 35 journeys in 8 areas: work, emotions, identity, relationships, faith and more |
| **Yearly** | Life, group or alone | The whole Bible in 365 days |
| **Welcome** | First-time visitors | 5 days, through a link and without an account |

Creating a plan takes four steps: with whom, which one, at what pace, starting when. You always choose the start day, even for a plan on your own: today or later. **The whole Life** is started by its leader and everyone takes part: anyone who joins halfway chooses whether to start from day 1 or catch up with the others. **A group** can be created by anyone, inviting whoever they like from the app or with a link, even after the plan has started. **Alone** is open to everyone at any time. You can follow as many plans at once as you like, alone or as a whole Life: the yearly plan and a book, for example. Life plans follow the calendar, so everyone reads the same passage; with friends or alone you can read ahead whenever you like. The leader can pause any of the Life's plans.

**Normal or intense.** Each of the 45 plans comes in two versions. The choice screen compares them: how many days, how many chapters and minutes a day, the end date and the calendar. The Pentateuch, for example, takes 90 days in the normal version and 50 in the intense one. With 18 intense plans you read the whole Bible in 298 days.

Personal plans touch sensitive topics, so they are private: neither the group nor the leader sees which ones you follow. The app states clearly that only the church's supervisors can.

## Studying the Bible

**Two versions side by side**, one verse per row:

<img src="docs/images/due-versioni.jpg" alt="Two Bible versions side by side" width="100%">

**Greek, Hebrew and Aramaic**: each word of the verse next to the original, with its pronunciation and its meaning in that place.

<img src="docs/images/greco.jpg" alt="John 1 with the Greek text word by word" width="100%">

<table><tr><td width="38%"><img src="docs/images/panoramica.jpg" alt="Book overview and reading questions" width="100%"></td><td valign="top">

**The book overview** answers four questions for all 66 books:

- **Who** wrote it, and to whom
- **What** it tells, with chapter references
- **Where** it happens, and where those places are today
- **When** it was written

**While you read** offers five questions:

1. What is the main theme?
2. What is the context?
3. What does it say about God?
4. What does it say about people and about me?
5. What can I put into practice today?

There is also an **outline of every chapter** and **recommended books** to go deeper.

</td></tr></table>

## The passport

Every finished plan earns a **stamp** drawn for that journey. There are also **100 hidden achievements**: you only see the silhouette, and the rule is revealed when you unlock it.

<img src="docs/images/passaporto-computer.jpg" alt="Stamps and achievements in the passport" width="100%">

Personal plans appear only as a number: which ones they were is never shown.

Achievements and stamps also unlock pieces to dress up your own **Lo Yous**: 67 shapes, 63 colours and 83 accessories.

<img src="docs/images/lo-yous.jpg" alt="Lo Yous with different shapes, colours and accessories" width="100%">

## Tablet and desktop

It is not a stretched phone screen. On tablets the text and the study panel sit side by side; on desktop the menu moves to the left and all of today's plans fit on one screen.

| Tablet: reading a plan | Tablet: the Hebrew alongside | Tablet: groups in the panel |
|:---:|:---:|:---:|
| <img src="docs/images/tablet-lettura.jpg" alt="Reading a plan on a tablet" width="100%"> | <img src="docs/images/tablet-ebraico.jpg" alt="Genesis 1 on a tablet with the Hebrew text" width="100%"> | <img src="docs/images/tablet-pannello.jpg" alt="Groups in the panel on a tablet" width="100%"> |

<img src="docs/images/computer-oggi.jpg" alt="Today page on desktop with plans side by side" width="100%">

<img src="docs/images/computer-piano.jpg" alt="A day of a plan on desktop, as seen by the leader" width="100%">

## Leading: roles and panel

| | Member | Leader | Supervisor | Admin |
|---|:---:|:---:|:---:|:---:|
| Read, comment, create group or solo plans | ✓ | ✓ | ✓ | ✓ |
| Start and pause the Life's plan | | ✓ | ✓ | ✓ |
| See who has fallen behind | | own Life | all | all |
| Create accounts | | own Life | ✓ | ✓ |
| Change names and passwords, delete an account | | members of own Life | ✓ | ✓ |
| Manage people, groups, reports and newcomers | | | ✓ | ✓ |
| Yearly report | | | ✓ | ✓ |
| Appoint admins and reset a Life's data | | | | ✓ |

Someone can be a **member of one Life and the leader of another**: their powers apply only in the group they lead. Someone preparing to lead can be a **leader in training**: they add people and start plans for their group, but can't see who reads or who is behind. The Life's leader chooses them.

<table><tr><td width="30%"><img src="docs/images/leader-persona.jpg" alt="A member's page as seen by their leader" width="100%"></td><td valign="top">

**A page for each member.** From their phone, leaders see where each person is in the Life's plans, correct a name, give a new password to someone who forgot it, choose who is in training and delete an account created by mistake.

This covers only the members of their own Life. Personal plans don't appear: they stay private from leaders too.

</td></tr></table>

<table><tr><td width="30%"><img src="docs/images/leader-piano.jpg" alt="List of how people are doing in a plan" width="100%"></td><td valign="top">

**How they are doing.** Inside each Life plan the leader opens the list of people: how many days they have read, who has read today and who is behind, with those who need it most at the top. Supervisors and admins see it for every Life.

In Life plans members only see how many have already read, without names: it is there to encourage, not to compare.

</td></tr></table>

**Home.** First what needs doing, then the most common actions and how reading is going.

<img src="docs/images/pannello-inizio.jpg" alt="Panel home page" width="100%">

**People.** Instant search and a status showing who is reading, slowing down or has stopped. It is there to know whom to call, not to rank anyone.

<img src="docs/images/pannello-persone.jpg" alt="List of people with their status" width="100%">

**A person's page.** Plans, stamps, role, groups and forgotten password in one place.

<img src="docs/images/pannello-persona.jpg" alt="A person page" width="100%">

**Yearly report.** Aggregate numbers only, never names, with slides ready to download and project.

<img src="docs/images/pannello-report.jpg" alt="Yearly report with slides" width="100%">

## Technology

| Technology | Used for | Why this one |
|---|---|---|
| **Next.js 16 and React 19** | Pages and server | One project for interface and logic |
| **TypeScript** | All the code | Many mistakes surface before release |
| **Supabase (Postgres)** | Data and sign-in | Relational data, with permissions written in the database |
| **Tailwind 4** | Styling | Consistent look with little code |
| **PWA** | Install and notifications | Opens from a link, no app stores |
| **Vercel** | Hosting | Every change goes live by itself |

```mermaid
flowchart LR
  A["Phone, tablet, desktop<br/>PWA"] --> B["Next.js<br/>server on Vercel"]
  B --> C[("Postgres<br/>Supabase")]
  C --> D["Row-level permissions"]
  E["Database scheduler<br/>every 15 minutes"] --> B
  B --> F["Push notifications"]
  F --> A
```

**In numbers:** about 13,300 lines of TypeScript · 51 database schema changes · over 500 checks on permissions and rules · 126 code tests · 443,000 Greek, Hebrew and Aramaic words to explore.

📐 **[Engineering decisions](docs/engineering.md)**: the problems, the alternatives, what I chose and what it cost.

### Code excerpts

| File | What it shows |
|---|---|
| [`verse-marks.sql`](code/verse-marks.sql) | The personal notes table and its permissions |
| [`verse-marks.test.sql`](code/verse-marks.test.sql) | The checks proving nobody else can read them |
| [`timeout.ts`](code/timeout.ts) | A time limit on every request |
| [`in-blocks.ts`](code/in-blocks.ts) | Reading in blocks past the 1000-row limit |
| [`in-blocks.test.ts`](code/in-blocks.test.ts) | Tests for the file above |

These are excerpts to read: they do not run the app on their own.

## Sources and rights

People and groups in the images are invented. Bible texts: Bibbia della libertà italiana, Riveduta 1927 and Berean Standard Bible, all public domain. Original texts: [STEP Bible](https://www.stepbible.org), Tyndale House, CC BY 4.0.

All rights reserved: you may look, not reuse. See [LICENSE](LICENSE). The YOUS name and logo belong to YOUS Milano.
