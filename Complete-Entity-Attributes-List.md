# **📋 Complete Entity Attributes List**

## **1. User Entity** (Core User Management)

### **🔑 Primary Identification**
- `id` (number) - Primary key, auto-increment
- `username` (string, 30 chars, unique) - Login identifier
- `passwordHash` (text) - Hashed password

### **🖼️ Avatar Management**
- `avatarUrl` (text, nullable) - Avatar image URL (transcendence/static/blah and make a randomized name 

### **📊 Status & Activity**
- `onlineStatus` (enum: ONLINE, OFFLINE, AWAY, IN_GAME, BUSY, default: OFFLINE)
- `activityType` (string, 50 chars, nullable) - Current activity - playing/not playing 

### **🔐 Security & Authentication**
- `role` (enum: USER, ADMIN, default: USER)

### **🔒 Two-Factor Authentication**
- `twoFactorEnabled` (boolean, default: false) - 2FA enabled
- `twoFactorSecret` (text, nullable) - 2FA secret key
- `backupCodes` (text, nullable) - JSON array of backup codes


### **⏰ Timestamps**
- `lastLogin` (Date, nullable) - Last login time

---

## **2. UserStatistics Entity** (Game Performance)

### **🎮 Basic Game Statistics**
- `user` (User) - Foreign key to User
- `totalGames` (number, default: 0) - Total games played
- `wins` (number, default: 0) - Games won
- `losses` (number, default: 0) - Games lost
- `draws` (number, default: 0) - Games drawn

### **📈 Performance Metrics**
- `averageGameDuration` (number, default: 0) - Average game time (seconds)
- `longestGame` (number, default: 0) - Longest game (seconds)

### **🔥 Streak Tracking**
- `bestWinStreak` (number, default: 0) - Best win streak ever

### **⭐ Ranking & Rating**
- `currentRating` (number, default: 1000) - Current ELO rating
- `highestRating` (number, default: 1000) - Highest rating achieved
- `ratingChange` (number, default: 0) - Rating change from last game

### **⏰ Timestamps**
- `createdAt` (Date) - Statistics creation
- `updatedAt` (Date) - Last update
- `lastGameAt` (Date, nullable) - Last game played

---
### **🎮 Basic Tournament Statistics (many tournaments)**
- `overallTournamentWon` (number) - total number of tournaments won
- `tournamentsParticipated` (number) - total number of Tournaments Participated

## **3. MatchHistory Entity** (Game Matches)

### **👥 Match Participants**
- `id` (number) - Primary key (unless it gives too much trouble)
- `user` (User) - Player 1 (foreign key)
- `opponent` (User) - Player 2 (foreign key)

### **🏆 1 Tournament Context**
- `tournamentId` (number, nullable) - Tournament ID
- `tournamentWon` (bool, false, nullable) - if the user won or not 

### **🏁 Results**
- `result` (enum: WIN, LOSS, DRAW, FORFEIT, TIMEOUT) - Match result
- `userScore` (number, default: 0) - Player 1 score
- `opponentScore` (number, default: 0) - Player 2 score

### **⏱️ Timing Information**
- `startTime` (Date, nullable) - Game start time
- `endTime` (Date, nullable) - Game end time
- `playedAt` (Date) - When match was played
---

---

## **🤔 Discussion Points**

### **5. Scalability**
- Will this schema **scale** with user growth?
- Any **indexing optimizations** needed?
- **Performance considerations** for large datasets?

