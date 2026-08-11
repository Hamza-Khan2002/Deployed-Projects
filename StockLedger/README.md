# StockLedger

StockLedger is a full-stack stock portfolio and market tracking application built with ASP.NET Core Web API on the backend and React + Vite on the frontend. It allows users to register and sign in, browse stock listings, manage a personal portfolio, and leave comments on stock pages.

The project combines a secure JWT-based authentication flow with real stock data from FinancialModelingPrep (FMP), giving users a simple but modern trading dashboard experience.

## Overview

- Backend: ASP.NET Core 10 Web API
- Frontend: React 18 + Vite
- Database: SQL Server via Entity Framework Core
- Authentication: ASP.NET Core Identity + JWT
- External API: FinancialModelingPrep (FMP)
- UI styling: Tailwind CSS

## Features

### User Experience
- User registration and login
- Protected routes for authenticated users
- Personalized portfolio experience
- Stock search and listing views
- Stock detail pages with key financial indicators
- Commenting on stocks
- Dark trading dashboard styling

### Backend Capabilities
- JWT-based authentication and authorization
- Identity-managed user accounts
- CRUD operations for stock records
- Portfolio management per user
- Comment management APIs
- Swagger integration for API testing
- SQL Server support with EF Core migration setup

## Tech Stack

### Backend
- ASP.NET Core Web API
- .NET 10
- Entity Framework Core
- ASP.NET Core Identity
- JWT Bearer Authentication
- AutoMapper
- Swagger / OpenAPI

### Frontend
- React
- Vite
- React Router
- Axios
- Tailwind CSS

## Project Structure

```text
StockLedger/
├── FinanceProject/                  # ASP.NET Core backend
│   ├── Controllers/                # API endpoints
│   ├── Data/                       # DbContext
│   ├── DTO/                        # Request/response models
│   ├── Extensions/                 # Claims / auth helpers
│   ├── Helper/                     # Query objects
│   ├── Interfaces/                 # Repository/service contracts
│   ├── Mapper/                     # AutoMapper profiles
│   ├── Migrations/                 # EF Core migrations
│   ├── Models/                     # Domain models
│   ├── Repositories/               # Data access layer
│   ├── Services/                   # Business logic / external services
│   ├── appsettings.json            # App config
│   ├── appsettings.Example.json    # Example config template
│   ├── FinanceProject.csproj       # .NET project file
│   ├── Program.cs                  # App startup and DI config
│   └── README.md                   # Backend documentation
│
├── finance-frontend/               # React frontend
│   ├── src/                        # App source code
│   ├── package.json                # Dependencies and scripts
│   ├── vite.config.js              # Vite config
│   ├── tailwind.config.js          # Tailwind config
│   ├── postcss.config.js           # PostCSS config
│   ├── index.html                  # App entry
│   ├── vercel.json                 # Vercel config
│   └── README.md                   # Frontend docs
│
└── README.md                       # Root project documentation
```

## Prerequisites

Before running the project, make sure the following are installed:

- .NET 10 SDK
- SQL Server instance
- Node.js 18+ and npm
- Optional: dotnet-ef CLI for migrations

## Configuration

### 1) Backend Setup

Open the backend project and configure the app settings:

```bash
cd FinanceProject
```

Copy the example file if needed:

```bash
copy appsettings.Example.json appsettings.json
```

Then update values in `appsettings.json`:

- `ConnectionStrings:DefaultConnection` → your SQL Server database connection string
- `JWT:Issuer` → your issuer URL
- `JWT:Audience` → your audience URL
- `JWT:SigningKey` → a strong secret key
- `FMP_API_KEY` → your FinancialModelingPrep API key

Example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER; Database=YOUR_DB; User Id=YOUR_USER; Password=YOUR_PASSWORD; Encrypt=False; MultipleActiveResultSets=True"
  },
  "JWT": {
    "Issuer": "",
    "Audience": "",
    "SigningKey": "YOUR_STRONG_SECRET_KEY"
  },
  "FMP_API_KEY": "YOUR_FMP_KEY"
}
```

### 2) Frontend Setup

In the frontend folder, install packages:

```bash
cd finance-frontend
npm install
```

Create a `.env` file if you want to override the API base URL:

```env
VITE_API_URL=
```

If you are using the deployed backend, the default value is:

```env
VITE_API_URL=
```

## Running the Project

### Backend

From the `FinanceProject` folder:

```bash
cd FinanceProject
dotnet restore
dotnet ef database update
dotnet run
```

Then open Swagger in the browser:

```text
https://localhost:<port>/swagger
```

### Frontend

From the `finance-frontend` folder:

```bash
cd finance-frontend
npm run dev
```

The app will usually run at:

```text

```

## Main API Endpoints

### Authentication
- `POST /api/account/register`
- `POST /api/account/login`

### Stocks
- `GET /api/stock`
- `GET /api/stock/{id}`
- `POST /api/stock`
- `PUT /api/stock/{id}`
- `DELETE /api/stock/{id}`

### Portfolio
- `GET /api/portfolio`
- `POST /api/portfolio/{symbol}`
- `DELETE /api/portfolio?companyName=`

### Comments
- `GET /api/comment`
- `GET /api/comment/{id}`
- `POST /api/comment/{symbol}`
- `PUT /api/comment/{id}`
- `DELETE /api/comment/{id}`

## Authentication Flow

- User signs up or logs in via the React frontend
- Backend validates credentials with ASP.NET Core Identity
- JWT token is returned to the client
- Frontend stores the token and sends it in the `Authorization` header
- Protected endpoints require a valid bearer token

## Default Deployment Notes

This project is configured to work with:

- A remote deployed backend: `http://managefinance.runasp.net/api`
- Local backend for debugging: `https://localhost:<port>/api`

For local HTTPS development, you may need to accept the self-signed certificate once in the browser before API requests work smoothly.

## Development Notes

- Swagger is enabled for API testing.
- CORS is configured to allow requests from the frontend.
- The frontend automatically redirects to login when a request returns `401 Unauthorized`.
- The app currently uses a dark trading-style theme with a professional finance dashboard look.

## Suggested Next Improvements

- Add role-based admin features
- Add stock chart analytics
- Add pagination and filtering refinement
- Add portfolio analytics and profit/loss tracking
- Add more robust tests for backend and frontend
- Add Docker support for easy local deployment

## License

This project is currently for educational and portfolio/demo use unless otherwise specified by the owner.

## Summary

StockLedger is a modern full-stack stock management application that brings together secure authentication, database-backed portfolio tracking, external stock data integration, and a polished React UI in a single working solution.

---

If you want, I can also create a more premium version of this README with:

1. project badges,
2. screenshot sections,
3. API example requests,
4. a Hindi/English bilingual version,
5. or a deployment-ready README for GitHub.

## Deployed Link

https://stockledger-pi.vercel.app/