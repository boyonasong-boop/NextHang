# NextHang — replit.md

## Overview

"NextHang" is a social hangout coordination app built with React Native (Expo). It helps friend groups ("crews") organize and RSVP to hangouts (drinks, dinner, brunch, coffee, wine, etc.). Users can create crews, schedule hangouts, respond to them (confirm/move/skip), propose reschedule options, and vote on alternatives. Tagline: "Your hangout, made easy."

The app runs as an Expo mobile app with an Express.js backend and PostgreSQL database. All data is stored in the shared PostgreSQL database so all crew members see the same data across devices.

---

## User Preferences

Preferred communication style: Simple, everyday language.

---

## System Architecture

### Frontend (React Native / Expo)

- **Framework**: Expo SDK ~54 with Expo Router v6 for file-based navigation
- **Deep link scheme**: `nexthang://` (defined in app.json)
- **Navigation structure**:
  - `app/(auth)/` — Login/Register screens (modal presentation)
  - `app/(tabs)/` — Main tab views: Home, Crews, Calendar, Find Spots, Profile
  - `app/crew/[id].tsx` — Crew detail screen (dynamic route)
  - `app/hangout/[id].tsx` — Hangout detail screen with share, reactions, calendar sync, "Are we still on?" voting
  - `app/respond/[id].tsx` — RSVP/response screen with optional comment (supports `?action=confirm|move|skip` deep link param)
  - `app/reschedule/[id].tsx` — Reschedule proposal screen
  - `app/new-crew.tsx`, `app/new-hangout.tsx` — Creation flows
  - `app/suggest-hangout.tsx` — Suggest a Hangout collaborative planning flow (formSheet)
  - `app/+native-intent.tsx` — Deep link routing (allows /respond/ and /hangout/ paths)
- **State management**:
  - `AuthContext` — handles login, register, logout, user persistence via API calls to Express backend; session cached in AsyncStorage for offline access
  - `DataContext` — handles crews, hangouts, responses, reschedule options, status votes, reactions, saved places via REST API calls; also schedules push notifications (day-before + post-event)
  - All data mutations go through the Express API to PostgreSQL
  - TanStack React Query (`QueryClient`) configured in `lib/query-client.ts` with `apiRequest` helper for API calls
- **UI**:
  - Light/white theme with white background (`#FFFFFF`), light surface (`#F7F7FA`)
  - Accent color: coral (`#FF5C38`)
  - Animations via `react-native-reanimated`
  - Haptic feedback via `expo-haptics`
  - Blur effects via `expo-blur`; iOS Liquid Glass tabs via `expo-glass-effect`
  - Inter font family via `@expo-google-fonts/inter`
  - Icons via `@expo/vector-icons` (Ionicons) — no emojis in UI except where user explicitly requested
  - Linear gradients via `expo-linear-gradient`

### Key Features

- **Shared database**: All crews, hangouts, responses, and other data stored in PostgreSQL — all crew members see the same data across devices
- **Profile editing**: Edit name, phone number, zip code, and profile photo (via expo-image-picker with permissions)
- **Phone as primary contact**: Phone number displayed prominently under name on profile; email shown below
- **Zip code for nearby places**: Collected at registration and editable on profile; passed to AI suggestion endpoint for location-aware recommendations
- **Crew members**: Name, email, and optional phone number
- **"Are we still on?" check-in**: Delivered as a push notification the day before a hangout (no in-app voting UI)
- **Like/dislike reactions**: Thumbs up/down on hangout plans; toggle-based (re-tap to remove), stored as `hangout_reactions` table
- **Comments on responses**: Optional comment when RSVPing (confirm/move/skip); displayed in "Who's in" section
- **Push notifications**: Day-before "Are we still on?" at 9am + day-after "Want to plan the next one?" at 11am; rescheduled on hangout updates
- **AI place suggestions**: "Not sure where to go?" section in new-hangout uses `/api/ai/suggest-place` endpoint (OpenAI via Replit AI Integrations)
- **Profile metrics**: "Your Metrics" section on profile showing Top Hangout Buddy, Hangout Streak, and "Miss Them?" crew card
- **Friend check-in reminders**: Home screen shows overdue crew cards
- **Unconfirmed hangouts**: "Needs your RSVP" section on home screen
- **Calendar view**: Monthly calendar tab showing hangout dots per day
- **Calendar sync**: "Add to Calendar" button on hangout detail using expo-calendar
- **AI spot search**: "Search for spots" on Find Spots screen with city/neighborhood input and AI search
- **Plan Here**: Button on place cards links to new-hangout with location pre-filled
- **Place saving**: Bookmark places to saved list with tried/liked toggles
- **Share hangout**: Rich share text with deep links for RSVP actions
- **Suggest a Hangout**: Collaborative planning flow with place/date nominations and voting
- **Bill Splitting**: Post-hangout bill splitting with receipt photo scanning via GPT-4o-mini vision
- **Crew invitations**: When adding members to a crew (by email or phone), an in-app invitation is sent; invitees see pending invitations on home screen and can accept/decline to join the crew; phone matching normalizes digits for comparison
- **Pending member status**: Tap pending members on hangout detail to set their RSVP (confirm/move/skip)
- **Safety options**: Report User and Block User (via email) on profile
- **Delete Account**: Full account deletion with all data removal
- **Privacy Policy**: Served at `/policy` route, linked from profile footer

### Backend (Express.js)

- **Framework**: Express v5 (`server/index.ts`)
- **Database**: PostgreSQL via `pg` pool (`server/db.ts`)
- **Schema**: `server/schema.ts` — creates all tables on startup with `CREATE TABLE IF NOT EXISTS`
- **API Routes** (`server/routes.ts`):
  - `POST /api/auth/register` — Register new user
  - `POST /api/auth/login` — Login
  - `DELETE /api/auth/account/:userId` — Delete account
  - `PUT /api/users/:id` — Update user profile
  - `GET/POST/PUT/DELETE /api/crews` — Full crew CRUD
  - `GET/POST/PUT/DELETE /api/hangouts` — Full hangout CRUD
  - `GET/POST /api/responses` — Hangout RSVP responses (upsert by userId + hangoutId)
  - `POST /api/reactions` — Toggle hangout reactions
  - `POST /api/status-votes` — Status vote upsert
  - `GET/POST /api/reschedule` — Reschedule options
  - `PUT /api/reschedule/:id/vote` — Vote on reschedule option
  - `PUT /api/reschedule/:id/accept` — Accept reschedule option
  - `GET/POST /api/nominations/places` — Place nominations
  - `PUT /api/nominations/places/:id/vote` — Vote on place
  - `GET/POST /api/nominations/dates` — Date nominations
  - `PUT /api/nominations/dates/:id/vote` — Vote on date
  - `GET/POST/PUT/DELETE /api/saved-places` — Saved places
  - `GET/POST/PUT /api/bill-splits` — Bill splits
  - `GET /api/invitations?email=X` — Get pending invitations for an email
  - `POST /api/invitations` — Send crew invitation
  - `PUT /api/invitations/:id/accept` — Accept invitation (adds user as crew member)
  - `PUT /api/invitations/:id/decline` — Decline invitation
  - `POST /api/ai/suggest-place` — AI place suggestions (OpenAI gpt-4o-mini)
  - `POST /api/ai/scan-receipt` — Receipt scanning (GPT-4o-mini vision)
- **CORS**: Configured for Replit dev/deployment domains and localhost
- **Build**: `esbuild` bundles server for production into `server_dist/`

### Database (PostgreSQL)

Tables (all use TEXT primary keys except auto-increment IDs):
- `users` — id, name, email (UNIQUE), phone, zip_code, password, photo_uri, created_at
- `crews` — id, name, color_index, owner_id, frequency, created_at, last_hangout_date
- `crew_members` — id (SERIAL), crew_id (FK), user_id, name, email, phone
- `hangouts` — id, crew_id (FK), date (nullable TIMESTAMPTZ), location, type, status, mode, initiator_name, created_at, created_by
- `hangout_reactions` — id (SERIAL), hangout_id (FK), user_id, type (UNIQUE constraint)
- `hangout_status_votes` — id (SERIAL), hangout_id (FK), user_id, vote (UNIQUE constraint)
- `hangout_responses` — id, hangout_id (FK), user_id, user_name, response, comment, suggested_times, created_at (UNIQUE on hangout_id + user_id)
- `reschedule_options` — id, hangout_id (FK), suggested_time, proposed_by, proposed_by_name, voter_ids[]
- `place_nominations` — id, hangout_id (FK), place, nominated_by, nominated_by_name, voter_ids[]
- `date_nominations` — id, hangout_id (FK), date, nominated_by, nominated_by_name, voter_ids[]
- `saved_places` — id, user_id, place_id, name, address, type, yelp_url, opentable_url, tried, liked, saved_at
- `bill_splits` — id, hangout_id (FK, UNIQUE), type, receipt_uri, items (JSONB), tip_amount, tip_percent, subtotal, total_with_tip, member_totals (JSONB), created_by, created_at
- `invitations` — id, crew_id (FK), crew_name, invited_by, invited_by_name, invitee_email (nullable), invitee_phone (nullable), invitee_user_id, status ('pending'|'accepted'|'declined'), created_at

### Data Flow

- Frontend contexts (AuthContext, DataContext) make REST API calls to the Express backend
- Backend reads/writes to PostgreSQL
- Session is cached in AsyncStorage on the device (user session only)
- All crew/hangout/response data is shared across all users via the database

### Authentication

- Server-side: passwords stored in plain text (prototype-level auth). User lookup by email on login.
- Session cached in AsyncStorage for persistence across app restarts.
- Auth state managed by `AuthContext`; navigation guards redirect unauthenticated users to `/(auth)`.

### Static Data

- `constants/places.ts` contains hardcoded place suggestions organized by `HangoutType`

---

## Types

Key types in `types/index.ts`:
- `User` — id, name, email, phone?, zipCode?, password, photoUri?, createdAt
- `CrewMember` — id, name, email, phone?
- `Crew` — id, name, colorIndex, ownerId, members[], frequency, createdAt, lastHangoutDate?
- `Hangout` — id, crewId, date, location, type, status, mode? ('planned'|'suggested'), initiatorName?, createdBy, statusVotes?, reactions?
- `PlaceNomination` — id, hangoutId, place, nominatedBy, nominatedByName, voterIds[]
- `DateNomination` — id, hangoutId, date, nominatedBy, nominatedByName, voterIds[]
- `BillItem` — id, name, price, assignedTo[] (member IDs)
- `MemberTotal` — memberId, memberName, itemsTotal, tipShare, total
- `BillSplit` — id, hangoutId, type ('even'|'itemized'), receiptUri?, items[], tipAmount, tipPercent?, subtotal, totalWithTip, memberTotals[], createdBy, createdAt
- `HangoutReaction` — userId, userName, type ('like'|'dislike'), createdAt
- `HangoutResponse` — id, hangoutId, userId, userName, response, comment?, suggestedTimes?, createdAt
- `RescheduleOption` — id, hangoutId, suggestedTime, proposedBy, proposedByName, voterIds[]
- `Place` — id, name, address, vibe, rating, type, yelpUrl?, opentableUrl?
- `SavedPlace` — id, placeId, name, address, type, yelpUrl?, opentableUrl?, tried, liked, savedAt

---

## External Dependencies

| Dependency | Purpose |
|---|---|
| **PostgreSQL** | Primary shared database (via `DATABASE_URL` env var) |
| **pg** | PostgreSQL client for Node.js |
| **Expo Router** | File-based navigation for React Native |
| **TanStack React Query** | API request helpers |
| **AsyncStorage** | Local session cache only |
| **react-native-reanimated** | Smooth animations |
| **expo-haptics** | Haptic feedback |
| **expo-blur / expo-glass-effect** | Visual blur and iOS Liquid Glass effects |
| **expo-linear-gradient** | Gradient backgrounds |
| **expo-image-picker** | Profile photo picking |
| **expo-calendar** | Device calendar sync |
| **expo-notifications** | Push notification scheduling |
| **react-native-keyboard-controller** | Keyboard-aware scroll views |
| **react-native-safe-area-context** | Safe area insets |
| **@expo-google-fonts/inter** | Inter typeface |
| **esbuild** | Server bundling for production |

### Environment Variables Required

- `DATABASE_URL` — PostgreSQL connection string
- `EXPO_PUBLIC_DOMAIN` — Deployed domain for API base URLs in the mobile client
- `REPLIT_DEV_DOMAIN` / `REPLIT_DOMAINS` — Replit-specific domains for CORS
- `AI_INTEGRATIONS_OPENAI_API_KEY` / `AI_INTEGRATIONS_OPENAI_BASE_URL` — OpenAI via Replit AI Integrations (auto-configured)
