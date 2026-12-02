<h1 align="center">SHG Inventory Management System</h1>
<p align="center"><strong>QR Inventory Mate</strong> · Inventory, counter billing and store administration</p>
<p align="center"><img alt="React 18.3.1" src="https://img.shields.io/badge/React-18.3.1-24547d"> <img alt="TypeScript 5.6.3" src="https://img.shields.io/badge/TypeScript-5.6.3-24547d"> <img alt="Express 4.21.2" src="https://img.shields.io/badge/Express-4.21.2-226b63"> <img alt="Mongoose 8.12.1" src="https://img.shields.io/badge/Mongoose-8.12.1-634988"></p>
<p align="center"><a href="https://inventory-management-system-dvep.vercel.app/">Open the live sign-in page</a> · <a href="#application-gallery">View the application gallery</a></p>

QR Inventory Mate connects a shop’s product catalogue to the billing counter. A cashier enters a product code, sets the quantity and generates an itemized invoice. The Express API checks stock and writes inventory changes. Administrators can review invoices and manage users from the same React application.

Kartikey Vishwakarma and a teammate developed and implemented the system during Kartikey’s Collector Office / CDO Office Ayodhya experience. It was designed for a proposed Self-Help Group (SHG) outlet at Ayodhya airport. The outlet did not begin commercial product sales.

![Dashboard overview, product navigation and recent-invoice panel above the transaction list](docs/showcase/dashboard.png)

[Architecture](#system-architecture) · [Checkout](#inventory-and-billing) · [Access control](#authentication-and-authorization) · [Data model](#database-architecture) · [API](#api-reference) · [Local setup](#local-setup) · [Deployment](#deployment) · [Limitations](#testing-reliability-and-limitations)

## System architecture

The browser calls a single API base URL. At startup, Express selects the MongoDB routes when Mongoose connects successfully. A connection failure selects a separate set of handlers backed by a JSON file on the API host. Which router starts determines both storage and some endpoint behavior.

![System architecture showing the React browser, Axios REST boundary, Express routes, JWT and bcrypt, Mongoose models and alternative file-backed router](docs/architecture/system.svg)

[Editable architecture source](docs/architecture/system.mmd) · [Server startup](backend/src/server.js) · [Frontend API client](src/services/api.ts)

## Application gallery

<table>
<tr><td width="50%"><img src="docs/showcase/billing-scanner.png" alt="Camera and manual product-code entry controls"><br><strong>Billing counter</strong><br>Look up a product by code and review the cart before checkout.</td><td width="50%"><img src="docs/showcase/invoice-details.png" alt="Item, quantity, unit price and amount columns from the invoice"><br><strong>Invoice details</strong><br>Review line items and open the browser print dialog.</td></tr>
</table>

The previews are crops or redactions of the project’s original screenshots. The two billing screenshot files contain the same image, so the gallery shows that screen once.

## Inventory and billing

| At the outlet | Implementation |
| --- | --- |
| Maintain the catalogue | Create and edit product codes, names, categories, prices and stock. Search by code, name or category. |
| Find an item | Manual entry searches the API and adds its first match. Repeated selections increment the cart quantity. The camera preview requests device permission and supplies a fixed demo code after a delay. |
| Check out | The scanner submits product database IDs, quantities and prices. The MongoDB route reads and saves each product before saving the invoice. |
| Review a receipt | The checkout screen builds a printable view. The invoice API supports pending, paid and cancelled states and records the time when marked paid. |
| Oversee operations | The dashboard displays invoice activity and product views. Administrative screens expose user and invoice lists. |

![MongoDB checkout sequence with per-line stock checks, writes, error return and final invoice save](docs/architecture/billing.svg)

[Sequence source](docs/architecture/billing.mmd) · [Checkout screen](src/pages/BarcodeScanner.tsx) · [Billing handlers](backend/src/routes/billing.js)

## Authentication and authorization

In MongoDB mode, registration creates a user with the schema’s default role, `user`. The User model hashes passwords with bcrypt before saving. Login verifies the password and issues a 24-hour JWT with a user ID and role. The browser stores the token in local storage. Axios attaches it to API requests and clears it on a 401 response.

![Authentication flow from password verification through JWT validation and route-specific admin authorization](docs/architecture/access.svg)

The API uses `admin` and `user` (cashier/staff). Admin middleware protects account management and the full invoice list. Product writes require a valid token from either role. Client-side navigation and server permissions are separate checks.

[Flow source](docs/architecture/access.mmd) · [Auth routes](backend/src/routes/auth.js) · [Admin middleware](backend/src/middleware/admin.js)

## Database architecture

The retail checkout writes an **Invoice** with embedded line items. Each item references a Product by MongoDB object ID. The product’s human-facing `productId` is a separate catalogue code. The invoice schema allows an optional customer reference. During checkout, the route assigns the signed-in user to both `customer` and `createdBy`.

**Billing** is a separate user-owned document for bills with descriptions, due dates, tax and payment details. Its embedded items have no Product reference. The two item boxes below represent embedded arrays.

![Entity relationships among users, products, retail invoices, user-owned bills and their embedded line items](docs/architecture/database.svg)

[Entity diagram source](docs/architecture/database.mmd) · [Mongoose schemas](backend/src/models)

## API reference

All paths below are relative to `/api`. **Token** means either authenticated role. **Admin** requires a valid token and an admin role. The table describes the MongoDB router.

| Method | Path | Purpose | Access |
| --- | --- | --- | --- |
| POST | `/auth/register` | Create account | Public |
| POST | `/auth/login` | Verify credentials and issue JWT | Public |
| GET | `/auth/me` | Read signed-in profile | Token |
| GET | `/auth/users` | List users | Admin |
| PUT | `/auth/users/:id` | Edit user profile or role | Admin |
| PATCH | `/auth/users/:id/status` | Request status update (see limitations) | Admin |
| DELETE | `/auth/users/:id` | Remove user | Admin |
| GET | `/products` | List products | Token |
| GET | `/products/search?q=…` | Search catalogue | Token |
| GET | `/products/:id` | Read by database ID | Token |
| POST | `/products` | Add product | Token |
| PUT / DELETE | `/products/:id` | Edit or remove product | Token |
| GET | `/billing/invoices` | Full retail invoice list | Admin |
| GET | `/billing/invoices/recent?limit=5` | Recent retail invoices | Token |
| GET | `/billing/invoices/:id` | Read retail invoice | Token |
| POST | `/billing/invoices` | Deduct stock and create invoice | Token |
| PATCH | `/billing/invoices/:id/status` | Set invoice payment status | Token |
| DELETE | `/billing/invoices/:id` | Remove invoice | Token, admin or intended ownership check¹ |
| GET / POST | `/billing` | List own bills or create a bill | Token |
| GET / PUT / DELETE | `/billing/:id` | Read, update or delete own bill | Token, scoped by user ID |

¹ The MongoDB delete handler uses ownership fields that differ from the schema and token payload. Staff deletion can fail. The local router has different authorization behavior. It provides only the list operation for generic bills.

[Auth routes](backend/src/routes/auth.js) · [Product routes](backend/src/routes/products.js) · [Invoice and bill routes](backend/src/routes/billing.js) · [Local router](backend/src/localFallback.js)

## Technology and repository structure

| Layer | Implementation | Source |
| --- | --- | --- |
| Client | React 18.3.1, TypeScript 5.6.3, Vite 5.4.10, Tailwind CSS 3.4.17 | [Pages](src/pages) · [Components](src/components) |
| Navigation and state | React Router 6.27.0, React Context | [Route tree](src/App.tsx) · [Contexts](src/contexts) |
| Transport | Axios 1.8.1, JSON over HTTP locally and HTTPS on the hosted frontend | [Services](src/services) |
| API and identity | Node.js, Express 4.21.2, jsonwebtoken 9.0.2, bcryptjs 2.4.3 | [Routes](backend/src/routes) · [Middleware](backend/src/middleware) |
| Storage | Mongoose 8.12.1, MongoDB or server-local JSON | [Models](backend/src/models) · [Startup](backend/src/server.js) |
| Documentation | Static SVGs, editable Mermaid sources and redacted application captures | [Architecture](docs/architecture) · [Showcase](docs/showcase) |

Versions are resolved in the [frontend lockfile](package-lock.json) and [backend lockfile](backend/package-lock.json).

## Local setup

Use a current Node.js LTS environment with npm. Install the frontend and backend dependencies from their respective lockfiles.

```bash
git clone https://github.com/KeyToCoding/Inventory-Management-System.git
cd Inventory-Management-System
npm ci
cd backend
npm ci
```

Create `backend/.env` for your own development environment. Start the API with `npm run dev` from `backend/`. In a second terminal, run `npm run dev` from the repository root. Open [localhost:8080](http://localhost:8080). For an isolated local account, send the public registration endpoint a name, email and password, then use those details on the sign-in page.

| Variable | Location | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | Root `.env.local` | Browser-visible API base. Local default is `http://localhost:5000/api`. Include `/api`. |
| `PORT` | `backend/.env` | API listener. Defaults to 5000. |
| `JWT_SECRET` | `backend/.env` | Set a fresh, private signing secret before starting the API. |
| `MONGODB_URI` | `backend/.env` | Connection string for a development MongoDB instance or Atlas database. Omitting it selects file-backed mode. |

Keep the file-backed mode on an isolated development machine with disposable data. It writes to `backend/data/db.json` and stores passwords in plaintext.

## Deployment

Vercel serves the frontend and rewrites client-side routes to `index.html`. Its checked-in configuration points the browser at a Render API origin. The backend chooses persistence at startup. The actual hosted database and disk retention depend on runtime configuration. The publicly accessible entry point is the sign-in screen.

![Deployment showing the browser separately contacting Vercel and the Render API, with storage behind Express](docs/architecture/deployment.svg)

[Deployment source](docs/architecture/deployment.mmd) · [Vercel configuration](vercel.json) · [Render configuration](render.yaml) · [Live application](https://inventory-management-system-dvep.vercel.app/)

## Testing, reliability and limitations

- **Build verification.** A clean installation from both lockfiles and a frontend production build succeeded. Run `npm run build` at the root. The backend declares Jest, but test discovery returned no test files. The build verifies bundling and does not exercise checkout or authorization.
- **Checkout consistency.** Product saves and the invoice save are separate writes. A later failure can leave earlier deductions in place. The route accepts client-supplied prices and amount. The receipt screen calculates a 10% tax separately, so the display total can differ from the stored amount.
- **Camera input.** The camera view demonstrates the interaction with a fixed code. Use manual entry to look up an actual catalogue item.
- **Account controls.** The MongoDB User schema omits the status field used by the admin interface. A displayed status is insufficient evidence of account suspension. Protected invoice reads and status updates have broader access than the admin list.
- **Storage and security.** The fallback has separate account rules and weaker password handling. Its local file depends on the host filesystem and provides no browser-offline synchronization. The API permits broad CORS origins. Keep secrets server-side and use isolated data for demonstrations.
- **Catalogue indexes.** The Product save hook drops collection indexes. Uniqueness and search-index behavior need review before relying on them under concurrent writes.

## Author and contributors

**Kartikey Vishwakarma** maintains this repository and developed the project with a teammate during the Ayodhya assignment. The project credit is shared. Git commit metadata alone does not establish the division of implementation work.

[GitHub](https://github.com/KeyToCoding) · [LinkedIn](https://www.linkedin.com/in/kartikey28/)

Git author email: `145832147+KeyToCoding@users.noreply.github.com`
