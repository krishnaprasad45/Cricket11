# Fantasy Cricket App 🏏: Team Entries and Result Processing

## Description
The backend of a fantasy cricket application where users create teams and enter them into contests. The app processes real match results and calculates each team's points.

### Instructions to Run the App
1. This repository contains only the server side.
2. Clone the repository: `git clone https://github.com/krishnaprasad45/Cricket11.git`
3. Install the dependencies: `npm install`
4. Start the development server: `npm start`
5. Create your own `.env` file with the variables below. Secret values are not included in this repository.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `HOST` | Host name of the server |
| `PORT` | Port the server listens on |
| `MONGO_URL` | MongoDB connection string |

### API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/add-team` | Add a team entry |
| GET | `/process-result` | Process the match result |
| GET | `/team-result` | View the team results |

### Tools, libraries and technologies
1. Clean Architecture
2. Node.js and Express.js
3. MongoDB Atlas and Mongoose (cloud database and schema modelling)
4. TypeScript
5. CORS (to control access from other domains)
6. ESLint (to maintain consistent coding standards and identify potential errors)
7. Error-handling middleware (to handle errors in one place)
8. Logging middleware (to track requests, responses and errors)
9. MongoDB aggregation pipeline (to sort, filter, add fields and project data in one query)

### How it works
1. Users create a team from the list of available players. Every team must have 11 players and meet the following criteria:

   | Player Type     | Min | Max |
   |-----------------|-----|-----|
   | Wicketkeeper    | 1   | 8   |
   | Batter          | 1   | 8   |
   | All-rounder     | 1   | 8   |
   | Bowler          | 1   | 8   |

After selecting 11 players, the user chooses a captain and a vice-captain. The captain earns 2x the points they score in the real match, and the vice-captain earns 1.5x.

**Batting points**

- Run: +1
- Boundary Bonus: +1
- Six Bonus: +2
- 30 Run Bonus: +4
- Half-century Bonus: +8
- Century Bonus: +16
- Dismissal for a Duck: -2 (batter, wicketkeeper and all-rounder only)

**Bowling points**

- Wicket (Excluding Run Out): +25
- Bonus (LBW / Bowled): +8
- 3 Wicket Bonus: +4
- 4 Wicket Bonus: +8
- 5 Wicket Bonus: +16
- Maiden Over: +12

**Fielding points**

- Catch: +8
- 3 Catch Bonus: +4
- Stumping: +12
- Run Out: +6

2. Users earn points based on the match result and the players they selected. The team with the most points wins. If several teams share the top score, they all win.
3. Users can see the registered teams listed by rank and points.

### Demo video


[![Thumbnail](https://static.vecteezy.com/system/resources/previews/015/873/760/original/click-here-icon-in-flat-style-pointer-clicking-illustration-on-isolated-background-web-button-sign-business-concept-vector.jpg)](https://drive.google.com/file/d/1hHDPFMKTCOmg8w5ioH3bOkZ3bIjNSOYJ/view?usp=sharing)
