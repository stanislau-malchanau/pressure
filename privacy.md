---
title: Privacy Policy
---

# Blood Pressure Diary & Report Privacy Policy

Effective date: 2026-12-24

This policy explains how Blood Pressure Diary & Report (shown as "BP Diary" on your Home Screen,
the "App"), made by Stanislau Malchanau ("we", "us"), handles your information. Short version:
**we do not collect, sell or share your personal data. Your readings stay on your iPhone, and in
Apple Health if you connect it. No blood pressure or pulse number is ever sent to us, to our
analytics or to anyone else. The App does not measure blood pressure, is not a medical device and
does not give medical advice.**

## 1. Data the App stores

The App stores the following on your device:

- your readings: the systolic and diastolic numbers, the pulse, the date, time and time zone, the
  arm, your position, whether your monitor showed an irregular pulse, and where the reading came
  from (typed, read from your monitor's screen, or taken from Apple Health, with the name of the
  app that wrote it there);
- what you add to a session: morning, day or evening, before or after a medicine, a note;
- your measuring plans (for example 7 days, morning and evening) and how far you are in them;
- what you enter in Settings: when you wake up and go to bed, your usual arm and position, the
  target your doctor gave you, the names of your medicines, your reminders, the reference scale,
  text size, sound and vibration, the Face ID lock;
- your name, only if you type it for the header of the report;
- your answers to the questions of the first launch.

Deleted readings wait in "Recently Deleted" for 30 days so that you can bring them back.

Many laws treat such records as health data. They never leave your device except to the places you
choose yourself: Apple Health (section 2) and a file you send (section 8). We do not run servers
that receive your readings, we have no access to them, and the App never sends them to an online
AI service.

## 2. Apple Health

Apple Health is optional; the diary works without it. If you allow it, the App:

- writes to Apple Health the blood pressure and pulse of each reading you add in the App;
- reads from Apple Health blood pressure and pulse, so that readings from your monitor's own app
  (for example OMRON connect or Withings) join the diary; it may be woken in the background when a
  new reading arrives;
- reads your steps and sleep, only if you ask to compare them with your readings on the Insights
  page;
- reads whether Apple Watch has sent you a notification about possible hypertension, so that it can
  offer you a week of home readings to show your doctor.

What the App reads from Apple Health stays on your iPhone. Health data is never used for
advertising or marketing, never sold, never sent to our usage analytics (section 6), never stored
in iCloud by the App (section 3) and never shared with anyone. Apple Health keeps and syncs its own
data under Apple's Privacy Policy (https://www.apple.com/legal/privacy/). You can change what the
App may read and write at any time in iOS Settings > Privacy & Security > Health > BP Diary, or in
the Health app.

## 3. iCloud

If you are signed in to iCloud, the App may sync those of its settings that say nothing about your
blood pressure (such as waking and sleeping times, the reminder mode and your usual arm) through
Apple's CloudKit, in the private database of your own iCloud account, so that they are there on
another iPhone. Your readings, notes, medicines and your doctor's target are never stored in iCloud
by the App; on a new iPhone the readings come back from Apple Health, which moves them between your
devices itself. We cannot see or read your iCloud data. When a setting changes, Apple's push
service may wake the App so that it fetches the change; that notification carries none of your data.
Your iPhone's own iCloud Backup may also include the App's data, under Apple's terms.

## 4. Notifications, widgets and Live Activities

Reminders to measure are scheduled on your iPhone, and only if you allow notifications. They
contain no numbers. Widgets read the App's data on your device; on the Lock Screen they hide
numbers until the iPhone is unlocked.

If you turn on the Live Activity for the mornings and evenings of your measuring plan, it appears on
your Lock Screen at that time even when the App is not running. For that, the App sends our small
relay server Apple's push token for starting the Live Activity, the times you chose and your time
zone. No blood pressure, no pulse, no name, email, account or device identifier is sent. At that time
the server asks Apple's push service to start the Live Activity on your iPhone. The server keeps the
token and the schedule only while this Live Activity is on and deletes them when you turn it off. The
server runs on Cloudflare Workers; like any internet service, Cloudflare sees the IP address of a
request while delivering it and may keep short-lived technical logs for security and reliability
under its own privacy policy (https://www.cloudflare.com/privacypolicy/); we do not store that
address. If you turn Live Activities off for the App in iOS Settings, nothing is sent.

When you leave the App during the pause between two readings, a countdown stays on your Lock Screen. To
update it and take it away in time, the App sends the same server the push token of that countdown, the giraffe's
line and the time it ends; the server deletes them right after. The numbers you have just recorded
never leave your iPhone. Turning reminders off in the App turns both Live Activities off.

## 5. Purchases

Subscriptions are sold and processed by Apple through the App Store. We do not receive your payment
details. Apple tells the App whether your subscription is active, which plan you chose with its
price, whether renewal is on, and whether an offer is available to your Apple Account. Apple also
tells our relay server when a subscription renews, is canceled, ends or is refunded; we use this
only as statistics. Section 6 says what of it goes to our usage analytics.

## 6. Usage analytics and crash reports

To learn which features help and where the App gets in the way, the App sends anonymous usage
signals to TelemetryDeck, an analytics service of TelemetryDeck GmbH (Augsburg, Germany) with
servers in the EU. Apart from the open source Godot engine, which draws the giraffe's world and
sends nothing, its code is the only code in the App that does not come from Apple or from us.

A signal names an action in the App: for example, that a step of the first launch was finished, what
bothered you in other diary apps (from a list, such as "ads" or "lost records"), which measuring plan
was started, whether reminders and Apple Health were turned on, that a reading was added in the App
(only how: typed or read from the monitor's screen), that a sheet was opened or a report shared, that
the subscription screen or an offer was shown, a plan picked, or a subscription started, renewed,
restored, ended or refunded, that the App asked for a rating, or, as a short error code, that
something did not work, such as the App Store not answering. It comes with a timestamp rounded to
the hour and general technical details: the App and iOS versions, the device model, the language,
region and time zone, and display and accessibility settings such as dark mode or text size. When a
subscription starts or renews, its signal also carries the plan, its price converted to US dollars,
the currency and the country of your App Store, so that we can see which plans people choose.

A signal never contains your blood pressure, pulse, averages, your doctor's target, medicines,
notes, why you keep the diary, anything the App reads from Apple Health, your name, email address,
Apple Account or location. Your installation is identified only by a random identifier that the App
salts and hashes before sending, so the signals cannot be traced back to you or followed across apps.
TelemetryDeck stores no IP addresses and uses no cookies. We look at these signals only as statistics
to improve the App; we do not sell them, share them with advertisers or use them to track you. The
App contains no advertising or tracking code and does not track you across other apps or websites.

Separately, if you choose to share analytics with app developers in iOS Settings > Privacy &
Security > Analytics & Improvements, Apple may give us aggregated, anonymous usage statistics and
crash reports. They do not identify you.

## 7. Game Center

If you are signed in to Game Center, achievements for keeping the diary regularly and for finished
measuring plans are reported to Apple's Game Center under your Game Center account and handled under
Apple's Privacy Policy. An achievement says only that a milestone was reached; no blood pressure or
pulse is sent, and there are no leaderboards. We do not receive your Game Center identity.

## 8. Camera, Face ID and the files you send

- **Camera.** If you choose to read the numbers from your monitor's screen, the picture is processed
  on your iPhone, in memory only. It is never saved, never added to Photos and never sent anywhere.
- **Face ID or Touch ID.** If you lock the diary, iOS itself checks who you are and tells the App only
  yes or no. The App never receives your face or fingerprint data.
- **The report.** The PDF for your doctor and the CSV table are made on your device and go only where
  you send them with the share sheet. They contain the readings, times, marks, notes, medicines and
  target of the period you pick, and your name if you typed it, so share them only with people you
  trust.

## 9. Health information

The App is a diary for the numbers of your own blood pressure monitor and a report for your doctor.
**The iPhone does not measure blood pressure, and neither does the App.** The App puts no label such as
"high" or "stage 1" on your readings. The averages are plain arithmetic. The page about how doctors
read home numbers shows published reference scales (the American Heart Association, the European Society
of Cardiology, the Japanese Society of Hypertension), and Insights describe what is seen in your
records next to published research; both are general information, not a judgement about you. The App
is not a medical device, does not diagnose, treat or prevent any condition and does not give medical
advice. Always talk to a doctor about your blood pressure and your medicines.

## 10. What the App does not do

The App does not read your location, contacts, photo library or microphone, and it has no account,
sign-in, advertising, chat or public feed.

## 11. Children

The App is not directed at children under 13 and does not knowingly collect personal information
from anyone, including children under 13 (or the equivalent age in your country). Everything a person
enters stays on their device and in their own Apple Health.

## 12. Data retention and deletion

Data stays as long as you keep it. You can delete a reading in the App at any time; it waits in
"Recently Deleted" for 30 days and is then gone from the App. A reading the App wrote to Apple Health
is deleted there at the same moment (and written again if you bring it back); a reading of another app
can be hidden in the diary and deleted in the Health app. You can delete everything the App keeps by
deleting the App, and its settings in iCloud in iOS Settings > [your name] > iCloud > Storage > BP
Diary. Because we hold no copy, there is nothing further for us to delete. Usage signals are anonymous
and cannot be matched to you, and our relay server keeps no Live Activity schedule once you turn the
Live Activity off, so there is no personal record of either to look up or delete.

## 13. Your rights

Depending on where you live (for example under the GDPR in the EU, UK GDPR, CCPA/CPRA in
California, the Washington My Health My Data Act, APPI in Japan, PIPA in Korea or LGPD in Brazil), you
may have the right to access, correct, delete or port your personal data, and to object to or restrict
its processing. Since we do not hold your data, you can exercise these rights directly on your device,
in Apple Health and in iCloud as described above; the CSV file and Apple Health's own export give you
your readings. You can also contact us with any request or question, and you may complain to your
local data protection authority.

We do not sell or share personal information as defined by the CCPA/CPRA, and we do not sell consumer
health data.

## 14. Changes

If this policy changes, we will update the effective date above and, for material changes, tell you
in the App.

## 15. Contact

Stanislau Malchanau, Belarus
Email: 7tam.official@gmail.com
