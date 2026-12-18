# 👼 Guardian Angel
### An Anonymous Letter-Sharing & Participant Management Platform

Guardian Angel is a web-based anonymous letter-sharing platform designed to create meaningful connections through personalised messages within organised events and communities.

The platform allows participants to exchange anonymous letters with assigned recipients while maintaining a structured and private environment for communication. It also provides an administrative dashboard for managing participants, events and letter assignments.

Built with HTML, Tailwind CSS, JavaScript and Supabase, Guardian Angel combines an interactive user interface with backend services to support participant authentication, event management and anonymous communication.

---

## ✨ Key Features

### 💌 Anonymous Letter Sharing
- **Anonymous Messaging:** Allow participants to send letters to their assigned recipients without revealing their identities.
- **Recipient Assignment:** Connect participants with designated recipients through event-based assignments.
- **Letter Preview:** Review letters before confirming submission.
- **Personalised Messages:** Support aliases, hints and optional photo attachments to make letters more meaningful.
- **Private Inbox:** Allow participants to view letters addressed to them.
- **Letter Reactions:** Enable participants to react to received letters.
- **Angel Radar:** Provide notifications to keep participants informed of relevant letter activity.

### 👤 Participant Management
- **Participant Login:** Allow participants to log in by selecting their registered names and entering a four-digit PIN.
- **Session Management:** Maintain authenticated participant sessions.
- **Assigned Recipient Access:** Retrieve the recipient assigned to a participant for the active event.
- **Event-Based Participation:** Organise participants and letter exchanges according to events.

### 🛡️ Admin Dashboard
- **Participant Management:** Create and manage participant records.
- **Event Management:** Create and manage events.
- **Assignment Management:** Manually assign recipients to participants.
- **Centralised Management:** Manage participant and event information through the administrative interface.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, Tailwind CSS, JavaScript |
| Backend Services | Supabase Edge Functions |
| Edge Function Runtime | Deno |
| Database | Supabase PostgreSQL |
| Authentication | Custom PIN-based participant login |
| Database Security | Supabase Row Level Security (RLS) |
| Deployment | Netlify |
| Development Tools | Visual Studio Code, Git, GitHub |

---

## 🏗️ System Architecture

Guardian Angel uses a serverless architecture with Supabase providing database and backend functionality.

### Architecture Overview

```text
             PARTICIPANTS / ADMIN
                      |
                      v
             Web Application
          (HTML, Tailwind CSS,
              JavaScript)
                      |
                      v
               Supabase Client
                      |
             +--------+--------+
             |                 |
             v                 v
       Supabase Database   Edge Functions
        (PostgreSQL)          (Deno)
             |                 |
             +--------+--------+
                      |
                      v
             Application Data
       Participants, Events, Letters,
          Assignments & Reactions
                      |
                      v
                 Netlify
                Deployment
```

### Main Components

**1. Frontend – HTML, Tailwind CSS and JavaScript**

Provides the user interface for participants and administrators, including participant login, letter submission, inbox access and administrative management.

**2. Database – Supabase PostgreSQL**

Stores and manages application data, including participant records, events, recipient assignments, letters, reactions and notifications.

**3. Backend – Supabase Edge Functions**

Handles server-side operations such as participant authentication, session creation and other application processes.

**4. Deployment – Netlify**

Hosts the web application and provides access to the deployed website.

---

## 🗄️ Database Structure

The application uses Supabase PostgreSQL to organise and manage its data.

| Table | Purpose |
|---|---|
| `participants` | Stores participant information and login details. |
| `events` | Stores event information and configurations. |
| `assignments` | Manages recipient assignments between participants. |
| `letters` | Stores submitted anonymous letters. |
| `reactions` | Stores reactions to received letters. |
| `notifications` | Manages participant notifications. |
| `participant_login_attempts` | Tracks participant login attempts. |
| `participant_sessions` | Manages authenticated participant sessions. |

Row Level Security (RLS) policies are used to control database access and help protect participant information.

---

## 🔐 Authentication & Security

Guardian Angel implements a custom participant authentication flow.

### Participant Login Process

1. Participants select their registered name from a dropdown list.
2. Participants enter their assigned four-digit PIN.
3. The login request is validated through a Supabase Edge Function.
4. Upon successful authentication, a participant session is created.
5. The application retrieves the participant's information and assigned recipient for the active event.

### Security Measures

- Server-side PIN validation through Supabase Edge Functions.
- Login attempt rate limiting.
- Session token generation and validation.
- Session expiry after 12 hours.
- Database access controls through Row Level Security (RLS).

**Security Note:** The current MVP uses manually assigned PINs stored in the database. PIN hashing and stronger credential protection remain areas for improvement before production use. No real participant credentials should be committed to the repository.

---

## 📂 Project Structure

```text
guardian-angel/
│
├── index.html              # Main application entry point
├── README.md               # Project documentation
│
├── assets/                 # Images and other static assets
│
├── css/                    # Custom styles (if applicable)
│
├── js/                     # JavaScript application logic
│
├── supabase/
│   └── functions/          # Supabase Edge Functions
│
└── .gitignore              # Git ignored files
```

*The structure above illustrates the intended organisation. Adjust folder names to match the actual repository.*

---

## 🚀 Getting Started

### Prerequisites

Ensure that the following tools and accounts are available:

- Git
- Visual Studio Code
- A Supabase account
- A Netlify account
- Deno and Supabase CLI (for Edge Function development and deployment)

### 1. Clone the Repository

```bash
git clone https://github.com/imannadhirah/guardian-angel.git
```

### 2. Navigate to the Project Directory

```bash
cd guardian-angel
```

### 3. Configure Supabase

1. Create or access a Supabase project.
2. Configure the required PostgreSQL database tables.
3. Set up the required Row Level Security policies.
4. Configure the Supabase project URL and public client key in the application's frontend configuration.
5. Configure the required Edge Functions and their environment variables.

### 4. Deploy Supabase Edge Functions

Install and configure the Supabase CLI, authenticate and link your local project.

Deploy the participant login function:

```bash
supabase functions deploy participant-login
```

Configure the required secrets through Supabase rather than hardcoding sensitive credentials in the source code.

### 5. Run the Application Locally

Open the project using Visual Studio Code.

For a static HTML application, you can use the Live Server extension to preview the website locally.

Ensure that the Supabase configuration is correct before testing authentication and database functionality.

### 6. Deploy Using Netlify

1. Log in to Netlify.
2. Connect your Guardian Angel GitHub repository.
3. Configure the appropriate publish directory for the frontend.
4. Add the required frontend environment variables or configuration.
5. Deploy the website.

Once deployment is complete, Netlify will provide a public URL to access the application.

---

## 🎯 Project Objectives

1. To develop a web-based platform that facilitates anonymous letter exchanges among registered participants.
2. To implement participant authentication using a name-selection and PIN-based login mechanism.
3. To provide event-based recipient assignments for structured letter exchanges.
4. To develop an administrative dashboard for managing participants, events and assignments.
5. To integrate a cloud-based database and serverless backend services for application data management.
6. To provide a user-friendly and interactive platform that encourages meaningful connections through anonymous communication.

---

## 🔮 Future Improvements

- Implement secure PIN hashing and enhanced authentication mechanisms.
- Strengthen session management and database security.
- Improve administrative reporting and participant management capabilities.
- Enhance notification functionality and real-time updates.
- Improve application responsiveness across different devices.
- Introduce additional customisation options for letters and event configurations.

---

## 👩‍💻 Developer

**Iman Nadhirah binti Mohd Hafiz**

Bachelor of Computer Science (Hons.) Software Engineering  
Multimedia University (MMU), Cyberjaya, Malaysia

- GitHub: [@imannadhirah](https://github.com/imannadhirah)

---

*Guardian Angel — Creating meaningful connections, one anonymous letter at a time.*
