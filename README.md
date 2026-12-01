# Hoya Pocket

Clickable prototype of Hoya Pocket, a budgeting app for Georgetown students.
Product Space Fall 2026 · Ishaan Aggarwal + Caroline Liu.

**Live:** https://cjl164-max.github.io/hoya-pocket/

## The idea

- **One number.** Left for the month = plan − cash spent − bills still to charge. Bills are set aside the moment you add them, so the number never counts money that's already spoken for.
- **Flex stays separate.** Flex only works on campus, so it never inflates your cash. "Can I afford this?" and logging use Flex first for on-campus purchases.
- **Savings only count when they're real.** Switch Spotify to Student or cancel NYT (free through GU Library), and the saving is confirmed only after the next charge comes in lower or doesn't happen.

## What's in the prototype

Setup (plan, Flex, subscriptions with GU/student deal detection, plus an optional simulated bank connection that finds subscriptions automatically) · Home with a month strip (spent / set aside / free against a "today" pace tick) and a daily cash chart · Can I afford this? with a before/after verdict · Log a purchase (merchant chips, Flex/cash split, undo) · Activity by category with delete + undo · Bills (add, edit, date needed, switch/cancel steps, reminders) · Flex balance updates · Savings with charge confirmation · Settings, light/dark theme, CSV export.

## Demo tips

- A guided tour runs inside the phone: a bar at the top explains each part of the app in 10 steps, highlights what to tap next, and a **Next** button that moves you through each step. Hide it with ×; restart it from Settings.
- The demo pretends today is Oct 20. The tour's last step (and Settings, and Savings) lets you skip ahead to Oct 29 or Nov 3 so renewals charge and savings can be confirmed.
- `?start=home` skips onboarding with fresh sample data; `?reset` starts over at the welcome screen.
- All data is sample data for the persona Sam Reyes and stays in your browser.

Brand icons from [Simple Icons](https://simpleicons.org) (CC0). The bank connection is simulated: no real bank or Plaid account is contacted.

Single static `index.html`, no build step, so it works on GitHub Pages or any static host.
