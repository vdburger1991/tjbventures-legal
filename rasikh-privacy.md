---
layout: rasikh
title: Privacy Notice
eyebrow: Privacy
description: What happens to your information in Rasikh. Your location and your record of practice never leave your device.
effective: 21 August 2026
updated: 10 December 2026
permalink: /rasikh-privacy.html
---

Rasikh is made by TJB Ventures FZE, a company registered in Ajman Free Zone, United Arab Emirates ("we", "us"). This notice explains what information the Rasikh app handles on iPhone and on Android, what stays on your phone, what reaches us or a company working for us, and what you can do about it. It covers the app only, not our websites. Where the iPhone app and the Android app differ, this notice says which is which.

> **The short version.** Your location, your prayer times and your record of practice stay on your phone. We never receive them, and neither does any company we work with. The app requires an account, which holds your email address and little else. It sends a fixed list of usage events to an analytics service: which screens you open and for how long, and which features you use. In some countries it asks first; everywhere you can switch it off. It uses an attribution service to learn which advertisement or link brought you to the app. If you send us feedback, we keep your message with your account. If you buy Rasikh Plus, Apple (on iPhone) or Google Play (on Android) takes the payment and our subscription provider receives the purchase record. Each of these is described below, with the name of the company involved.

---

## 1. Overview

- Your location, prayer times, record of practice, tasbīḥ counts and widget data stay on your phone. Nobody receives them. (Section 2)
- Your account holds your email address, a random account identifier, the date it was created, and your name if Apple or Google supplied one. Supabase stores it in India. (Section 3)
- A fixed list of usage events goes to PostHog in the European Union, with your account identifier attached when you are signed in. In the European Economic Area, the United Kingdom, Saudi Arabia and Turkey the app asks you first. You can switch it off. (Section 4)
- AppsFlyer, in the United States, learns that the app was installed or opened and which link or advertisement led to it. On iPhone, your advertising identifier is included only if you allow tracking when iOS asks; if you do not, AppsFlyer still passes the install or open to Meta and TikTok, with your IDFV and IP address, marked as not opted in to tracking. On Android, your phone's advertising ID is included unless you have deleted it in your phone's settings, and AppsFlyer passes the install or open on to Meta and TikTok. (Section 5)
- Rasikh Plus is optional. Apple (on iPhone) or Google Play (on Android) takes the payment. RevenueCat, in the United States, holds your account identifier and, if you buy Plus, the purchase record the store sends it. If usage analytics are on, RevenueCat also tells Meta when you start a free trial or pay, so Meta can measure our advertisements. (Section 6)
- If you play a Qur'an recitation, our server, run by Supabase in India, gets the list of audio files from Quran Foundation, and your phone fetches each verse's audio from the host that list names, which sees your IP address and the verse. (Section 2)
- Kit, in the United States, holds your email address only if you say yes to email from us. (Section 7)
- If you send feedback from the app, Supabase stores your message with your account, in India. (Section 8)

| Information | Where it is processed | Why | Legal basis | Kept for |
| --- | --- | --- | --- | --- |
| Your location, prayer times, record of practice, tasbīḥ counts and widget data | On your phone only. Never sent to us or to anyone else | To show prayer times, schedule alerts, point to the qibla and keep the record you asked the app to keep | Not received by us. Stored on your phone because you asked for a feature that needs it | Until you delete it or remove the app |
| Your email address, your name if Apple or Google gives us one, and an account identifier | Supabase, our sign-in provider (India) | So you can sign in, and so a future version can restore your settings on a new phone | Providing the service you asked for (GDPR Article 6(1)(b)), and your explicit consent when you create the account (Article 9(2)(a)) | Until you delete the account |
| A fixed list of usage events (which screens you opened and for how long, which features you used, the steps of setup and of the Plus screen) with your account identifier attached when you are signed in | PostHog, our analytics provider (European Union) | To see which parts of the app are used and where people get stuck | Your consent (Articles 6(1)(a) and 9(2)(a)) | 12 months |
| That the app was installed or opened. On iPhone, the device identifier iOS gives our app (the IDFV), and, only if you allow it when asked, your advertising identifier (the IDFA); without it, your IP address and IDFV still go on to Meta and TikTok, marked as not opted in to tracking. On Android, your phone's advertising ID unless you have deleted it, and an identifier AppsFlyer creates for the installation | AppsFlyer, our attribution provider (United States), which passes install and open events to Meta and TikTok | To learn which advertisement or link brought you to the app, and to open the right screen when you follow a link | Your consent (Article 6(1)(a)) | Up to 12 months |
| Your account identifier and, if you buy Rasikh Plus, the purchase record from Apple or Google Play: the product, its price and currency, the dates, the subscription status and the store's transaction identifiers | RevenueCat, our subscription provider (United States), which passes free trials and first payments to Meta if usage analytics are on | To unlock Plus, and to count purchases in aggregate, such as how many free trials become subscriptions. If usage analytics are on, to let Meta measure our advertisements | Providing what you bought (Article 6(1)(b)), and your explicit consent when you created the account (Article 9(2)(a)); for the part sent to Meta, your consent (Article 6(1)(a)) | As long as the record exists at RevenueCat. Deleting your account does not remove it; write to us and we will (section 11) |
| Your IP address, the surah and recitation you chose to play, and each verse whose audio your phone fetches | Supabase, our server provider (India), for the list of audio files; the audio host named in section 2, for each verse's audio | To play the recitation you asked for | Providing the feature you asked for (Article 6(1)(b)) | Supabase's request logs: up to 7 days. The audio host: under its own terms |
| Your account's email address, labelled with your language and where in the app you said yes, if you say yes to email from us | Kit, our mailing provider (United States) | To email you before Ramadan, and to send occasional Rasikh news and Rasikh Plus offers | Your consent | While you are subscribed |
| Feedback you send from the app: your message, your answers, and whether we may reply, with your account identifier | Supabase, our sign-in provider (India) | To read what you tell us and improve the app, and to reply if you asked us to | Your consent, given by sending it (Articles 6(1)(a) and 9(2)(a)) | 24 months, or until you delete your account |

We make no automated decisions about you and we do not profile you. Streaks and statistics shown in the app are calculated on your phone, from what you entered, for you alone.

## 2. What stays on your phone

**Your location.** Rasikh asks for location permission so it can calculate prayer times where you are. On iPhone, it asks for "While Using the App" access only, never "Always". On Android, it asks for approximate location only, and only while you are using the app, never in the background. It takes a fresh reading each time you open the app. If you choose your city by hand instead, it takes no readings at all. Coordinates are rounded to about 110 metres before they are stored. They are used only by calculations running on your phone and are never sent to us or to any provider. The only location-related value the app can record anywhere is a two-letter country code, recorded once if you choose a city by hand. You can withdraw the permission at any time: on iPhone, in Settings under Privacy & Security, then Location Services, then Rasikh; on Android, in your phone's Settings under Apps, then Rasikh, then Permissions (the names vary by phone).

**Prayer times.** Calculated on your phone from your coordinates and the calculation method you choose. The calculation, the calendar and the method tables are all inside the app. Nothing is fetched from a server, which is why Rasikh works without a signal.

**Your record of practice.** If you use the tracker to record which prayers you prayed, that record is information about your religious practice. On iPhone, it is stored at the strongest protection level iOS offers: it cannot be read while your phone is locked, and it is excluded from device backups. On Android, it is stored in Rasikh's private storage on your phone, which Android encrypts and no other app can read, and it is excluded from device backups and from transfers to a new phone. It is not uploaded to your account, not synced, and not backed up to any server. Creating an account does not change this. Analytics learn nothing about it: not that you logged a prayer, not which prayer, not when, not how many.

**Your starting point.** The first time you open Learn, it asks where you are starting from: new to Islam, returning to prayer, or praying regularly; you can also skip it. That answer is information about your religious belief, so it is stored only on your phone, in a file of its own (on iPhone, at the strongest protection level iOS offers), and excluded from device backups. It is not in your account, not synced, not shared with the widgets and not in any export. You can change it, or set it back to "Not set", in Settings under Starting point. Deleting your account or deleting your record of practice also deletes it; signing out does not.

**Export and delete.** The Tracker screen has an Export control that writes a copy of your record to a file and hands it to the iOS share sheet or to Android's share menu. That copy is then an ordinary file under your control; we cannot see or delete it. The Delete control on the Tracker's data screen removes the record from the app. Because the storage is excluded from backups, there is no backup copy to restore.

**Notifications and the adhan.** Prayer-time alerts are scheduled on your phone, by iOS or by Android's alarm system, from times your phone calculated. No server is involved. The adhan recording is inside the app and is played from there. Tapping "Log this prayer" on an alert (on Android, "Prayed") writes to the record described above, on your phone. The morning and evening adhkār reminders, if they are on, are scheduled on your phone in the same way. The times you choose for them stay on your phone.

**The widget on iPhone.** To draw a home screen or Lock Screen widget, the app writes the prayer times for today and tomorrow, their time zone, your language and region setting, and the time of writing into a storage area shared between the app and its widget. It contains no coordinate, no calculation method and nothing you logged. It is written whenever the app calculates prayer times, whether or not you have added a widget. It stays on your phone and is removed with the app. It is not held at the strongest protection level, because a Lock Screen widget has to draw while the phone is locked.

**The widgets on Android.** Rasikh's home screen widgets, its Quick Settings tiles and its countdown notification are drawn by the app itself, on your phone, from the settings and the record the app already holds. Nothing is copied to a shared storage area for them, and nothing is sent anywhere to draw them. They are removed with the app.

**Your Qur'an reading.** Your saved place, your bookmarks and your reader display settings (what the reader shows, the Arabic text size and whether the screen stays on) are stored only on your phone, in a file of their own that is excluded from device backups. They are not in your account and are not sent anywhere. The Delete control on the Tracker's data screen removes them, and so does removing the app.

**Listening to the Qur'an.** Rasikh uses the Quran Foundation APIs for recitation audio. Quran Foundation is the organisation behind Quran.com and QuranReflect; Rasikh is an independent product and not an official Quran Foundation app. When you choose to play a recitation, two requests leave your phone. First, the app asks our server, run by Supabase in India, for the list of audio files for that surah, sending the surah number and the recitation's number with your IP address, and not your account identifier. Our server fetches that list from Quran Foundation with our own key, so Quran Foundation receives nothing about you. Second, your phone fetches each verse's audio from the host that list names, today mirrors.quranicaudio.com. That host receives your IP address and which verse is playing, as any website receives a request for a page, and handles them under its own terms, not ours. The audio plays as it arrives and is not saved on your phone. Nothing about what you listen to goes to PostHog, AppsFlyer, Meta or RevenueCat, and none of it is used for advertising, sold, or used to train AI. Supabase keeps its request logs, which include your IP address and the surah number, and deletes them within 7 days. We keep nothing else about what you played. The recitation audio from Quran Foundation is used only to play it in the app, unchanged. If you never play a recitation, none of this happens.

## 3. Your account

Rasikh requires an account. After you have chosen your location, calculation method and alerts, the app asks you to sign in and does not continue until you have. Once you are signed in, the app works offline exactly as before.

**How you sign in.** With an email address and a password, or with Sign in with Apple on iPhone or your Google account on Android. If you use Sign in with Apple and choose to hide your email address, Apple gives us a relay address and we never see your real one. If you sign in with Google, Google gives us your email address and your name.

**What the account holds.** Supabase, our sign-in provider, stores your login: your email address, your password in hashed form (we cannot read it), and the link to your Apple ID or Google account if you used one. Alongside it we keep one record with these fields: a random account identifier, your email address, the date the account was created, your name if Apple or Google supplied one when you first signed in, and, if Rasikh has shown you its one-time offer after a free trial ended, the date it was shown, so that it is never shown to you twice; and your answer to the email question, with its date, where in the app you gave it and the app's language (section 7). Signing up with an email address gives us no name. Feedback you send is kept with the account (section 8). There is no table for prayers, tasbīḥ counts, locations, settings or reading history.

**Who can read it.** The database enforces that a signed-in person can read and change only their own record. The key inside the app cannot reach anyone else's.

**Where it is stored.** Supabase hosts our project in Mumbai, India. Section 10 describes the safeguards for that transfer.

**What Supabase also sees.** Your phone's IP address when you sign in or your session is refreshed, as any server does.

**What the account is for.** So that a future version can restore your settings on a new phone, and so that Rasikh Plus, if you buy it, is attached to your account. Beyond that, in this version it does little more than let you sign in and send us feedback.

**Deleting it.** Open Settings, then Account, then Delete account. The login, the account record and any feedback you sent are deleted together, immediately. Section 11 has the details.

## 4. Usage analytics

Rasikh sends a fixed list of usage events to PostHog, our analytics provider, hosted in the European Union. We are one person building this app, and without these events the choice of what to fix next is a guess.

**The complete list.** The app cannot send anything that is not on it.

- a screen was opened, and which one, from a fixed set of screen names. This includes the adhkār, tasbīḥ, qibla and adhan screens, but never which dhikr or text you read. The time between one screen and the next is how long you spent there;
- the app was opened for the first time, and setup finished;
- a setup screen came into view, and which one, from a fixed set of names; and, once, how setup ended: whether you allowed location or chose a city, whether you allowed notifications, and whether the ringer step was shown;
- you agreed to share usage data;
- the sign-in screen came into view, and which sign-in method you tapped; you signed in, and by which method; you signed out;
- what you answered when iOS or Android asked about notifications, and whether that permission later changed;
- on iPhone, what you answered when iOS asked about tracking (Android asks no such question);
- you chose a city by hand, recorded as a two-letter country code;
- a qibla visit ended: whether the direction was found, whether calibration was suggested, roughly how long it took to line up (in bands such as "under 5 seconds"), and which button opened it. Never a direction, a bearing or a coordinate;
- a setting that changes prayer times was changed: which setting (method, Asr, high latitude, an adjustment, or whether the place comes from your location or a city you chose), never its new value;
- an alert setting was changed: which one, and whether it was turned on or off, changed, or which bundled adhan sound was chosen. A time you choose for a reminder is never sent;
- your daily reminders were set at setup; the one-time offer to turn them on was shown, used or hidden; a reminder paused itself; and you opened a reminder or a notification about Jumuʿah, the end of a free trial or the alert safety check. Never an adhan or a prayer reminder;
- a Rasikh Plus feature was used: a widget added or removed (by widget type), a theme chosen, a countdown started or ended, a control used, the year review exported;
- the Rasikh Plus screen opened, and which locked feature led to it; which plan you selected; that you tapped the button to start a trial or buy, and whether a trial was offered; that you tapped Restore; how you left the screen without buying and roughly how long you looked (in bands); a page of the Plus preview came into view;
- a Plus purchase finished: which plan, and whether it was purchased, cancelled, pending or failed, and roughly how long the store's purchase window was open, from the tap to the result (in bands). No price and no amount;
- you closed the store's purchase window (Apple's or Google Play's) without buying and were asked, once, "What stopped you?": which of four fixed answers you tapped (the price, not wanting automatic renewal, no card on the Apple Account or no payment method on the Google account, just looking), or that you closed the question;
- on iPhone, the one-time Rasikh Plus offer after a free trial ended: whether it was shown, on its own screen or as a row on the Plus screen; whether you tapped its button or closed it; whether the purchase went through or failed; or, if it could not be shown, a fixed reason why. No price and no amount;
- whether a Rasikh Plus free trial started, had its renewal turned off or back on, became paid, ended, or had a payment problem, and whether it was the standard or the Ramadan offer. No date and no amount;
- which Rasikh Plus set-up step was shown, done or skipped;
- the Get to know Plus tour: that it started, and whether after a purchase or from Settings; that it was finished or closed, and on which page it was closed. No date, no time spent and nothing you chose;
- which Rasikh Plus card or note was shown, opened or hidden;
- whether the Rasikh Plus screen, its button and a finished purchase were for the standard offer or the Ramadan one;
- on iPhone, a gift purchase finished: whether it was bought, cancelled, pending or failed, or whether gifts were paused. Never the price, the code, the line you add or who the gift is for;
- on iPhone, Apple's sheet for redeeming a code was opened, and whether from the Plus screen or from Settings. Apple does not tell us whether a code was then redeemed;
- the first-week card: which item was shown, tapped or done, and whether you hid the card;
- the Ramadan reading plan's set-up: that it was finished, or closed before it was finished. No juz read or ticked, no pace, nothing about pausing the plan and no day or date;
- the Ramadan reading plan: that it was removed. Nothing that was in it;
- you sent feedback: from where, your answer to the Plus question, and whether you wrote a message. Never the message itself;
- we asked whether you want email from us, and where in the app; and whether you answered yes or no, there or with the switch in Settings. Never your email address;
- on iPhone, we asked iOS whether to show its rating window, and at which moment. Apple decides whether it appears, and never tells us whether or how you rated.

**What is attached to each event.** The kind of device, the iOS or Android version, the app version and your language setting, added by PostHog's software, and whether the app came from the App Store, TestFlight, Google Play or another source, such as a developer build. PostHog also records when the app was installed, opened, sent to the background or updated. If you are signed in, your account identifier is attached so that your sessions are recognised as one person's, together with a few settings: your country setting, your calculation method, your notification mode, whether notifications are allowed, your Rasikh Plus status, whether you finished or closed the Get to know Plus tour, which Rasikh widget types are installed, whether the daily reminders are on, whether your country is one where the app asks first, and whether the account belongs to our own team (worked out on your phone from the email address, which is never sent). If you are not signed in, PostHog assigns a random identifier. We have told PostHog not to derive a location from your IP address. On iPhone, the Rasikh Plus screen opening, a finished Plus purchase, the answer to "What stopped you?" and the one-time offer after a free trial also carry your App Store country: the country of the App Store your Apple Account uses, not where you are. On Android, the Rasikh Plus screen opening, a finished Plus purchase and the answer to "What stopped you?" also carry your Google Play country: the country Google Play uses for your Google account, not where you are.
The Rasikh Plus screen opening, a tap on its button, a finished Plus purchase and a change in a Plus free trial also carry one word, worked out on your phone from what AppsFlyer reports, for how the app was installed: without an advertisement or link, Meta, Apple Search Ads, TikTok, Google, our own social profiles, another source, or unknown. Never the campaign, the advertisement or any identifier.

**Crash reports.** If the app fails, PostHog receives a technical description of the failure: where in the code it happened and what kind of failure it was. It contains nothing you entered or logged. Crash reports are attached to the same identifier as the events above.

**Session replay.** This version of Rasikh does not record session replays.

**Never sent.** Your coordinates. Your city name. Whether you logged a prayer, which prayers you logged, when, or in what state. Your tasbīḥ counts. Which dhikr or religious text you read. Fasting. The text of any feedback. A time you chose for a reminder. The value of any adjustment. Your email address. Your name. Any advertising identifier.

**What it still reveals.** That a person, identified by an account, uses a Muslim daily-practice app, which of its screens and features they use, and roughly how often and when. Under UK, EU, Saudi and Turkish law that is information about religious belief. That is why our legal basis is your consent, and why you can withdraw it at any time without losing any feature.

**On or off.** If your App Store country (on Android, your Google Play country) is in the European Economic Area, the United Kingdom, Guernsey, Jersey, the Isle of Man, Gibraltar, Saudi Arabia or Turkey, Rasikh asks you once, at the start of setup, whether to share usage data. Until the store has told the app your country, your phone's region setting decides. Nothing is sent, and nothing is stored on your phone for analytics, until you say yes, and saying no is one tap with no effect on any feature. On iPhone, if you used Rasikh in one of these countries before this version and were never asked, you are asked once, and nothing is sent until you answer. Everywhere else analytics are on from the first launch until you turn them off; the first setup screen says so. Either way the switch is in Settings, under Privacy: "Share usage analytics". Turning it off stops new events immediately. To have past events deleted, see section 11.

**Kept for.** 12 months, then deleted.

## 5. Links and attribution

Rasikh uses AppsFlyer for two things: opening the right screen when you follow a link to the app, and telling us which advertisement or link an install came from.

**What AppsFlyer receives on iPhone.** That the app was installed or opened. The identifier iOS gives an app for the device it is on, called the identifier for vendor (IDFV); it is specific to our app and is reset when you delete the app. Your IP address, the kind of device and the iOS version. The parameters carried by a link you followed. Your account identifier, if you are signed in. And, only if you allowed tracking when asked, your advertising identifier (IDFA).

**What AppsFlyer receives on Android.** That the app was installed or opened. Your phone's advertising ID, which Android gives every phone for measuring advertisements, unless you have deleted it in your phone's settings. A random identifier AppsFlyer creates for this installation. Google Play's install referrer, which says which link or store page led to the install. Your IP address, the kind of device and the Android version. The parameters carried by a link you followed. Your account identifier, if you are signed in.

**The tracking question on iPhone.** After you finish setting up the app and sign in, a screen explains what the answer is for, and then iOS asks whether to allow the app to track you across apps and websites. If you allow it, AppsFlyer reads your advertising identifier and uses it to tell us which advertisement or link brought you to Rasikh. If you refuse or never answer, no advertising identifier is read. AppsFlyer still sends Meta and TikTok that the app was installed or opened, together with your device's IDFV and your IP address (which gives an approximate location), marked as not opted in to tracking. Meta and TikTok use these only in aggregate to measure our advertisements; they do not build an advertising profile of you from them. Every feature of the app works exactly the same. You are not asked again. You can change your answer in iOS Settings under Privacy & Security, then Tracking.

**The advertising ID on Android.** Android does not ask a separate tracking question: while attribution is on, AppsFlyer and Meta's software read your phone's advertising ID to tell which advertisement brought you to Rasikh. You can delete or reset it at any time in your phone's Settings, under Privacy, then Ads (the names vary by phone); once it is deleted, none is read. Meta and TikTok use what they receive only in aggregate to measure our advertisements; they do not build an advertising profile of you from it. Every feature of the app works exactly the same either way.

**What we do not do with it.** We do not sell it, give it to a data broker, build an advertising profile of you, or use it to aim advertisements at you anywhere. The consent Rasikh sends to AppsFlyer refuses personalised advertising for everyone, in every country, whatever you answered.

**Never sent to AppsFlyer.** Your coordinates, your record of practice, your tasbīḥ counts, your email address, anything you read in the app.

**Clipboard.** AppsFlyer's clipboard-based link matching is switched off. Rasikh does not read your clipboard.

**Meta's app-events software.** Rasikh also contains Meta's own measurement software, because Meta requires it to measure app advertisements. It starts at the same moment as AppsFlyer and never before, and sends Meta that the app was installed and opened, with basic device information and your IP address; on iPhone, your advertising identifier only if you allowed tracking, and on Android, your phone's advertising ID unless you have deleted it. When you tap the button to buy a Rasikh Plus plan, it also tells Meta that a checkout started and which kind of plan it was (yearly, pay once or monthly), under the same conditions; never the price, the product or your account identifier. The first time Rasikh is opened on the calendar day after it was first opened, it also tells Meta, under the same conditions, that the app was opened again the next day, as an event named ReturnedNextDay with nothing else attached. It is sent once for each new installation, and never by an installation made before this version. It never receives your coordinates, your record of practice, your tasbīḥ counts, your email address or anything you read.

**Switching it off.** The "Share usage analytics" switch in Settings also covers attribution: with it off, neither AppsFlyer nor Meta's software is started at all, and RevenueCat is not given Meta's identifier for your phone (section 6). On iPhone, iOS's tracking question covers the advertising identifier separately. On Android, with the switch off, neither reads your advertising ID.

**Kept for.** No longer than 12 months from the install.

## 6. Purchases

Rasikh Plus is an optional paid tier. Everything that was free stays free: prayer times, prayer alerts and the adhan, the qibla, the tracker and its export, the adhkār and the next-prayer widget. None of it needs Plus.

**Who takes the payment.** On iPhone, Apple does, through your Apple Account. On Android, Google Play does, through your Google account. We never take a payment. We never see your card details or your billing address. On iPhone, if you start a purchase from Rasikh's App Store page, the app finishes it after setup and sign-in, through Apple in the same way.

**What RevenueCat receives.** RevenueCat, our subscription provider in the United States, receives your purchase record from Apple or Google Play. That is which Plus product you bought, its price and currency, the dates of purchase, renewal and expiry, and the subscription's status: free trial, active, cancelled, refunded or in a billing grace period. It also receives Apple's transaction identifiers or, on Android, Google Play's order identifier and purchase token. The record is linked to the same account identifier RevenueCat already held. RevenueCat also sees the kind of device, the iOS or Android version and the app version. To decide whether to show "free for 7 days", the app asks RevenueCat whether your Apple Account can still have the free trial; on Android, it asks Google Play which offers your Google account can still have.

**What we use it for.** To unlock Plus on your phone. And to count purchases in aggregate, for example how many free trials become subscriptions. If usage analytics are on, also to let Meta measure our advertisements, as the next paragraph describes.

**What RevenueCat passes to Meta.** If usage analytics are on, the app gives RevenueCat the identifier Meta's software created for your phone and your IP address; on iPhone also the IDFV and, only if you allowed tracking, your advertising identifier; on Android also your phone's advertising ID, unless you have deleted it. RevenueCat then tells Meta when you start a free trial, when it becomes a paid subscription, and when you buy Plus without a trial, with the product, its price and currency. Renewals are not sent. On iPhone, if you refused tracking, these go to Meta marked as not opted in to tracking, and Meta uses them only in aggregate to measure our advertisements. Switching usage analytics off removes Meta's identifier from RevenueCat and stops this; the device identifiers and IP address it already holds stay until you write to us (section 11).

**Never sent to RevenueCat.** Your location, your prayer times, your record of practice, your tasbīḥ counts, your email address, your name, or any usage event.

**Analytics.** If usage analytics are on, PostHog also learns the steps on the Plus screen, which plan a purchase was for and how it ended. It never receives a price or an amount. Section 4 has the list.

**Apple's privacy label.** Rasikh's App Store page lists "Purchase History", linked to you, used for App Functionality, Analytics and Third-Party Advertising, and used for tracking. It means the record of what you bought in Rasikh: RevenueCat tells Meta of your free trial and first payment, as described above, so that Meta can measure our advertisements, with your advertising identifier only if you allowed tracking. It does not cover purchases in other apps.

**Giving a year of Plus.** You can buy a year of Plus for someone else, on iPhone and on Android. The next sentences describe iPhone; the Android way follows at the end of this paragraph. Apple takes the payment, as for any purchase. Before Apple's purchase window opens, the app asks our server, run by Supabase in India, to hold one gift code for you for 15 minutes; if none is left, the window does not open. After you buy, the app sends our server Apple's identifier for that purchase. Our server asks RevenueCat whether that purchase belongs to your account and, only if it does, gives you one code and keeps a record of it: your account identifier, the purchase's identifier and date, the code, the last day it can be redeemed, whether it was a test purchase, and, if Apple refunds it, the date of the refund. That record is how "Gifts you've given" shows your codes again; only you see that list. The line you add to the gift message stays on your phone and goes only where you send it. Who receives the gift, and whether they redeem it, we never learn: they redeem the code on Apple's own sheet. A code already sent cannot be withdrawn, even after a refund; an account with two refunded gifts cannot give more. The record is kept while your account exists and deleted with it. The code itself stays marked as used, with nothing linking it to you, so that it is never handed out twice. On Android, Google Play takes the payment for a gift. Before Google Play's purchase window opens, the app asks our server, run by Supabase in India, whether you may give a gift; an account with two refunded gifts may not. After you buy, the app sends our server Google Play's order identifier. Our server asks RevenueCat, using your account identifier, whether that purchase exists and, only if it does, creates one code, valid for 365 days, and keeps a record of it: your account identifier, the order identifier and date, the code, the last day it can be redeemed, whether it was a test purchase, and, if Google Play refunds it, the date of the refund. When someone enters the code, the app sends our server the code and their account identifier, and our server asks RevenueCat to give their account a year of Plus. A code already redeemed cannot be taken back, even after a refund; one not yet redeemed is cancelled if Google Play refunds the purchase. The record of the purchase is deleted with your account; the code stays, with nothing linking it to you.

**After a free trial.** If your free trial of the yearly plan ended without a payment, Rasikh may show you, once, the next time you open it, an offer of your first year at half price, and afterwards a row on the Plus screen until 30 days after the trial ended. To decide, the app reads your purchase record from RevenueCat, and, on iPhone, asks RevenueCat to sign Apple's offer for your Apple Account; nothing else is sent. Apple or Google Play takes the payment, as for any purchase. That the offer was shown is kept with your account (section 3), so it is not shown again on another phone.

**Trial reminder.** If you start a free trial, the reminder that it is ending is scheduled on your phone, by iOS or by Android, like a prayer alert. No server is involved.

**Restoring a purchase.** Tap "Restore purchase" on the Plus screen. The app asks Apple for the purchases made with your Apple Account, or, on Android, Google Play for those made with the Google account signed in to the Play Store, and unlocks Plus if it finds one. This works on a new phone too.

**Cancelling.** On your iPhone, open Settings, tap your name (your Apple Account), then Subscriptions, then Rasikh. After you cancel, Plus stays on until the end of the period you paid for. We cannot cancel for you. Refunds are decided by Apple, at reportaproblem.apple.com. On Android, open the Play Store, tap your profile picture, then Payments & subscriptions, then Subscriptions, then Rasikh; refunds there are decided by Google, under Google Play's refund policy. A subscription is cancelled with the store it was bought from. A lifetime purchase has nothing to cancel.

**Kept for.** RevenueCat keeps your purchase record for as long as it exists there. Deleting your Rasikh account signs you out of RevenueCat but does not delete that record. Write to us and we will have RevenueCat delete it (section 11). Apple or Google keeps its own record of your purchase under its own privacy policy.

## 7. Email updates

After you sign in, Rasikh asks whether you want email from us: a reminder before Ramadan with its expected start date, occasional Rasikh news, and Rasikh Plus offers. You can answer "Yes, email me" or "Not now". If you close the question without answering, the app asks one more time on a later launch, and closing it again counts as "Not now"; it never asks more than twice. You can change your answer at any time with the switch in Settings, under About: "Email updates". The app works the same whichever you choose.

The app sends our server your answer, the app's language and where in the app you answered. It never sends an email address. The server, at Supabase in India, keeps your answer with your account, with its date, where you gave it and the language. If you said yes, the server then sends Kit, our mailing provider in the United States, your account's email address, labelled with your language and where you said yes. If you hid your address with Sign in with Apple, this is the relay address Apple gave us. The app itself never contacts Kit. Kit may use your address only to send the emails we write.

We send these emails only if you said yes. When you answer "Not now" or turn the switch off, the server records it and asks Kit to unsubscribe your address if it is on the list; Kit receives the address to look it up, and this does not add it to the list. The unsubscribe link in every email also stops the emails at once, but it does not change the switch in the app. After you unsubscribe, your address remains stored at Kit, marked as unsubscribed, until we instruct otherwise. If you want it erased, write to us (section 13) and we will have Kit delete it. Deleting your Rasikh account deletes your answer and, if you had said yes, asks Kit to unsubscribe your address. Kit keeps the address, marked as unsubscribed, until you write to us (section 13) and we have Kit delete it. We review the list once a year and delete any address that has not opened an email from us in 24 months.

## 8. Feedback and ratings

**Feedback.** Settings, then About, then "Send feedback", and sometimes a card on the Today screen, open a short form. Every question is optional, and nothing is sent until you tap Send. What is sent: your message if you wrote one, your answer to the question about Rasikh Plus if you chose one, whether you allow us to reply by email, and, to help us read it, the app version, whether it came from the App Store, TestFlight or Google Play, your language setting, your Plus status and where you opened the form. It is stored by Supabase, in India, with your account identifier. It is sent whether or not you share usage analytics, because sending it is your own choice each time. Only we read it. Your message may contain anything you choose to write, including something about your faith or your health; we use it only to understand and improve the app, and to reply if you asked us to, from the email address on your account. We never share it, and it never goes to PostHog or any other provider. If you close the store's purchase window (Apple's or Google Play's) without buying, Rasikh asks once "What stopped you?"; an answer you tap is stored in the same way, with the same details except a message and the reply choice, which that question does not have. Unlike a message, the answer is also a usage event (section 4) if you share usage analytics.

**Kept for.** 24 months, then deleted. Deleting your account deletes your feedback with it, immediately.

**Ratings.** On iPhone, Rasikh may ask iOS to show Apple's own rating window, at quiet moments and never during prayer screens. Apple decides whether it appears, and never tells us whether, or how, you rated. The "Rate Rasikh on the App Store" row in Settings is a link to the App Store. The Android app never asks for a rating; its "Rate Rasikh" row in Settings opens Rasikh's Google Play page.

## 9. What Rasikh does not do

- No advertising inside the app: no ad networks, no ad SDK, no advertisements for anyone's product, including our own. (Apple's privacy label lists "Developer's Advertising or Marketing" for the email list and the attribution service, because that is Apple's category for a company telling people about its own app.)
- No advertisement is aimed at you because of anything in this notice.
- No selling or renting of personal data.
- No combining of your record of practice, your location or your reading with data held by anyone else. Your record and your location never leave your phone; what you read leaves it only when you play a recitation, as section 2 describes.
- No prayer log, tasbīḥ count or coordinate in any analytics event, crash report, account or link.
- No cookies. The app is not a web page and contains none.
- No remote configuration, with one exception: before playing a recitation, the app asks our server whether listening is available, so that we can switch Qur'an audio off if Quran Foundation asks us to. Otherwise the app behaves as the version you installed; we can change it only by shipping an update through the App Store or Google Play.
- No sync. Nothing you record is copied to a server, signed in or not.

The app contains one piece of open-source code that does arithmetic: Adhan, a prayer-time calculation library. It makes no network requests. The commercial services in this notice are Supabase, PostHog, AppsFlyer, Meta, RevenueCat and Kit, and the sections above say what each receives. On Android, signing in with Google, purchases and the check for a newer version of the app go through Google's own Play services on your phone, under Google's privacy policy. Recitation audio comes from Quran Foundation and the audio host named in section 2.

## 10. Who else receives your data, and where

We share personal data only with the providers named in this notice, and only the items described in their sections. Each acts on our instructions as our processor and may not use what it receives for its own purposes. We have no group companies, no affiliates and no advertising partners with access to your data.

There is one exception. When you play a recitation, the audio host named in section 2 receives your IP address and which verse is playing. It is not our processor; it serves the file under its own terms.

We may disclose personal data where the law requires it or to establish or defend legal claims. Your location and your record of practice cannot be disclosed to anyone, including a court, because we do not have them.

**Countries.** Supabase hosts our project, including feedback and the record of gifts, in India. PostHog hosts our analytics in the European Union. AppsFlyer, RevenueCat and Kit are in the United States. Nothing that stays on your phone is transferred anywhere.

**Safeguards.** Kit is certified under the EU-U.S. and Swiss-U.S. Data Privacy Frameworks and the UK Extension. Our agreements with these providers include each provider's data processing addendum and, where the transfer requires it, the European Commission's Standard Contractual Clauses and the UK International Data Transfer Addendum. Each binds the provider to process data only on our instructions, keep it confidential and secure, and remain responsible for any subcontractor. You can ask us for details of these safeguards, and Kit's addendum is at https://kit.com/dpa. Data held in another country may be subject to that country's laws, including requests from its authorities.

## 11. Deleting your data

**Your account.** Settings, then Account, then Delete account. After you confirm, the login is deleted at Supabase and the account record, any feedback you sent and the record of gifts you have given with it, immediately and without a waiting period. Deleting your account also instructs PostHog to delete the events attached to your account identifier and AppsFlyer to delete what it holds for your device. If you had said yes to email from us, it also asks Kit to unsubscribe your address (section 7). It does not delete your purchase record at RevenueCat. Write to us and we will have it deleted. If you would rather we did all of this, write to us.

**Your record of practice.** Deleting your account does not delete it, because it was never in the account. Use the Delete control on the Tracker's data screen. Removing the app also removes it. No app can promise the underlying bytes are wiped from the phone's memory; what we can say is that on iPhone, the record is encrypted by iOS and unreadable while the phone is locked, and on Android it sits in storage that Android encrypts and no other app can read.

**Your starting point.** Deleting your account, or using the Delete control on the Tracker's data screen, removes it from your phone, and so does removing the app. The counts already sent carry no account identifier and we do not match them to anyone, so we cannot pick out yours to delete it.

**Your Qur'an reading.** The Delete control on the Tracker's data screen removes your saved place, your bookmarks and your reader display settings from your phone, and so does removing the app. Deleting your account does not, because they were never in it.

**Everything else on the phone.** Removing Rasikh removes your settings, the last coordinate it used and the widget data. Removing the app does not delete your account. Delete the account first, or write to us afterwards.

**Anything you exported** is yours and lives wherever you sent it.

**Usage events without an account.** Events recorded before you signed in are attached to a random identifier we cannot connect to you. Write to us and we will tell you what can and cannot be found.

**The email list.** Turn off the switch in Settings, under About: "Email updates", or use the unsubscribe link. To have your address erased, write to us (section 7).

## 12. Security

On iPhone, everything the app stores is protected by iOS device encryption; your record of practice is additionally held under a key that iOS discards when you lock the phone, and is excluded from backups; your account session is held in the iOS Keychain. On Android, everything the app stores is in its private storage on your phone, which Android encrypts and no other app can read; nothing it stores is copied into device backups or into transfers to a new phone; your account session is held in the same private storage. Every connection the app makes is encrypted, and the app cannot be configured to talk to any of these services unencrypted. The account database enforces that a signed-in person can reach only their own record, and that feedback can be sent but never read back by the app; the key that could bypass those rules exists only on our side and is in no copy of the app. No system is completely secure, but the most sensitive thing the app holds, your record of practice, is not somewhere we could lose it.

The key our server uses with Quran Foundation exists only on our server, never in any copy of the app. We replace it at least every 12 months, and at once if we suspect it was exposed. If we learn of unauthorised access to it, we act on it and tell Quran Foundation within 24 hours.

## 13. Your rights, and how to use them

You may have the right to access your personal data, correct it, erase it, restrict or object to our use of it, withdraw consent at any time, and receive a copy in a usable format.

**Most of these you can do yourself, in the app.** See, export and delete your record of practice on the Tracker. Delete your account, and with it your feedback, in Settings. Switch analytics and attribution off in Settings, at no cost to any feature.

**For anything else, write to us** at rasikh@tjbventures.ai and say what you want: a copy of what we hold, a correction, or deletion. If you have an account, write from its email address; if you are asking about the email list, write from the subscribed address. If you write from another address we will ask you to confirm from the one on file, so that nobody else can delete your account or learn your address. We reply within one month. If a request is complex we may take up to two further months and will tell you why within the first month. We do not charge. If we refuse a request we will say why, and you may complain to a regulator or go to court. Please do not send us your record of practice; we do not need it, and if you send it we will delete the message after answering.

**Complaints.** You may complain to your data protection authority: in the United Arab Emirates the UAE Data Office; in Saudi Arabia the Saudi Data and AI Authority (SDAIA); in Turkey the Personal Data Protection Authority (KVKK); in the United Kingdom the Information Commissioner's Office (ico.org.uk); in the European Economic Area the authority where you live or work; in California the California Privacy Protection Agency. We would prefer to hear from you first, but you do not have to.

**United Arab Emirates.** We are registered in Ajman Free Zone, so the applicable law is Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data. Its implementing regulations had not been issued at the date of this notice. We handle requests on the timetable above regardless.

**Saudi Arabia and Turkey.** The Saudi Personal Data Protection Law and Turkey's Law No. 6698 treat information about religious belief as sensitive. If your App Store country, or on Android your Google Play country, is Saudi Arabia or Turkey, our legal basis for usage analytics, attribution and feedback is your explicit consent, which you can withdraw at any time in Settings at no cost to any feature. Your record of practice, your location and your prayer times stay on your phone.

**United Kingdom and European Economic Area.** Information about religious practice is special-category data under Article 9. Your record of practice, your location and your prayer times are processed only on your phone; we do not receive them. We treat the fact that you use Rasikh as special-category data too, because using a Muslim daily-practice app indicates a religious affiliation. Our legal basis for the account, the usage events, the attribution records, the feedback and the email list is therefore your explicit consent (Articles 6(1)(a) and 9(2)(a)); for running the account we also rely on Article 6(1)(b). You may withdraw consent at any time, and withdrawing does not affect anything done before. We have no office in the EU or UK and have not appointed a representative under Article 27; we will appoint one, and name them here, if our processing of EU or UK data stops being occasional and small in scale.

**United States.** Most state privacy laws do not apply to us by their thresholds, but we offer these rights to everyone in the US. What we collect falls in the categories those laws call identifiers, internet activity and, for Rasikh Plus, commercial information: an email address, a name if Apple or Google supplied one, an account identifier, a device identifier for our own app on iPhone, your phone's advertising ID and AppsFlyer's identifier for your installation on Android, the usage events in section 4, feedback you send, and, if you buy Rasikh Plus, the record of that purchase (section 6). We do not sell personal data and do not share it for cross-context behavioural advertising. We treat what we hold as sensitive personal information and use it only for the purposes stated. We do not discriminate against anyone for exercising a right.

**Indonesia and Malaysia.** Both countries' data protection laws treat information about religious belief as requiring particular protection and give you rights to see, correct and delete what a company holds. What the app records of your practice stays on your phone; what we hold is described above.

## 14. Retention

On your phone: until you delete it or remove the app. Your account: until you delete it. Usage events: 12 months. Attribution records: up to 12 months from the install. Feedback: 24 months, or until you delete your account. Purchase records at RevenueCat: until you ask us to delete them (section 6). The email list: while you are subscribed, with inactive addresses deleted after 24 months. Your answer to the email question is kept with your account and deleted at once when you delete the account. An address already on the Kit list stays there until you unsubscribe with the link in any email or, while you still have the account, with the Settings switch or by deleting the account, or until you ask us to remove it (section 7).

## 15. Children

Rasikh is for a general audience and contains nothing directed at children. We do not knowingly create an account for, or collect an email address from, anyone under 13, or under the higher age some countries set for consenting to a service like this (16 in some European countries, 15 in France). If you believe a child has created an account or subscribed, write to us and we will delete it.

## 16. Changes to this notice

We change the date at the top whenever this notice changes. If a future version of the app collects or sends something this version does not, this notice will say so before that version is released. If a change would mean using your data for something you did not consent to, we will ask again rather than rely on the consent you gave. If any data described here is exposed, we will notify the relevant regulator within the period the law requires and tell the people affected what happened.

## 17. Contact

TJB Ventures FZE
Building C1, Ajman Free Zone, Ajman, United Arab Emirates
rasikh@tjbventures.ai