## 📚 Personal Read-Later & RSS Aggregator
A high-performance, self-hosted content aggregator built with Go (Fiber) and Next.js. This application allows users to centralize their technical reading from various RSS feeds (Medium, Dev.to, Hashnode) into a single, clean dashboard.  

## 🚀 Tech Stack
**Backend (The Engine)**
- **Go (Golang):** Chosen for its superior concurrency and performance.
- **Go Fiber:** An Express-inspired web framework for high-performance APIs.
- **GORM:** An ORM for developer-friendly database interactions.
- **GoFeed:** Robust RSS/Atom feed parsing.
- **Air:** Hot-reloading for a seamless development experience.
  
**Frontend (The UI)**
- **Next.js 15 (App Router):** Leveraging Server Actions and React 19 features.
- **Tailwind CSS:** For a modern, responsive, and minimal design.
- **TanStack Query (React Query):** For efficient data fetching and caching.

**Infrastructure**
- **Supabase (PostgreSQL):** Cloud-native database with connection pooling.
- **Docker:** Containerized environment for consistent deployment.

## 🛠️ Key Features
- **Automated Fetching:** Background workers in Go to periodically update feeds.
- **Connection Pooling:** Optimized database connections via Supabase Pooler (Port 6543) for IPv4 compatibility.
- **Minimalist Reader:** A distraction-free UI to focus on content.
- **Concurrency Handling:** Uses Go Routines to fetch multiple feeds simultaneously without blocking the API.

## 📂 Project Structure
.  
├── backend/            # Go Fiber API & Background Workers  
│   ├── cmd/            # Application entry point  
│   ├── internal/       # Business logic (Models, Handlers, Repository)  
│   └── .env            # Environment variables (Database URL)  
├── frontend/           # Next.js Web Application  
│   └── src/app         # App Router pages and components  
└── docker-compose.yml  # Orchestration for local development  

## ⚡ Getting Started

**Prerequisites**
- Go 1.22+
- Node.js 20+
- A Supabase Project (PostgreSQL)  

**1. Clone the Repository**  
```
git clone https://github.com/Meaww2/personal-read-later.git
cd personal-read-later
```

**2. Backend Setup (Go Fiber)**  
Open a new terminal and navigate to the `backend` directory:
```
cd backend

# Install dependencies
go mod tidy

# Create environment file
touch .env
echo "DB_URL=postgresql://postgres.[ID]:[PASS]@aws-0-ap-southeast-1.pooler.supabase.com:6543/postgres?sslmode=require" > .env

# Run with Hot-Reload (Air)
air
```

**3. Frontend Setup (Next.js)**  
Open another terminal and navigate to the `frontend` directory:  
```
cd frontend

# Install dependencies
npm install

# Run the development server
npm run dev
```

**4. Verification**
- Backend: Visit http://localhost:8080/health (Should see "Backend is running!")
- Frontend: Visit http://localhost:3000 (Your dashboard should be visible)

## 📝 Future Roadmap
- [ ] Implement a Readability Mode to extract clean text from articles.
- [ ] Add AI-powered Tagging to categorize articles automatically.
- [ ] Push Notifications for "Must-Read" authors.
