# VoteSetu

Frontend-only voting app for clubs and societies, by Team Youth for Change.
Built with React, TypeScript, Tailwind CSS, Zod and Lucide icons (through react-icons).

## Quick start
Double-click `VoteSetu.html` to use the built app without installing anything.

## Run
Install Node.js 22 or newer, then in this folder:

    npm install
    npm run dev

Open the address shown. `npm run build` creates a `dist` folder you can upload to a static host.

## Hold an election
1. Organiser: create a PIN, save details, add positions, candidates and members.
2. Copy the personal keys and give each member only their own.
3. Open voting and press Lock.
4. Members vote one by one on the same device.
5. Organiser closes voting. See Results.

## Limits
There is no server. Data lives in one browser on one device. Anyone who knows how to use
developer tools on that device could change it, so keep the device supervised.
