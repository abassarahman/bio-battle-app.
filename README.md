# Bio Battle

**Bio Battle** is a modern social networking prototype built with React, Node.js, Express, PostgreSQL (via Sequelize), and Socket.io. Users craft short, punchy bios and compete for upvotes in daily leaderboards—while also enjoying real-time chat, voice & video calls, and community “Vibe Rooms.” Perfect for influencers, meme-makers, and anyone looking to level up their online intro.

## Key Features
- **Bio Battles**: Write, edit, and upvote/downvote user bios.
- **Leaderboards & Badges**: Track top bios (daily, weekly, monthly) and earn fun badges.
- **Profiles & Follow System**: Signup/login (JWT + bcrypt), upload avatars (AWS S3), follow/unfollow.
- **Live Interaction**: One-to-one & group chat with Socket.io, plus WebRTC call scaffolding.
- **Feed & Discovery**: Browse latest/most-voted bios; search by username or hashtags.
- **Notifications**: Real-time in-app alerts for votes, messages, follows, and call invites.

## Getting Started
1. Clone this repo.  
2. `cd` into the project directory.  
3. Copy `.env.sample` to `.env` and fill in your database and AWS credentials.  
4. Run `npm install` in both `/server` and `/client`.  
5. Run your database migrations:  
   ```bash
   cd server
   npx sequelize db:migrate

