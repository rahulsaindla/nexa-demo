# Nexa · Booking Assistant

[**Try the live demo**](https://rahulsaindla.github.io/nexa-demo/) · [Open chat](https://rahulsaindla.github.io/nexa-demo/#/agent) · [Explore the dashboard](https://rahulsaindla.github.io/nexa-demo/#/dashboard)

Nexa helps you compare travel and dining options, see how much of your budget is left, and turn a conversation into a plan you can revisit.

> **Portfolio demo**  
> This version uses scripted replies, sample prices, and a fictional account. It makes no live AI requests, reservations, phone calls, or payments. No sign-in is required.

## Try a weekend in Goa

1. Choose **Weekend in Goa** on the homepage and select **Open in chat**.
2. Review the sample itinerary. Skipping kayaking brings the total down to **₹7,730**.
3. Select **Save sample plan**, then **View dashboard**. The plan appears in **Trips & bookings**, **Events**, and **Reminders**.

| Sample itinerary | Cost |
| --- | ---: |
| Return flights | ₹4,280 |
| Two nights near the beach | ₹3,450 |
| Kayaking | ₹1,200 |
| **Total** | **₹8,930** |
| **Left from a ₹15,000 budget** | **₹6,070** |

## More things to try

- **Compare fares.** Ask “Compare flights from Hyderabad to Goa” to see the price difference between morning and evening flights.
- **Plan dinner.** Ask “Dinner for two under ₹2,000” for an itemised estimate.
- **Manage reminders.** Ask “Remind me to check travel plans” and try snoozing or dismissing the sample reminder. The demo sends no device alerts.
- **Explore the wallet.** Add demo credits and review the sample transaction history.

Changes stay in memory for the current visit. Refresh the page or select **Reset demo** to restore the original examples. Please use fictional details only.

## How it works

The interface uses **React 19**, **React Router**, and **CSS**. **Vite** bundles the demo into a single `index.html` file served by **GitHub Pages**. Hash-based routing lets you open chat and dashboard links directly.

This repository contains the compiled demo. The full application source and backend remain private.

## Run locally

Download [index.html](./index.html) using GitHub’s **Download raw file** button, then open it in a modern browser. The file works offline without a build step, server, database, or API keys.

---

Built by [Rahul Saindla](https://github.com/rahulsaindla)
