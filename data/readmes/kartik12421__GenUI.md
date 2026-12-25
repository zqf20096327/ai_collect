# GenUI

GenUI is a web app for generating React components with AI, previewing and saving them, and browsing a collection of published components. The repository also contains **genui-library**, a separately buildable React component library.

## Repository layout

```text
client/    React 19 application built with Vite
server/    Express API with MongoDB, authentication, AI generation, and payments
library/   React component library published as genui-library
```

## Requirements

- Node.js and npm
- MongoDB connection string
- Firebase project configured for Google sign-in
- OpenRouter API key for AI component generation
- Razorpay credentials if you want to use paid plans

## Run locally

Install dependencies in each package:

```bash
cd server && npm install
cd ../client && npm install
```

Create `server/.env`:

```dotenv
PORT=5000
FRONTEND_URL=http://localhost:5173
MONGODG_URL=mongodb://127.0.0.1:27017/genui
JWT_SECRET=replace-with-a-long-random-secret
OPENROUTER_API_KEY=your-openrouter-api-key
RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
```

`MONGODG_URL` is the variable name currently used by the server. Razorpay values are only needed for payment flows.

Create `client/.env`:

```dotenv
VITE_BACKEND_URL=http://localhost:5000
VITE_FIREBASE_API_KEY=your-firebase-web-api-key
VITE_RAZORPAY_KEY_ID=your-razorpay-key-id
```

The Firebase project ID and other Firebase settings are currently set in `client/src/utils/firebase.js`; set up Google sign-in for that project or update those settings for your own Firebase project. The client and server URLs must match the local addresses above.

Start the API and web app in separate terminals from the repository root:

```bash
cd server && npm run dev
```

```bash
cd client && npm run dev
```

Vite prints the local URL (typically `http://localhost:5173`). The API listens on the configured `PORT`. For a production client build, run `cd client && npm run build`; to preview it locally, run `cd client && npm run preview`.

## App features

- Sign in with Google through Firebase
- Generate React components from prompts using OpenRouter
- Preview generated code, save components, and publish components as an administrator
- Browse published components and manage saved components
- Manage users and published components in the admin area
- Purchase plans through Razorpay

New accounts receive the `user` role and 150 AI credits. Component generation costs 50 credits per request. To grant administrator access, update that user's `role` to `admin` in MongoDB.

## API routes

All routes are prefixed with `/api`. Routes marked **Auth** require the session token cookie.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/auth/google` | Public | Create or sign in a user from Google profile details |
| `GET` | `/auth/logout` | Public | Clear the session cookie |
| `GET` | `/user/currentUser` | Auth | Get the signed-in user |
| `GET` | `/user/users` | Auth, admin | List users |
| `POST` | `/component/generate` | Auth | Generate a component with AI |
| `POST` | `/component/save` | Auth | Save a component |
| `POST` | `/component/publish` | Auth, admin | Publish a component |
| `GET` | `/component/components` | Public | List published components |
| `POST` | `/payment/create` | Auth | Create a Razorpay order |
| `POST` | `/payment/verify` | Auth | Verify a Razorpay payment |

## Component library

The `library/` package builds the `genui-library` npm package. It requires React 18 or later as a peer dependency.

```bash
cd library
npm install
npm run build
```

Import exported components from the package:

```jsx
import { Button, HeroSection, NavBar } from "genui-library";

function App() {
  return (
    <>
      <NavBar />
      <HeroSection />
      <Button label="Get started" />
    </>
  );
}
```

See [`library/README.md`](library/README.md) for the package overview. The deployed project is available at [genui-1-tkei.onrender.com](https://genui-1-tkei.onrender.com).

## Package scripts

| Package | Command | Purpose |
| --- | --- | --- |
| `client` | `npm run dev` | Start Vite development server |
| `client` | `npm run build` | Build the web client |
| `client` | `npm run lint` | Run ESLint |
| `server` | `npm run dev` | Start API with nodemon |
| `server` | `npm start` | Start API with Node.js |
| `library` | `npm run build` | Build library bundles |

