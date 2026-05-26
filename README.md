# 🌾 AgriDeal

> **A Modern B2B Marketplace Bridging the Gap Between Farmers and Agricultural Dealers.**

AgriDeal is a full-stack web application designed to connect local farmers and agricultural dealers seamlessly. Dealers can post grain/crop requests specifying required quantity, price, quality grade, location, and deadline. Farmers can browse all active requests, accept deals, and connect directly with dealers. Built using a high-performance **FastAPI** backend and a reactive **React + Vite** frontend, AgriDeal ensures real-time updates, secure JWT authentication, and responsive user experiences.

---

## 🚀 Key Features

### 🧑‍🌾 For Farmers
*   **Active Market View:** Browse all available deal requests posted by agricultural dealers in real time.
*   **Deal Acceptance:** Accept open deal requests in one click to commit supply.
*   **Deals History:** View and manage a dashboard of accepted deals.
*   **Farmer Directory:** Stay connected and view profiles of fellow farmers on the network.
*   **Complaint Redressal:** Submit detailed complaints/grievances to administrators directly.

### 🏢 For Dealers
*   **Deal Request Creation:** Publish granular crop demand requests detailing titles, descriptions, required quantities (with custom units), maximum price per unit, quality grade expectations, delivery deadlines, and locations.
*   **Deal Tracker:** View and track all posted deals, with detailed insights on who accepted each deal (real-time user lookup via MongoDB aggregation pipelines).

### 🛡️ For Administrators
*   **User Management:** Overview all registered farmers and dealers on the platform.
*   **Resolution Center:** View and address complaints registered by farmers.

---

## 🏗️ System Architecture

```mermaid
graph TD
    %% Client Tier
    subgraph Client [Frontend - React & Vite]
        UI[React Components]
        AxiosClient[Axios REST Client]
        UI -->|Interacts| AxiosClient
    end

    %% Gateway/Auth Tier
    subgraph Gateway [API Gateway & Auth]
        Cors[CORS Middleware]
        AuthGuard[JWT Auth Token Verifier]
    end

    %% API Tier
    subgraph Backend [Backend - FastAPI]
        Router[APIRouter /api]
        AuthRoute[/auth/*]
        FarmerRoute[/farmer/*]
        DealerRoute[/dealer/*]
        AdminRoute[/admin/*]
    end

    %% DB Tier
    subgraph Database [Database - MongoDB Atlas]
        UsersColl[(users collection)]
        DealsColl[(deals collection)]
        ComplaintsColl[(complaints collection)]
    end

    %% Flow Connections
    AxiosClient -->|HTTP Requests| Cors
    Cors --> Router
    Router --> AuthRoute
    Router --> FarmerRoute
    Router --> DealerRoute
    Router --> AdminRoute

    %% Security Gate
    FarmerRoute -.->|Requires| AuthGuard
    DealerRoute -.->|Requires| AuthGuard
    AdminRoute -.->|Requires| AuthGuard

    %% Database Operations
    AuthRoute -->|CRUD| UsersColl
    FarmerRoute -->|Read/Write| DealsColl
    FarmerRoute -->|Read/Write| UsersColl
    FarmerRoute -->|Create| ComplaintsColl
    DealerRoute -->|Create/Read| DealsColl
    AdminRoute -->|Read| UsersColl
    AdminRoute -->|Read| ComplaintsColl
```

---

## 🛠️ Technology Stack

### Backend
*   **Framework:** [FastAPI](https://fastapi.tiangolo.com/) - High-performance async web framework.
*   **Web Server:** [Uvicorn](https://www.uvicorn.org/) - Lightning-fast ASGI server.
*   **Database:** [MongoDB](https://www.mongodb.com/) (using [Motor](https://motor.readthedocs.io/) for async interactions).
*   **Security:** [Bcrypt](https://pypi.org/project/bcrypt/) & [Passlib](https://passlib.readthedocs.io/) for password hashing; [Python-Jose](https://pypi.org/project/python-jose/) for JWT generation & verification.
*   **Validation:** [Pydantic v2](https://docs.pydantic.dev/) for request/response serialization & validation.

### Frontend
*   **Build Tool:** [Vite](https://vite.dev/) - Blazing fast frontend build tool.
*   **UI Library:** [React 19](https://react.dev/) - Component-based rendering engine.
*   **Routing:** [React Router v7](https://reactrouter.com/) - Declarative routing and path navigation.
*   **HTTP Client:** [Axios](https://axios-http.com/) - Promise-based HTTP requests.

---

## 📁 Repository Structure

```text
AgriDeal/
├── client/                     # Frontend Application (React + Vite)
│   ├── public/                 # Static assets & public resources
│   ├── src/                    # Source files
│   │   ├── components/         # Reusable React UI elements
│   │   ├── pages/              # Page views (dashboards, login, registration, etc.)
│   │   │   ├── css/            # Page-specific stylesheets
│   │   │   ├── acceptedDeals.jsx
│   │   │   ├── adminCompliants.jsx
│   │   │   ├── admin_page.jsx
│   │   │   ├── complaintsFarmers.jsx
│   │   │   ├── createRequest.jsx
│   │   │   ├── dealer.jsx
│   │   │   ├── farmer.jsx
│   │   │   ├── farmersView.jsx
│   │   │   ├── login.jsx
│   │   │   ├── register.jsx
│   │   │   ├── viewDealFarmer.jsx
│   │   │   └── viewDealerDeals.jsx
│   │   ├── utils/              # Utility helpers & routing auth guards (protected.jsx)
│   │   ├── App.css             # Main styling entry point
│   │   ├── App.jsx             # React Routes config and wrapper
│   │   └── main.jsx            # DOM mounting and initiation
│   ├── index.html              # Core HTML structure
│   ├── vite.config.js          # Vite build config
│   └── package.json            # Node.js dependencies
│
├── utils/                      # Backend security & utility module
│   ├── security.py             # Password hashing & verification
│   └── token.py                # JWT creation & verification utilities
├── app.py                      # FastAPI App initialization & CORS configurations
├── db.py                       # MongoDB connection & collections instance
├── models.py                   # Pydantic schemas (User, Deals, LoginUser)
├── routes.py                   # FastAPI routing definitions (All controller endpoints)
├── requirements.txt            # Python dependencies (Standardized)
└── req.txt                     # Raw pip package outputs
```

---

## ⚙️ Getting Started

### 📦 Prerequisites
*   [Python 3.8+](https://www.python.org/downloads/)
*   [Node.js v18+](https://nodejs.org/)
*   A running [MongoDB Instance](https://www.mongodb.com/cloud/atlas) (Atlas or Local)

---

### 🔌 Step 1: Set Up Backend

1.  **Navigate to the project root:**
    ```bash
    cd AgriDeal-main
    ```

2.  **Create and activate a virtual environment:**
    *   **Windows (PowerShell):**
        ```powershell
        python -m venv venv
        .\venv\Scripts\Activate.ps1
        ```
    *   **macOS / Linux:**
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Database Connection:**
    Ensure you update the MongoDB connection string inside `db.py` to point to your cluster.
    > [!IMPORTANT]
    > For security purposes, it is highly recommended to transfer the database URI string in `db.py` to a `.env` environment variable.

5.  **Run the Uvicorn development server:**
    ```bash
    uvicorn app:app --reload --port 8000
    ```
    The API docs will be interactive and accessible at: `http://127.0.0.1:8000/docs`

---

### 💻 Step 2: Set Up Frontend

1.  **Navigate to the `client/` directory:**
    ```bash
    cd client
    ```

2.  **Install frontend packages:**
    ```bash
    npm install
    ```

3.  **Start the Vite development server:**
    ```bash
    npm run dev
    ```
    The application will launch on: `http://localhost:5173`

---

## 📑 API Endpoints Reference

All endpoints are prefixed with `/api`.

| Category | Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/auth/create` | Register a new user (farmer/dealer) | No |
| **Auth** | `POST` | `/auth/login` | Log in and obtain JWT access token | No |
| **Dealer** | `POST` | `/dealer/deals` | Publish a new deal request | Yes (Dealer) |
| **Dealer** | `GET` | `/mydeals` | Fetch deals created by logged-in dealer | Yes (Dealer) |
| **Dealer** | `GET` | `/dealer/deal/view/{deal_id}` | Aggregated view of deal acceptance | Yes (Dealer) |
| **Farmer** | `GET` | `/deals/all` | Fetch all open/unaccepted deal requests | Yes (Farmer) |
| **Farmer** | `GET` | `/farmer/deals/accepted` | Fetch deals accepted by logged-in farmer | Yes (Farmer) |
| **Farmer** | `GET` | `/farmer/deal/{deal_id}` | View details of a specific deal request | Yes (Farmer) |
| **Farmer** | `PATCH` | `/farmer/accept/{deal_id}` | Accept a deal request | Yes (Farmer) |
| **Farmer** | `GET` | `/farmer/users` | List other registered farmers | Yes (Farmer) |
| **Admin** | `GET` | `/all/users` | List all users registered (except Admins) | Yes (Admin) |
| **Admin** | `GET` | `/complaints` | Fetch list of registered complaints | Yes (Admin) |
| **Complaints** | `POST` | `/complaints` | Register a complaint | Yes (Farmer) |

---

## 🔒 Security Best Practices
1.  **Environment Variables:** Avoid hardcoding secrets. Transfer MongoDB connections and the JWT Secret Key (`"helloworld"` in `utils/token.py`) to a secure `.env` file using `python-dotenv`.
2.  **Password Safety:** Raw passwords are automatically hashed with `bcrypt` before storage. Never disable password verification.
3.  **Access Token:** Auth tokens expire quickly to safeguard against credential hijack. Check JWT validity in active API middleware guards.

---

## 🤝 Contribution & License
Contributions are welcome! Please fork this repository and submit pull requests.
Distributed under the MIT License. See standard legal formats for details.
