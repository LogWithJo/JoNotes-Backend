# Application Data Specification

This specification reflects the current backend implementation in `prisma/schema.prisma`, Express routes/controllers, middleware, and pagination helpers. There are no separate Zod/Joi/Yup validation schemas; validation is inline.

## 1. Entities and fields

### User

| Field | Type | Classification | Notes |
|---|---|---|---|
| `id` | `Int` | Internal ID | Auto-increment primary key; returned in `/me` and note records. |
| `email` | `String` | User-facing | Unique; credential auth trims and lowercases it. |
| `password` | `String?` | Internal secret | Bcrypt hash; nullable for OAuth-only users; never returned by `/me`. |
| `name` | `String?` | User-facing | OAuth profile name; may be `null`. |
| `avatar` | `String?` | User-facing | OAuth profile image URL; may be `null`. |
| `createdAt` | `DateTime` | Internal timestamp / profile metadata | Auto-set; returned by `/me`. |
| `notes` | `Note[]` | Internal relation | User-owned notes; cascade behavior on user deletion. |
| `accounts` | `Account[]` | Internal relation | Linked OAuth providers. |
| `refreshTokens` | `RefreshToken[]` | Internal relation | Stored refresh-token records. |

### Account

| Field | Type | Classification | Notes |
|---|---|---|---|
| `id` | `Int` | Internal ID | Auto-increment primary key. |
| `provider` | `String` | Internal auth metadata | Current values are `google` or `github`. |
| `providerAccountId` | `String` | Internal auth identifier | Provider-issued ID; unique with `provider`. |
| `userId` | `Int` | Internal foreign key | References `User`; cascade on user deletion. |
| `createdAt` | `DateTime` | Internal timestamp | Auto-set. |

### RefreshToken

| Field | Type | Classification | Notes |
|---|---|---|---|
| `id` | `Int` | Internal ID | Auto-increment primary key. |
| `token` | `String` | Internal secret/session credential | Unique stored refresh JWT; not part of normal entity responses. |
| `userId` | `Int` | Internal foreign key | References `User`; cascade on user deletion. |
| `revoked` | `Boolean` | Internal auth state | Defaults to `false`. |
| `expiresAt` | `DateTime` | Internal timestamp | Calculated from refresh-token configuration. |
| `createdAt` | `DateTime` | Internal timestamp | Auto-set. |
| `updatedAt` | `DateTime` | Internal timestamp | Updated automatically when the record changes. |

### Note

| Field | Type | Classification | Notes |
|---|---|---|---|
| `id` | `Int` | Internal ID / user-visible reference | Auto-increment primary key; used in note URLs and mutations. |
| `title` | `String` | User-facing | Required on create. |
| `content` | `String` | User-facing | Defaults to `""` in the database and on create when omitted/falsy. |
| `category` | `String` | User-facing | Required on create. |
| `isPin` | `Boolean` | User-facing state | Defaults to `false`; toggled by the pin action. Maximum three pinned notes per user. |
| `userId` | `Int` | Internal foreign key | Ownership field; returned in note objects. |
| `createdAt` | `DateTime` | Internal timestamp | Returned in note objects; used for ordering/cursors. |
| `updatedAt` | `DateTime` | Internal timestamp | Returned in note objects. |

## 2. User actions, CRUD, and mutations

### Authentication and account actions

| Action | Endpoint(s) | Inputs and validation | Result / errors |
|---|---|---|---|
| Continue/register/login | `POST /auth/continue`, `/auth/register`, `/auth/login` | JSON `email`, `password`; email is trimmed/lowercased, must match a basic email pattern; password must be a string of 8–128 chars. | Existing password user signs in (`200`); new user is created (`201`). Invalid input `400`; invalid credentials or OAuth-only email `401`; unexpected failure `500`. Sets access and refresh cookies and returns token fields. |
| Read current user | `GET /auth/me`, `GET /me` | Authenticated access token. | `{ user: { id, email, name, avatar, createdAt } }`; `401`, `404`, or `500`. |
| Refresh session | `POST /auth/refresh`, `POST /refresh-token` | `refreshToken` HTTP-only cookie required. | Rotates/revokes old refresh token and returns a new token pair; missing token `400`; invalid/expired/revoked/missing-user token `401`; operation failure `500`. |
| Revoke session | `POST /auth/revoke`, `POST /revoke-token` | Refresh-token cookie, or JSON `refreshToken` if no cookie. | Revokes matching token, clears auth cookies; missing token `400`, failure `500`. |
| Logout | `POST /auth/logout` | Optional refresh-token cookie or JSON `refreshToken`. | Attempts revocation, always clears cookies and returns `200` with a message. Revocation errors are logged but do not change the success response. |
| Google OAuth | `GET /auth/google`, `/auth/google/callback` | Provider callback `code`; server requires Google OAuth configuration. | Redirects to Google, then links/creates a user, sets cookies, and redirects to the frontend. Missing code `400`; missing config or sign-in failure `500`. |
| GitHub OAuth | `GET /auth/github`, `/auth/github/callback` | Provider callback `code`; server requires GitHub OAuth configuration. | Same flow as Google. Missing code `400`; missing config or sign-in failure `500`. |

### Note actions

All note endpoints require authentication and operate only on the current user’s notes.

| Action | Endpoint | Inputs and validation | Result / errors |
|---|---|---|---|
| Create | `POST /notes` | JSON `title`, `category` required/truthy; optional `content`, defaulting to empty string when falsy. | Created note, `201`; missing required fields `400`; unauthenticated `401`. |
| List/filter | `GET /notes` | Optional `category` (`all` disables category filtering), `search` (case-insensitive substring of title/content), `sort`, and `id`. | Array when unpaginated, ordered with pinned notes first, then `createdAt` descending and `id` descending. `sort` does not change the order. `id` returns one owned note; invalid numeric ID `400`, missing note `404`. |
| Offset paginate | `GET /notes?page=&limit=` | Supplying either enables pagination. `page` is a positive integer, default `1`; `limit` is a positive integer, default `10`, maximum `50`. | `{ items, total, page, limit, totalPages }`; invalid values/repeated non-string query values `400`. Empty pages return `items: []`. Ordering is pinned first, then newest by `createdAt`, then `id`; `sort` does not alter it. |
| Cursor paginate | `GET /notes/feed` | Optional `limit` 1–50, default `10`; optional base64url cursor containing an ISO `createdAt` and positive integer `id`. | `{ items, nextCursor }`; `nextCursor` is `null` at the end. Invalid limit/cursor `400`. |
| Read one | `GET /notes/:id` | Numeric path ID. | Owned note `200`; missing note `404`; unauthenticated `401`. |
| Edit | `PATCH /notes/:id` or `PATCH /notes?id=` | Numeric ID; path ID takes precedence over query ID. Body fields `title`, `content`, `category` are passed through as supplied; no additional field/content validation is implemented. | Updated note `200`; missing/non-numeric ID `400`; not owned/not found `404`; unauthenticated `401`. |
| Delete | `DELETE /notes/:id` or `DELETE /notes?id=` | Numeric ID; path ID takes precedence. | `{ success: true }` with `200`; invalid ID `400`; not owned/not found `404`; unauthenticated `401`. |
| Toggle pin | `PATCH /notes/:id/pin` | Numeric path ID; owned note required. | Updated note `200`; not found `404`; pinning a fourth note `409`; unauthenticated `401`. |

## 3. Auth and permissions

- Public endpoints: `/`, `/health`, credential auth endpoints, OAuth start/callback endpoints, refresh, revoke, and logout. OAuth start endpoints can fail with `500` if provider configuration is absent.
- Authenticated endpoints: `/auth/me`, `/me`, and every `/notes` route. No role system is implemented; authorization is ownership-based via `userId`.
- Sessions use JWT access tokens. `requireAuth` accepts the `accessToken` or `token` HTTP-only cookie, or `Authorization: Bearer <token>`; it verifies the JWT and confirms the user still exists.
- Refresh JWTs are stored in `RefreshToken`, checked for revocation and expiry, rotated on refresh, and sent in an HTTP-only `refreshToken` cookie. Auth cookies are secure/SameSite=None in production and SameSite=Lax otherwise.
- User deletion cascades to notes, linked OAuth accounts, and refresh-token records at the database relation level.

## 4. Edge states and API responses

### Empty and loading states

- Empty note lists are returned as `[]` for unpaginated listing, `{ items: [], ... }` for an empty offset page, and `{ items: [], nextCursor: null }` for an exhausted cursor feed.
- There are no backend loading-state responses; loading is a client-side state while requests are in flight.
- Successful logout is returned even when there is no token or refresh-token revocation fails.

### Common errors

Errors are generally JSON objects with an `error` string. Observed statuses include:

- `400`: invalid/missing auth input, OAuth code, note ID, pagination, or cursor.
- `401`: missing/invalid/expired session, invalid credentials, revoked/expired refresh token, or missing user.
- `404`: note or current user not found.
- `409`: more than three notes would be pinned.
- `500`: server auth not configured, OAuth/configuration failure, database/auth operation failure, or unhandled server error (`Internal server error`).

