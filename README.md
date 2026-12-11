https://docs.google.com/presentation/d/1HLuA3z1CUs5or6NKuOlGVwrS480iJl4d/edit?slide=id.p1#slide=id.p1# MindBridge - Digital Mental Health & Psychological Support System

A comprehensive digital platform designed to help students in higher education manage stress, anxiety, and emotional wellbeing through mood tracking, journaling, a supportive wellness chatbot, and a unique gamified Virtual Mental Health Garden.

---

## Features

### 1. Student Authentication
- Secure signup and login with JWT-based authentication
- Password hashing with BCrypt
- Auto-creation of first garden plant on registration

### 2. Mood Tracking
- 5-level emoji-based mood selector (Awful → Great)
- Optional mood notes for context
- Weekly summary with average mood and log count
- Scrollable mood history with timestamps

### 3. Daily Journaling
- Split-panel UI with entry list and editor
- Writing prompt chips (Gratitude, Feelings, Challenges, Wins, Letting Go)
- Full CRUD operations (create, read, delete)
- Character counter and view mode

### 4. Wellness Support Chatbot (Rule-Based)
- Keyword-based mental health response engine covering topic categories:
  Anxiety, Stress, Sadness, Loneliness, Sleep, Academics, Self-esteem, Relationships, Positive emotions, Crisis support, and General
- Randomized responses for natural conversation variety
- Crisis detection with emergency hotline information
- Chat history persistence and clear option
- Typing indicator animation and quick-reply chips

### 5. Virtual Mental Health Garden (Gamification)
- Digital plants grow through 5 stages: **Seed → Sprout → Small Plant → Flowering Plant → Tree**
- Pure CSS animated plants with unique visuals per stage (swaying, blooming flowers, sparkling fruits)
- Animated garden scene with sun, floating clouds, and ground
- XP earned through wellness activities:
  | Activity | XP |
  |---|---|
  | Log mood | +10 |
  | Write journal | +20 |
  | Chatbot session (5+ msgs) | +10 |
- Plant a new seed when current plant reaches Tree stage
- Garden collection to view all grown plants

### 6. Daily Affirmations
- Curated daily motivational quotes displayed across the app
- Randomized rotation for variety

### 7. Self-Assessment Quizzes
- PHQ-9 (Depression screening, 9 questions)
- GAD-7 (Anxiety screening, 7 questions)
- Severity scoring with personalized recommendations
- Assessment history tracking
- Earns +20 XP per completed quiz

### 8. User Profile
- Profile overview with avatar, stats, and badges
- Editable name and university
- Quick links to all features
- Member-since and activity summary

### 9. Progress Analytics
- Summary dashboard with total counts and XP
- 30-day mood trend (SVG line chart)
- Week-over-week mood comparison with change indicators
- Mood distribution (horizontal bar chart)
- Activity breakdown by type with XP totals
- Weekly activity bar chart with today highlighted
- Consecutive day streak counter

### 10. Challenges & Badges
- Daily challenges (log mood, write journal, chat with companion) with XP rewards
- Achievement badges earned by staying consistent (first mood, 10 moods, 5 journals, streaks, and more)
- Badge showcase on the dashboard and challenges page

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (Vanilla) |
| Backend | Java 17, Spring Boot 3.2.4 |
| Security | Spring Security, JWT (jjwt 0.12.5) |
| Database | MySQL 8+ |
| ORM | Spring Data JPA / Hibernate |
| Build | Maven |

---

## Project Structure

```
MindBridge/
├── backend/
│   ├── pom.xml
│   └── src/main/java/com/mindbridge/app/
│       ├── MindBridgeApplication.java
│       ├── config/          (CorsConfig, SecurityConfig)
│       ├── controller/      (Auth, Mood, Journal, Chat, Garden, Analytics)
│       ├── dto/             (Request/Response DTOs)
│       ├── enums/           (GrowthStage, ActivityType, SenderType)
│       ├── model/           (User, MoodEntry, Journal, ChatMessage, GardenPlant, ActivityLog)
│       ├── repository/      (JPA repositories)
│       ├── security/        (JwtUtil, JwtAuthFilter)
│       └── service/         (Business logic for all features)
│
└── frontend/
    ├── index.html           (Landing page)
    ├── css/                 (style, auth, dashboard, mood, journal, chatbot, garden, analytics, challenges, assessment, profile)
    ├── js/                  (api, app, auth, mood, journal, chatbot, garden, analytics, challenges, assessment, profile)
    └── pages/               (login, signup, dashboard, mood, journal, chatbot, garden, analytics, challenges, assessment, profile)
```

---

## Prerequisites

- **Java 17** or higher
- **Maven 3.8+**
- **MySQL 8+**
- **VS Code** with Live Server extension (for frontend)

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/MindBridge.git
cd MindBridge
```

### 2. Configure the database

Create a MySQL database (or let the app create it automatically):

```sql
CREATE DATABASE mindbridge_db;
```

Update the database credentials in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mindbridge_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password
```

### 3. Run the backend

```bash
cd backend
mvn spring-boot:run
```

The API server will start at `http://localhost:8080`.

### 4. Run the frontend

Open the `frontend/` folder in VS Code and start **Live Server** on port 5500, or simply open `frontend/index.html` in a browser.

> **Note:** The CORS config allows `http://localhost:5500` and `http://127.0.0.1:5500`. If your Live Server runs on a different port, update `CorsConfig.java`.

---

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register new student |
| POST | `/api/auth/login` | Login and receive JWT |

### Mood Tracking
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/mood` | Log a mood entry |
| GET | `/api/mood` | Get mood history |
| GET | `/api/mood/weekly` | Get weekly mood summary |
| DELETE | `/api/mood/{id}` | Delete mood entry |

### Journaling
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/journals` | Create journal entry |
| GET | `/api/journals` | List all entries |
| GET | `/api/journals/{id}` | Get single entry |
| DELETE | `/api/journals/{id}` | Delete entry |

### Chatbot
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/chat/send` | Send message and get response |
| GET | `/api/chat/history` | Get conversation history |
| DELETE | `/api/chat/history` | Clear chat history |

### Garden
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/garden` | Get garden state |
| POST | `/api/garden/plant` | Plant a new seed |
| GET | `/api/garden/activities` | Get activity history |
| DELETE | `/api/garden/{id}` | Delete a plant |

### Challenges & Badges
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/challenges` | Get daily challenges and badges |

### Self-Assessment
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/assessment` | Submit quiz result |
| GET | `/api/assessment` | Get assessment history |
| DELETE | `/api/assessment/{id}` | Delete assessment |

### Affirmations
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/affirmations/today` | Get today's affirmation |
| GET | `/api/affirmations/random` | Get random affirmation |

### Profile
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/profile` | Get user profile |
| PUT | `/api/profile` | Update profile |

### Analytics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/summary` | Overall stats summary |
| GET | `/api/analytics/moods` | Mood trend and distribution |
| GET | `/api/analytics/activities` | Activity breakdown |
| GET | `/api/analytics/heatmap` | Activity heatmap data |

---

## Database Schema

The application uses 7 tables, all auto-created by Hibernate:

- **users** — Student accounts
- **mood_entries** — Mood logs with level (1-5) and notes
- **journals** — Journal entries with title and content
- **chat_messages** — Chatbot conversation history
- **garden_plants** — Virtual plants with growth stages and XP
- **activity_log** — All wellness activities for gamification and analytics
- **assessment_results** — PHQ-9 / GAD-7 quiz scores and severity levels

---

## PPT PRESENTATION

> https://docs.google.com/presentation/d/1HLuA3z1CUs5or6NKuOlGVwrS480iJl4d/edit?slide=id.p1#slide=id.p1



---

## License

This project is developed for academic purposes as part of a higher education research initiative on digital mental health support systems.
