# Social Media App — Node.js / Express backend with REST, GraphQL and real-time chat

A social network backend: accounts with email OTP confirmation and Google sign-in, profiles, posts with images, comments and replies, likes, friend requests, a dashboard for admins, and one-to-one chat over Socket.IO. The same data is served through a REST API and a GraphQL endpoint.

> **Live API:** `<add your deployed URL here, e.g. https://social-api.example.com>`
> **Demo video:** `<add a 2-3 min walkthrough link here>`

## Stack

| Layer | What it uses |
| --- | --- |
| Runtime | Node.js 18+, ES modules (`"type": "module"`) |
| HTTP | Express 4 |
| Database | MongoDB with Mongoose 8 |
| Auth | JWT access + refresh tokens, two separate token families for users and admins |
| Query layer | GraphQL (`graphql` + `graphql-http`), with GraphQL Playground |
| Realtime | Socket.IO 4 |
| Files | Multer + Cloudinary |
| Email | Nodemailer (OTP confirmation, password reset) |
| Hardening | Helmet, CORS, `express-rate-limit`, Joi validation |

## How to run it

```bash
git clone https://github.com/Rashad-7/Social-Media.git
cd Social-Media
npm install
```

Create the env file the app loads at startup: `src/config/.env.dev` (this path is gitignored, so the repo does not ship it).

```dotenv
PORT=3000
DB_URL=mongodb://127.0.0.1:27017/social-media
APP_NAME=SocialApp

# hashing / encryption
SALT=10
SCERET_KEY=change-me
KEY_ENC=change-me-32-chars

# token signatures (user = "bearer", admin = "system")
USER_ACCESS_TOKEN=change-me
USER_REFRESH_TOKEN=change-me
ADMIN_ACCESS_TOKEN=change-me
ADMIN_REFRESH_TOKEN=change-me
EXPIRESIN=3600000

# mail + media
EMAIL=you@example.com
EMAIL_PASSWORD=app-password
CLOUD_NAME=your-cloudinary-cloud
API_KEY=your-cloudinary-key
API_SECRET=your-cloudinary-secret
WEB_CLIENT_ID=your-google-oauth-client-id

# pagination defaults
MOOD=dev
PAGE=1
SIZE=10
```

Then:

```bash
npm run dev     # node --watch index.js
```

The server logs its port on boot. Uploaded files are served from `/uploads`.

## API

Everything under `/auth` and `/user`, `/post`, `/chat` is JSON. Protected routes take `Authorization: bearer <accessToken>` for users, or `Authorization: system <accessToken>` for admin tokens.

### Auth — `/auth`

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/auth/signup` | Register with Joi-validated body; sends an OTP email |
| PATCH | `/auth/confirmEmail` | Confirm the account with the OTP |
| POST | `/auth/login` | Email + password login, returns access and refresh tokens |
| POST | `/auth/loginWithGamil` | Google sign-in (ID token verified with `google-auth-library`) |
| GET | `/auth/refresh_token` | Exchange a refresh token for a new access token |
| PATCH | `/auth/forgot-password` | Send a reset OTP |
| PATCH | `/auth/validteForgot-password` | Verify the reset OTP |
| PATCH | `/auth/rest-password` | Set the new password |

### Users — `/user` (all authenticated)

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/user/profile` | Current user's profile |
| PATCH | `/user/profile` | Update profile fields |
| PATCH | `/user/profile/image`, `/user/profile/cover`, `/user/profile/idntity` | Avatar, cover photo, ID document upload |
| PATCH | `/user/profile/email`, `/user/profile/reset_email`, `/user/profile/update_password` | Credential changes (each with its own OTP step) |
| GET | `/user/profile/:profileId` | View someone else's public profile |
| PATCH | `/user/profile/friends/:friendId` | Send a friend request |
| PATCH | `/user/profile/friends/:friendRequestId/response` | Accept or reject a request |
| GET | `/user/profile/dashboard` | Admin dashboard data |
| PATCH | `/:userId/profile/dashboard/role` | Admin: change a user's role |

### Posts — `/post`

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/post` | Paginated post list |
| POST | `/post` | Create a post, up to 2 image attachments |
| PATCH | `/post/:postId` | Edit a post |
| DELETE | `/post/:postId` | Soft-delete (freeze) a post |
| PATCH | `/post/:postId/restore` | Restore a frozen post |
| PATCH | `/post/:postId/likePost` | Like or unlike |

Comments are mounted as a nested router on `/post/:postId/comment`:

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/post/:postId/comment` | Add a comment (up to 2 images) |
| POST | `/post/:postId/comment/:commentId` | Reply to a comment |
| PATCH | `/post/:postId/comment/:commentId` | Edit a comment |
| DELETE | `/post/:postId/comment/:commentId/freeze` | Freeze a comment |
| PATCH | `/post/:postId/comment/:commentId/unFreeze` | Unfreeze a comment |

### Chat — `/chat`

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/chat/:friendId` | Message history with one friend |

### GraphQL

- `POST /graphql` — the endpoint (via `graphql-http`)
- `GET /playground` — GraphQL Playground pointed at `/graphql`

| Operation | Fields |
| --- | --- |
| Query `postList` | Paginated posts |
| Query `getProfile` | Current user profile (takes the `authorization` header as an argument) |
| Mutation `likePost` | `postId`, `action: like \| unLike`, `authorization` |

### Realtime — Socket.IO

The Socket.IO server shares the HTTP server. A socket is authenticated once, when it connects, and the server keeps an in-memory map of `userId -> socketId`.

| Event | Direction | What it does |
| --- | --- | --- |
| `sendMessage` | client → server | `{ message, destId }` — finds or creates the conversation, appends the message, saves it |
| `successMessage` | server → client | Echo of the saved conversation back to the sender |
| `receiveMessage` | server → recipient | The same message pushed to the recipient's live socket |
| `socket_Error` | server → client | Authentication or validation failure |

Connecting without a valid token leaves the socket unauthenticated, and every `sendMessage` from it comes back as `socket_Error`. Disconnecting removes the user from the map.

Messages are encrypted with `crypto-js` (key from `KEY_ENC`) before they are stored, and decrypted on read.

## Architecture notes

```
src/
├── app.controller.js        # middleware stack + route mounting
├── DB/                      # connection + models (User, Post, Comment, Chat, FriendRequest)
├── middleware/              # auth, authorization, validation, socket auth, graphql auth
├── modules/
│   ├── auth/                # signup, login, Google login, refresh, password reset
│   ├── user/                # profile, roles, friend requests, dashboard
│   ├── post/                # REST + GraphQL resolvers and services
│   ├── comment/             # nested under /post/:postId/comment
│   ├── chat/                # conversation history
│   └── Socket/              # Socket.IO wiring and message delivery
└── utils/                   # security (JWT, hashing, encryption), mail, multer, responses
```

- **Routes are thin, services do the work.** Controllers only compose middleware and hand off to `services/*.service.js`.
- **Two token families.** `bearer` tokens use the user signatures, `system` tokens use the admin signatures, so one codebase serves two privilege levels without a second auth service.
- **Soft deletes.** Posts and comments are frozen rather than removed, and can be restored by an authorized user.
- **Errors in one place.** `globalErrorHandling` maps thrown errors to JSON responses; `asyncHandler` wraps async controllers so rejections reach it.
- **Rate limits per surface.** `/auth` allows 5 requests per 2 minutes and `/post` allows 2 per 2 minutes per IP.

## Known gaps

- `src/config/.env.dev` must be created locally; there is no `.env.example` in the repo yet.
- No `.gitignore`, so `node_modules` and local config are easy to commit by accident.
- No automated tests.
