# **📋 Complete Entity Attributes List**

## **1. User Entity** (Core User Management)

### **🔑 Primary Identification**
- `id` (number) - Primary key, auto-increment
- `username` (string, 30 chars, unique) - Login identifier
- `passwordHash` (text) - Hashed password

### **👤 Profile Information**
- `displayName` (string, 50 chars, nullable) - Display name
- `firstName` (string, 50 chars, nullable) - First name
- `lastName` (string, 50 chars, nullable) - Last name

### **🖼️ Avatar Management**
- `avatarUrl` (text, nullable) - Avatar image URL
- `hasCustomAvatar` (boolean, default: false) - Has custom avatar
- `avatarUploadDate` (Date, nullable) - When avatar was uploaded

### **📊 Status & Activity**
- `onlineStatus` (enum: ONLINE, OFFLINE, AWAY, IN_GAME, BUSY, default: OFFLINE)
- `activityType` (string, 50 chars, nullable) - Current activity
- `lastSeen` (Date) - Last time user was seen
- `lastActivity` (Date) - Last activity timestamp

### **🔐 Security & Authentication**
- `role` (enum: USER, ADMIN, MODERATOR, default: USER)
- `isVerified` (boolean, default: false) - Account verified
- `isLocked` (boolean, default: false) - Account locked
- `failedLoginAttempts` (number, default: 0) - Failed login count
- `lockedUntil` (Date, nullable) - Lock expiration

### **🔒 Two-Factor Authentication**
- `twoFactorEnabled` (boolean, default: false) - 2FA enabled
- `twoFactorSecret` (text, nullable) - 2FA secret key
- `backupCodes` (text, nullable) - JSON array of backup codes

### **🔒 Privacy Settings**
- `profileVisibility` (enum: PUBLIC, FRIENDS, PRIVATE, default: PUBLIC)
- `statusVisibility` (enum: PUBLIC, FRIENDS, HIDDEN, default: FRIENDS)
- `matchHistoryVisibility` (enum: PUBLIC, FRIENDS, PRIVATE, default: FRIENDS)

### **⏰ Timestamps**
- `createdAt` (Date) - Account creation
- `updatedAt` (Date) - Last update
- `lastLogin` (Date, nullable) - Last login time

---

## **2. UserStatistics Entity** (Game Performance)

### **🎮 Basic Game Statistics**
- `id` (number) - Primary key
- `user` (User) - Foreign key to User
- `totalGames` (number, default: 0) - Total games played
- `wins` (number, default: 0) - Games won
- `losses` (number, default: 0) - Games lost
- `draws` (number, default: 0) - Games drawn
- `winPercentage` (decimal 5,2, default: 0.00) - Win percentage

### **🏆 Tournament Statistics**
- `tournamentsPlayed` (number, default: 0) - Tournaments participated
- `tournamentsWon` (number, default: 0) - Tournaments won
- `tournamentFinals` (number, default: 0) - Finals reached
- `tournamentSemifinals` (number, default: 0) - Semifinals reached
- `tournamentWinRate` (decimal 5,2, default: 0.00) - Tournament win rate

### **📈 Performance Metrics**
- `averageScore` (decimal 5,2, default: 0.00) - Average score per game
- `highestScore` (number, default: 0) - Highest score achieved
- `averageOpponentScore` (decimal 5,2, default: 0.00) - Average opponent score
- `averageGameDuration` (number, default: 0) - Average game time (seconds)
- `shortestGame` (number, default: 0) - Shortest game (seconds)
- `longestGame` (number, default: 0) - Longest game (seconds)

### **🔥 Streak Tracking**
- `currentWinStreak` (number, default: 0) - Current win streak
- `bestWinStreak` (number, default: 0) - Best win streak ever
- `currentLossStreak` (number, default: 0) - Current loss streak
- `worstLossStreak` (number, default: 0) - Worst loss streak ever

### **⭐ Ranking & Rating**
- `currentRating` (number, default: 1000) - Current ELO rating
- `highestRating` (number, default: 1000) - Highest rating achieved
- `ratingChangeLastGame` (number, default: 0) - Rating change from last game

### **📅 Time-based Statistics**
- `gamesToday` (number, default: 0) - Games played today
- `gamesThisWeek` (number, default: 0) - Games this week
- `gamesThisMonth` (number, default: 0) - Games this month
- `totalPlaytime` (number, default: 0) - Total playtime (seconds)

### **🎯 Additional Metrics**
- `perfectGames` (number, default: 0) - Games won with max score
- `comebackWins` (number, default: 0) - Wins after being behind
- `quickWins` (number, default: 0) - Wins under 2 minutes

### **⏰ Timestamps**
- `createdAt` (Date) - Statistics creation
- `updatedAt` (Date) - Last update
- `lastGameAt` (Date, nullable) - Last game played

---

## **3. MatchHistory Entity** (Game Matches)

### **👥 Match Participants**
- `id` (number) - Primary key
- `user` (User) - Player 1 (foreign key)
- `opponent` (User) - Player 2 (foreign key)

### **🏆 Tournament Context**
- `tournamentId` (number, nullable) - Tournament ID
- `tournamentRound` (string, 50 chars, nullable) - Tournament round
- `tournamentMatchType` (string, 30 chars, nullable) - Match type

### **🎮 Game Details**
- `gameType` (enum: 1v1, TOURNAMENT, PRACTICE, RANKED, default: 1v1)
- `gameMode` (enum: CLASSIC, SPEED, POWER_UP, CUSTOM, default: CLASSIC)
- `difficultyLevel` (enum: EASY, NORMAL, HARD, EXPERT, default: NORMAL)

### **🏁 Results**
- `result` (enum: WIN, LOSS, DRAW, FORFEIT, TIMEOUT) - Match result
- `userScore` (number, default: 0) - Player 1 score
- `opponentScore` (number, default: 0) - Player 2 score

### **⏱️ Timing Information**
- `gameDuration` (number, nullable) - Game duration (seconds)
- `startTime` (Date, nullable) - Game start time
- `endTime` (Date, nullable) - Game end time
- `playedAt` (Date) - When match was played

### **📊 Detailed Game Data**
- `gameDetails` (text, nullable) - JSON with detailed game info
- `replayData` (text, nullable) - Base64 encoded replay data

### **💻 Technical Details**
- `platform` (enum: WEB, MOBILE, DESKTOP, default: WEB)
- `gameVersion` (string, 20 chars, nullable) - Game version
- `connectionQuality` (enum: EXCELLENT, GOOD, FAIR, POOR, nullable)

### **📝 Metadata**
- `isRanked` (boolean, default: true) - Is ranked match
- `isValid` (boolean, default: true) - Match is valid
- `notes` (text, nullable) - Additional notes

### **🔒 Privacy**
- `visibility` (enum: PUBLIC, FRIENDS, PRIVATE, HIDDEN, default: PUBLIC)

---

## **4. UserSessions Entity** (Session Management)

### **🔑 Session Identification**
- `id` (number) - Primary key
- `user` (User) - Foreign key to User
- `sessionToken` (string, 255 chars, unique) - Session token
- `refreshToken` (string, 255 chars, unique, nullable) - Refresh token

### **🌐 Connection Info**
- `ipAddress` (string, 45 chars, nullable) - IP address
- `userAgent` (text, nullable) - Browser/client info
- `deviceType` (string, 50 chars, nullable) - Device type
- `location` (string, 100 chars, nullable) - Geographic location

### **📊 Session Status**
- `isActive` (boolean, default: true) - Session is active
- `lastActivity` (Date) - Last activity timestamp

### **⏰ Timestamps**
- `createdAt` (Date) - Session creation
- `expiresAt` (Date) - Session expiration

---

## **5. UserPreferences Entity** (User Settings)

### **🎨 UI Preferences**
- `id` (number) - Primary key
- `user` (User) - One-to-one with User
- `theme` (enum: LIGHT, DARK, AUTO, default: LIGHT)

### **🎮 Game Preferences**
- `gameSound` (boolean, default: true) - Sound enabled
- `gameMusic` (boolean, default: true) - Music enabled
- `gameEffects` (boolean, default: true) - Visual effects
- `autoReady` (boolean, default: false) - Auto-ready for matches
- `spectatorMode` (boolean, default: true) - Allow spectating

### **🔔 Notification Preferences**
- `emailNotifications` (boolean, default: true) - Email notifications
- `pushNotifications` (boolean, default: true) - Push notifications
- `friendRequests` (boolean, default: true) - Friend request notifications
- `tournamentNotifications` (boolean, default: true) - Tournament notifications
- `matchInvites` (boolean, default: true) - Match invite notifications

### **🔒 Privacy Preferences**
- `showOnlineStatus` (boolean, default: true) - Show online status
- `showLastSeen` (boolean, default: true) - Show last seen
- `allowFriendRequests` (boolean, default: true) - Allow friend requests
- `publicProfile` (boolean, default: true) - Public profile

### **⏰ Timestamps**
- `createdAt` (Date) - Preferences creation
- `updatedAt` (Date) - Last update

---

## **📊 Summary Statistics**

| Entity | Total Attributes | Required | Optional | Enums |
|--------|------------------|----------|----------|-------|
| **User** | 25 | 8 | 17 | 4 |
| **UserStatistics** | 25 | 3 | 22 | 0 |
| **MatchHistory** | 20 | 4 | 16 | 7 |
| **UserSessions** | 9 | 5 | 4 | 0 |
| **UserPreferences** | 18 | 3 | 15 | 2 |
| **TOTAL** | **97** | **23** | **74** | **13** |

---

## **🤔 Discussion Points**

### **1. Core vs Optional Attributes**
- Which attributes are **essential** for MVP?
- Which can be **added later**?
- Any attributes that are **redundant**?


### **2. Game-Specific Features**
- Are the **game statistics** sufficient for your games?
- Do we need **additional match data**?
- Any **tournament-specific** requirements?

### **5. Scalability**
- Will this schema **scale** with user growth?
- Any **indexing optimizations** needed?
- **Performance considerations** for large datasets?

