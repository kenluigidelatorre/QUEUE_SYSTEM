# IDS Colleges — Student Services Queue (Frontend-Only)

A clean, standalone frontend-only school queue management user interface built for **Infotech Development System (IDS) Colleges Inc.** All UI layouts, branding, logos, forms, tables, navigation, and automatic Web Speech API voice announcements are structured for backend API and separate database integration.

---

## Technologies Used

- **HTML5** — Semantic multi-page structure (`index.html` + `pages/`)
- **CSS3** — Custom design tokens, grid/ticket notch styling, responsive breakpoints, and 80mm thermal ticket print media rules
- **JavaScript (ES6+)** — Modular API client (`fetch`), service layer, Web Speech API voice announcements (`window.speechSynthesis`), and client-side validation
- **Bootstrap 5 (v5.3.3)** — Responsive grid system, collapsible mobile navigation, tables, modals, and toast notifications
- **Bootstrap Icons (v1.11.3)** — UI iconography + custom SVG icon sprite (`assets/icons/queue-icons.svg`)
- **Manrope Font** — Display and body typography (`assets/fonts/manrope.css`)

---

## Supported Departments & Voice Destinations

- **Registrar** → *"Now serving number [Queue Number], [Customer Name]. Please proceed to the Registrar Office."*
- **Cashier** → *"Now serving number [Queue Number], [Customer Name]. Please proceed to the Cashier Counter."*

---

## Project Folder Structure

```text
frontend-project/
│
├── index.html                      # Home / Welcome page with service summary card
│
├── pages/
│   ├── student-queue.html          # Student ticket request form & printable digital ticket
│   ├── staff-login.html            # Staff portal login form
│   ├── staff-dashboard.html        # Office dashboard (KPIs, Call Next, Voice Controls, Queue table)
│   └── public-display.html         # Dark-mode public monitor showing Now Serving & Next in Line
│
├── assets/
│   ├── images/
│   │   ├── ids-colleges-logo.png   # Official IDS Colleges circular seal
│   │   └── favicon.png             # Site favicon
│   ├── icons/
│   │   └── queue-icons.svg         # Reusable SVG icon definitions
│   └── fonts/
│       └── manrope.css             # Manrope Google Font import
│
├── css/
│   ├── style.css                   # Theme color tokens, typography, hero grid, print rules
│   ├── components.css              # Navbar, cards, ticket notches, tables, voice & monitor UI
│   └── responsive.css              # Tablet and mobile responsive media queries
│
├── js/
│   ├── api/
│   │   └── api.js                  # Configurable fetch() wrapper (GET, POST, PUT, DELETE)
│   ├── services/
│   │   ├── queueService.js         # Queue & Call Next API service methods
│   │   └── authService.js          # Staff authentication API service methods
│   ├── voiceAnnouncement.js        # Web Speech API automatic voice announcement controller
│   ├── main.js                     # Office UI metadata, formatting, loading & toast helpers
│   ├── navigation.js               # Active nav link highlighting & mobile collapse
│   ├── validation.js               # Client-side field validation
│   └── interactions.js             # Page initializers, queue controls, empty/loading/error states
│
└── README.md                       # Project documentation
```

---

## Connecting Your Backend API & Database

1. Open `js/api/api.js`.
2. Set `API_CONFIG.baseUrl` to your backend server base URL.
3. Configure the endpoint paths inside `API_CONFIG.endpoints`:
   - `queueSummary`: GET endpoint for office summary cards
   - `tickets`: GET / POST endpoint for listing and creating queue tickets
   - `ticketById`: PUT / DELETE endpoint template (e.g. `'/tickets/:id'`)
   - `callNext`: POST endpoint returning the next called ticket (`id`, `number`, `name`, `department`, `status`)
   - `authLogin` / `authLogout` / `authSession`: Staff authentication endpoints

Once `API_CONFIG.baseUrl` is configured, all queue data comes strictly from your backend API and database.
