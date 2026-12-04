# Realtime Chat App

A messenger with direct messages, group rooms, voice and video calls, built from scratch with Spring Boot and React.

> This repository is a showcase. The source code is private. I'm happy to walk through the code on a call or share relevant parts on request.

| Group chat | Direct messages |
|---|---|
| ![Group chat](screenshots/chat_1_group.jpg) | ![Direct messages](screenshots/chat_2_direct.jpg) |

## Features

- **Sign-in** by phone code or Google, with optional two-factor authentication and session management
- **Direct messages** with media, stickers, GIFs, scheduled messages, auto-delete timers and unread counters
- **Group rooms** with roles, invite links, bans, slow mode, pinned messages, polls, comments and an audit log
- **Realtime updates** over Server-Sent Events: new messages, typing and online presence
- **Voice and video calls** with WebRTC (signalling through the backend, ICE/TURN config)
- **Stories, contacts, blocking, wallpapers** and a profile page
- **Search** across chats and messages, plus a media gallery per chat
- **Mobile build** for iOS with Capacitor

## Tech stack

**Backend:** Java 17, Spring Boot 3.4, Spring Security with JWT, Spring Data JPA, PostgreSQL, Flyway, Redis

**Frontend:** React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Capacitor

**Infrastructure:** Docker, deployed on a Linux VPS behind HTTPS

*Screenshots use demo data.*
