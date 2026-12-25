# Home Screen: privacy

*Last changed: 25 December 2026*

Home Screen is a program that runs on your own computer. There is no Home Screen server, no Home Screen account, no advertising and no tracking. Nothing about you is sent to the people who made it.

## Google Calendar

You can let Home Screen show your Google Calendar by signing in with Google. This is optional.

- **What it asks for:** one permission, to *see* your calendars. It cannot add, change or delete anything.
- **What it reads:** the list of your calendars and the appointments in the ones you switch on (title, time, place).
- **Where that goes:** straight from Google to your computer, to be shown on your screen. It is not sent anywhere else.
- **What is kept, and where:** a copy of those appointments, your choice of calendars, and the key Google hands out for reading them. All of it stays in Home Screen's data folder on your computer. The key is locked with Windows' own protection for your user account.
- **Sharing:** none. Your Google data is not passed on, sold, used for advertising, or used to train anything. No person reads it.

Home Screen's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Taking it away again

- In Home Screen: **Settings**, **Calendars**, **Sign out**. This removes the appointments and the key from your computer and tells Google to cancel the key.
- At Google: [myaccount.google.com/permissions](https://myaccount.google.com/permissions), choose Home Screen, remove access.
- Removing Home Screen from the computer leaves its data folder; delete that folder to remove everything.

## What else Home Screen contacts

Only what its features need, and only from your computer:

- **Open-Meteo**, for the weather and to find a town by name: it receives the place you chose.
- **Google Photos**, if you connect a shared album: Home Screen fetches the photos behind the album link you gave it.
- **Google Calendar**, if you add a calendar by its secret address instead of signing in: Home Screen fetches that address.
- **GitHub**, to look for a new version of Home Screen.
- **picsum.photos**, once, for sample photos when you have none yet.

Films, music and games open in your own browser or their own programs; what those services do is up to them.

While one of Home Screen's small guide windows is open (for adding a calendar or an album), it looks at what you copy, and keeps only a Google Calendar or Google Photos link. At no other time does it look at what you copy.

## Questions

Open an issue on the [Home Screen page on GitHub](https://github.com/wehancoombs/home-screen-updates/issues).
