[← Back to the showcase](../README.md) · [Italiano](ingegneria.md)

# Engineering decisions

For each choice: the problem, the alternatives, what was decided and what it cost.

**Contents:** [Web app](#1-a-web-app-instead-of-the-stores) · [Permissions](#2-permissions-live-in-the-database) · [Server in between](#3-the-browser-never-talks-to-the-database) · [Accounts](#4-accounts-without-email) · [Privacy](#5-privacy-for-sensitive-data) · [Days and stamps](#6-days-and-stamps-without-duplicates) · [Failures](#7-when-the-database-does-not-answer) · [Notifications](#8-notifications-that-do-not-wear-people-out) · [Greek and Hebrew](#9-greek-and-hebrew-word-by-word) · [Screens](#10-one-codebase-for-every-screen) · [Languages](#11-two-languages) · [Testing](#12-how-it-is-tested)

## 1. A web app instead of the stores

**Problem.** People have different phones, and the app has to reach everyone on the same evening through a link in a chat.

**Alternatives.** Two native apps, or a hybrid app published in the stores.

**Decision.** An installable web app (PWA) without extra libraries: a manifest and a small service worker. A fix is live within minutes, with no store review.

**Cost.** On iPhone, notifications only work once the app has been added to the Home Screen, so the app explains how, step by step, from the first visit.

## 2. Permissions live in the database

**Problem.** Members, leaders, supervisors and admins see different things. If the check lived only in the pages, forgetting it once would expose the wrong data.

**Decision.** Every table has row-level rules (Postgres Row Level Security). Sensitive operations go through database functions that check who is calling.

**Cost.** SQL rules are harder to write and debug, so they have their own automated checks, described in [section 12](#12-how-it-is-tested).

Example: [the notes table](../code/verse-marks.sql) and [its checks](../code/verse-marks.test.sql).

## 3. The browser never talks to the database

**Problem.** Supabase lets the browser read data directly. It is convenient but exposes more surface.

**Decision.** Every request goes through our server, which uses that person's session. The browser may only connect to the app's own domain, and a page security policy blocks everything else.

**Cost.** One more hop per request and no real-time updates. One reading a day does not need them.

## 4. Accounts without email

**Problem.** Many young people do not use email, and open registration would have let anyone in.

**Decision.** The leader creates the account: a username, a temporary password and a button to send them in a chat. The password must be changed at first sign-in.

**Cost.** Anyone who forgets a password has to ask a person. For a group that meets every week, that is acceptable.

## 5. Privacy for sensitive data

The app is about faith and, in personal plans, about topics such as grief, anxiety or addiction.

- **Collect the minimum.** Using the app requires neither an email nor an age.
- **Notes and highlights** are readable only by their author. Not even by the admin.
- **Personal plans** appear on the passport only as a number. The app says who can see them before you start.
- **The yearly report** uses totals only, never names.
- **Personal pages** are not stored in the phone's offline cache.
- **Deleting an account** also deletes its data.

## 6. Days and stamps without duplicates

**Problem.** A group's "day 12" depends on its start date, its pauses and the time zone. And two quick taps on the last day could award two stamps.

**Decision.** Days are always computed in Rome time, minus paused days. The database checks that the day is open and awards the stamp in the same operation as the tick. A uniqueness rule guarantees one stamp per plan, normal or intense. Each run remembers its own version, so nothing changed for people who were already reading.

**Result.** Even with simultaneous requests, or when rereading a finished plan, there is still one stamp.

## 7. When the database does not answer

**Problem.** With a slow database, a page could hang or, worse, treat someone as signed out.

**Decision.** Every request has an [8-second limit](../code/timeout.ts). The code tells "you are not signed in" apart from "I cannot find out": in the second case it shows "Try again" and nobody is signed out.

Another hidden limit: responses stop at 1000 rows without warning. People with many notes saw only some of them, so they are now [read in blocks](../code/in-blocks.ts).

## 8. Notifications that do not wear people out

**Problem.** One reminder helps; ten make people uninstall the app.

**Decision.** Every 15 minutes the database decides whom to notify and the server sends. The limits live in one place:

- at most three reminders a day;
- a separate limit for replies and invitations;
- silence from 22:30 to 7:30;
- every type can be turned off.

**Cost.** A notification may arrive a few minutes late.

## 9. Greek and Hebrew word by word

**Problem.** Show which Greek or Hebrew word lies behind each Italian one. For the Riveduta 1927 I had no ready-made alignment to use.

**Decision.** The original texts come from STEP Bible, under an open licence. A script aligns the words ahead of time and creates one file for each of the 1,189 chapters. The app downloads only the open chapter, without querying the database. Meanings follow the sense of the word in that verse: the same Hebrew word can be "house" or "palace".

**Cost.** Automatic alignment can get a few words wrong, and the app says so below the text.

**Rights.** Only public-domain or openly licensed texts are used. More convenient sources forbid copying, so they were ruled out.

## 10. One codebase for every screen

**Decision.** The same components move according to the space available. The overview and original text are a bottom sheet on phones and a right-hand panel on tablets and desktop. The Bible text stays in a comfortable column even on very wide screens.

In the panel, one list of items produces the bottom bar on phones and tablets and the left menu on desktop.

## 11. Two languages

**Decision.** The app is written in Italian. A dictionary translates texts, plans and book names on screen, and the Bible switches to the English version.

**Cost.** Every new text must also be added to the dictionary, or it stays in Italian. In return, the code reads naturally, without keys in place of sentences.

## 12. How it is tested

| Check | What it protects |
|---|---|
| **Over 500 database checks** | Permissions of every role, day calculation, stamps, achievements and notifications |
| **126 code tests** | Readings, Bible texts, accounts, translations, reports and database failures |
| **TypeScript and linting** | Mistakes visible before release |
| **On-screen checks** | Pages at several widths, with invented people |

Tests run on a local copy with fake data, never on the live one.

**What is missing.** There are no automated tests for the sign-in flow yet: it is tested by hand. That is the next step.
