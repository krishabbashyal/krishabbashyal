# Krishab Bashyal

**Full-stack developer · Web, mobile, and Windows tools**

I build web apps with TypeScript and Next.js, mobile apps with React Native, and tools for my own gaming setup. With my OBS tool, one shortcut saves the last 90 seconds of gameplay straight to the right game's folder.

## Selected projects

### [OBS Game-Aware Replay Buffer](https://github.com/krishabbashyal/obs-game-replay-buffer)

I built a Lua script that starts the replay buffer when a game launches, stops it after the game closes, and files clips by game. Fullscreen browsers can look like games, so I check install paths and loaded libraries to tell them apart. A C# helper listens on a Windows named pipe and shows a notification when a clip is saved.

[Game detection in Lua](https://github.com/krishabbashyal/obs-game-replay-buffer/blob/main/game_replay_buffer.lua) · [C# notification helper](https://github.com/krishabbashyal/obs-game-replay-buffer/blob/main/ClipToast.cs)

### [Apptive](https://github.com/krishabbashyal/Apptive)

I built this job application tracker with Next.js and PostgreSQL. I wanted to know how often applications led to interviews, even when the final answer was no. I store a response flag alongside the current stage so a later rejection preserves that history. Next.js Server Actions validate submissions and write updates through Prisma.

[Application logic](https://github.com/krishabbashyal/Apptive/blob/main/client/src/app/%28main%29/dashboard/actions.ts) · [Database schema](https://github.com/krishabbashyal/Apptive/blob/main/client/prisma/schema.prisma)

### [ElectricEdge](https://github.com/krishabbashyal/ElectricEdge)

I built a React Native prototype where drivers can find, save, and book privately owned EV chargers. I use a single Firestore listener to share the signed-in driver's profile through React Context, so saving a charger on one screen updates the others without a manual refresh.

[Profile subscription](https://github.com/krishabbashyal/ElectricEdge/blob/main/config/UserProfileContext.jsx) · [Saving a charger](https://github.com/krishabbashyal/ElectricEdge/blob/main/components/FavoriteButton.jsx)

## Technical skills

| Area | Tools and techniques |
| --- | --- |
| Web | TypeScript, JavaScript, React, Next.js, Vue, Tailwind CSS |
| Mobile | React Native, Expo, shared state, real-time updates |
| Backend | Node.js, Python, [Django](https://github.com/krishabbashyal/task-manager), server-side validation, API integration |
| Data and auth | PostgreSQL, Prisma, MongoDB, Firestore, Supabase Auth, Firebase Auth |
| Desktop and automation | Lua, C#, PowerShell, OBS scripting, Windows interprocess communication |
