# Lagos LUC: Land Use Charge and property profiling website

Lagos LUC is the staff website for the Lagos State Land Use Charge (LUC), the yearly charge on land and buildings. Revenue staff use it to register properties, map them, group them into zones with their own charge rates, verify property records, manage staff accounts, and follow payments and compliance. It is a website (Next.js) for admins and agents; all data comes from the [land-use-api](https://github.com/iscedcs/land-use-api) backend.

## Part of Zentra for State

Lagos LUC is the land use charge module of the package. It talks to **land-use-api** only: its server actions call that API through the `BACKEND_URL` setting (default `https://land-use-api.onrender.com`), using the access token from the signed-in user's session. It is **not connected to Zentra yet**, so LUC bills and payments are not sent to the state's central revenue system.

## What it does

Live against land-use-api:

- **Sign-in** (`/login`): email and password through land-use-api, with forgot-password and email verification pages (`/forgot-password`, `/verify`). Every admin page requires a signed-in user.
- **Users** (`/users`, `/users/[id]`): list staff, create admins and superadmins, view and edit users, list blacklisted admins and agents, set a user's password.
- **Profile** (`/profile`): view and edit your own profile and change your password.
- **Zones** (`/zones`): create, search, edit and delete zones with residential, commercial and industrial rates, a tax rate and zone stats, shown on a Google map.
- **Properties** (`/properties`, `/properties/[id]`): list, view, edit, delete and soft-delete properties; view a property's location on a map and preview its certificate.
- **Register property** (`/register-property`): multi-section form to register a property (identification, location on a map, and more) and produce a property certificate with a QR code (PDF via jsPDF and html2canvas).

Screens that currently use sample data (not yet wired to the API):

- **Dashboard** (`/dashboard`): revenue, registrations, compliance by zone, recent activity and a map.
- **Analytics** (`/analytics`): compliance rate, registration trend, property types and values, with export.
- **Map view** (`/map-view`): all properties on a map with a side panel.
- **Payments** (`/payments`): payment table, summary cards, trends and revenue by zone.
- **Tax management** (`/tax-management`), **audit and compliance** (`/audit-compliance`), **notification centre** (`/notification-center`), **system configuration** (`/system-config`: general, valuation, database).
- **Property verification, disputes and bulk operations** (`/properties/verification`, `/properties/disputes`, `/properties/bulk-operations`, including spreadsheet import).

There is also a public home page (`/`) titled "Lagos State Property Profiling System".

## Stack

- **Framework**: Next.js 15.2 (App Router), React 19, TypeScript 5
- **Auth**: Auth.js (NextAuth 5 beta) with a credentials provider; the land-use-api access token is kept in the session
- **API client**: axios (`axios-client.ts`) and server actions in `actions/`
- **UI**: Tailwind CSS v4, shadcn/ui on Radix UI, Lucide icons, Sonner
- **Forms**: react-hook-form with zod
- **Maps**: Google Maps (`@vis.gl/react-google-maps`); Leaflet and react-leaflet are also installed
- **Tables and charts**: TanStack Table, Recharts
- **Documents**: jsPDF, html2canvas, react-qr-code, xlsx
- **Database**: none of its own
- **Package manager**: pnpm (`pnpm-lock.yaml`)

## Run locally

### Prerequisites

- Node.js 18.18 or later
- pnpm
- A running [land-use-api](https://github.com/iscedcs/land-use-api), or access to a deployed one
- A Google Maps API key for the map screens

### Steps

There is no `.env.example` in this repo. Create `.env.local` yourself:

```bash
pnpm install

cat > .env.local <<'EOF'
BACKEND_URL=http://localhost:<land-use-api-port>
AUTH_SECRET=<your-value>
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=<your-value>
EOF

pnpm dev
```

The dev server runs on [http://localhost:4532](http://localhost:4532).

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the development server on port 4532 |
| `pnpm build` | Build for production |
| `pnpm start` | Start the production server (port 3000 unless `PORT` is set) |
| `pnpm lint` | Run Next.js lint |

## Run with Docker

The whole state package can also run together in Docker. See the package Docker setup in the [zentra repo](https://github.com/iscedcs/zentra) (being added).

## Environment variables

| Name | Required? | What it's for |
| --- | --- | --- |
| `BACKEND_URL` | Yes (outside a quick demo) | Address of land-use-api, without `/api`. Read on the server only. Defaults to `https://land-use-api.onrender.com` |
| `AUTH_SECRET` | Yes in production | Encrypts the Auth.js session. Read by Auth.js itself, not by the app code |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Yes, for maps | Google Maps key used in the browser. Restrict it to your domains |
| `NODE_ENV` | No | Set by Next.js; turns on secure cookies in production |

When you host it yourself (outside Vercel), Auth.js may also need `AUTH_TRUST_HOST=true` or `AUTH_URL`.

## Project structure

```
lagos-luc/
├── app/
│   ├── (root)/           # Public home page
│   ├── (auth)/           # login, forgot-password, verify
│   ├── (admin)/          # Signed-in pages: dashboard, users, zones, properties,
│   │                     # register-property, payments, analytics, map-view,
│   │                     # tax-management, audit-compliance, notification-center,
│   │                     # system-config, profile
│   └── api/auth/[...nextauth]/  # Auth.js route
├── actions/              # Server actions that call land-use-api (auth, users, zone, properties)
├── components/           # Layout, profile and shadcn ui/ components
├── hooks/
├── lib/const.ts          # BACKEND_URL and the land-use-api route list
├── auth.ts               # Auth.js configuration
├── axios-client.ts       # axios client with the session token
├── middleware.ts         # Auth.js middleware
├── docs/                 # Integration notes
└── public/               # Lagos and LIRS logos, images
```

## Deployment

Not recorded in this repo (no `vercel.json` or other deploy config). A Vercel bot opened the React Server Components security fix (PR #1), which suggests a Vercel project is linked to this repo.

## Further docs

- [Zone integration](docs/zone-integration.md): zone API endpoints and how the zone screens use them. The base URL it gives is an older test host; use `BACKEND_URL` instead.
