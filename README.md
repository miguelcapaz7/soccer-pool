# Soccer Pool

A web-based World Cup soccer prediction pool built with React, Vite, and Firebase. Users can register, submit their match predictions, and compete with other participants on a shared leaderboard.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Front-end user interface |
| Vite | Development server and build tooling |
| JavaScript | Application logic |
| React Router | Client-side routing |
| Firebase Authentication | User authentication |
| Cloud Firestore | Database and application data |
| Bootstrap | UI styling and responsive layout |
| GitHub Pages | Application hosting |
| GitHub Actions | Automated build and deployment |
| ESLint | Code quality and linting |

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 24
- npm
- Git

### Installation

1. Clone the repository:

```bash
git clone https://github.com/miguelcapaz7/soccer-pool.git
```

2. Navigate to the project directory:

```bash
cd soccer-pool
```

3. Install dependencies:

```bash
npm install
```

### Environment Configuration

The application uses Firebase for authentication and database services.

Create a `.env.local` file in the project root and configure the following environment variables:

```env
VITE_API_KEY=your_firebase_api_key
VITE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_PROJECT_ID=your_firebase_project_id
VITE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_APP_ID=your_firebase_app_id
VITE_MEASUREMENT_ID=your_firebase_measurement_id
```

Use the Firebase configuration for your development project when running locally.

**Important:** Do not commit `.env.local` or other files containing environment-specific configuration to the repository.

### Running Locally

Start the Vite development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, typically:

```text
http://localhost:5173
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the local development server |
| `npm run build` | Builds the application for production |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint to check for code issues |

## Firebase Configuration

The application uses separate Firebase projects to isolate development and production environments.

- **Development:** Used for local development and testing.
- **Production:** Used by the deployed application.

Firebase services used by the application include:

- Firebase Authentication for user accounts and authentication.
- Cloud Firestore for user profiles, submitted picks, master predictions, and leaderboard records.

The application uses Firestore collections such as:

| Collection | Purpose |
|---|---|
| `users` | User profiles and submission status |
| `userPicks` | Individual participant predictions |
| `master` | Official/master predictions |
| `leaderboard` | Participant scoring records |
| `metadata` | Leaderboard update information |

### Firestore Security Rules

The application uses Firebase Authentication and Cloud Firestore Security Rules to control access to stored data. Access is restricted to authenticated users, with additional permissions based on user ownership and administrator roles.

| Collection | Access Rules |
|---|---|
| `users` | Users can read and update their own profile. Administrators can read and manage all user profiles. |
| `leaderboard` | Authenticated users can read leaderboard data. Users can create their own leaderboard entry, while administrators can update or delete entries. |
| `userPicks` | Users can read and manage their own picks. Administrators can access and manage all users' picks. |
| `master` | Authenticated users can read master picks for steps 1–5. Only administrators can modify them. |
| `metadata` | Authenticated users can read metadata. Only administrators can update the leaderboard metadata document. |

All other Firestore document access is denied by default.

## Deployment

The application is deployed to GitHub Pages using GitHub Actions.

### Deployment Process

1. Develop and test changes on the `dev` branch.
2. Verify functionality against the development Firebase project.
3. Create a pull request from `dev` into `main`.
4. Review and merge the pull request.
5. GitHub Actions automatically builds and deploys the application.

### GitHub Secrets

The production deployment workflow uses GitHub repository secrets to provide the production Firebase configuration during the Vite build process.

Configure the following repository secrets under **Settings → Secrets and variables → Actions**:

- `VITE_API_KEY`
- `VITE_AUTH_DOMAIN`
- `VITE_PROJECT_ID`
- `VITE_STORAGE_BUCKET`
- `VITE_MESSAGING_SENDER_ID`
- `VITE_APP_ID`
- `VITE_MEASUREMENT_ID`

## Project Structure

```text
soccer-pool/
├── public/
├── src/
│   ├── assets/           # Images and stylesheets
│   ├── components/       # Reusable UI components
│   ├── context/          # Authentication and application context
│   ├── hooks/            # Custom React hooks
│   ├── layouts/          # Reusable page layouts
│   ├── pages/            # Application pages
│   ├── scripts/          # Custom scripts
│   ├── utils/            # Helper functions and scoring logic
│   ├── firebase.js       # Firebase initialization
│   ├── App.jsx           # Application routes and layout
│   └── main.jsx          # Application entry point
├── .github/
│   └── workflows/
│       └── deploy.yml    # GitHub Pages deployment workflow
├── .gitignore
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
└── vite.config.js
```