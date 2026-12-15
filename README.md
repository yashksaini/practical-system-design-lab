# Practical System Design Lab

**Backend Architecture · Performance Optimization · AI Integration · Cloud Deployment**

A hands-on engineering portfolio documenting how I design, build, and deploy backend systems through practical projects. Each project focuses on a specific engineering challenge—from securing REST APIs and deploying Node.js applications to processing documents with AI, optimizing external API calls with Redis, and handling background jobs with BullMQ.

This repository brings the architecture, implementation decisions, request flows, and lessons from four projects into one place. The application source code lives in separate repositories; this repository is the central documentation hub.

---

## What This Lab Covers

- **Backend architecture:** REST APIs, layered application structure, service boundaries, and data modeling.
- **Authentication and security:** JWT authentication, password hashing, request validation, and rate limiting.
- **Cloud deployment:** AWS EC2, Linux, PM2, and NGINX reverse proxy configuration.
- **Document processing and AI:** File uploads, Cloudinary, PDF text extraction, Gemini API integration, and structured AI responses.
- **Performance optimization:** Redis caching, structured cache keys, TTL, cache hit/miss handling, and fallback behavior.
- **Asynchronous processing:** Redis-backed queues, BullMQ workers, job lifecycle management, retries, and exponential backoff.

## Projects

| #   | Project                                                                           | Engineering focus                                        | Status    |
| --- | --------------------------------------------------------------------------------- | -------------------------------------------------------- | --------- |
| 01  | [URL Shortener](https://github.com/yashksaini/url-shortener)                      | Backend fundamentals, API security, and cloud deployment | Completed |
| 02  | [AI Resume Analyzer](https://github.com/yashksaini/ai-resume-analyzer)            | Document processing and AI integration                   | Completed |
| 03  | [Movie Recommendation System](https://github.com/yashksaini/ticket-booking)       | Redis caching and backend performance                    | Completed |
| 04  | [Event Ticket Booking](https://github.com/yashksaini/movie-recommendation-system) | Background jobs and asynchronous processing              | Completed |

> Project source-code links will be added to the individual project pages.

---

## 01. URL Shortener

**Focus:** Backend fundamentals, API security, and cloud deployment.

Built a URL shortening backend with authentication, validation, request protection, structured logging, and a cloud deployment setup.

**Key engineering work**

- Designed REST APIs using Node.js, Express, TypeScript, MongoDB, and Mongoose.
- Implemented JWT authentication, protected routes, and password hashing.
- Added request validation with Zod, centralized error handling, and consistent API responses.
- Implemented unique short-code generation, URL mapping, redirects, and click tracking.
- Added rate limiting and structured logging using Morgan and Winston.
- Deployed on AWS EC2, using PM2 for process management and NGINX as a reverse proxy.

**Request / deployment flow**

```text
Browser
   |
   v
 NGINX
   |
   v
Node.js process (PM2)
   |
   v
 Express API
   |
   v
Routes -> Controllers -> Services
   |
   v
 MongoDB
```

**Technologies:** Node.js, Express.js, TypeScript, MongoDB, Mongoose, JWT, Zod, PM2, NGINX, AWS EC2, Morgan, Winston.

[Project documentation](./projects/01-url-shortener/)

---

## 02. AI Resume Analyzer

**Focus:** Document processing, media management, and AI integration.

Built a resume analysis application with a document-processing workflow that accepts PDF uploads, stores uploaded assets, extracts resume text, and uses Gemini to generate structured analysis.

**Key engineering work**

- Handled multipart file uploads with Multer and validated uploaded file types.
- Integrated Cloudinary for PDF storage and asset lifecycle management.
- Extracted PDF text from in-memory buffers and stored extracted text to avoid repeated parsing.
- Linked media records and resume data with authenticated users.
- Integrated the Gemini API using prompts designed for structured JSON responses.
- Parsed and validated AI-generated output before storing analysis results.
- Separated resume management from analysis records and prevented duplicate analyses.
- Built a React PDF viewing experience with page navigation, zoom, download, and PDF.js worker configuration.

**Resume processing flow**

```text
User uploads resume
        |
        v
      Multer
        |
        v
    Cloudinary
        |
        v
  Extract PDF text
        |
        v
     MongoDB
        |
        v
   Resume stored
```

**AI analysis flow**

```text
User requests analysis
        |
        v
  Retrieve resume text
        |
        v
     Gemini API
        |
        v
 Generate structured output
        |
        v
 Validate and store analysis
        |
        v
 Display analysis dashboard
```

**Technologies:** Node.js, Express.js, TypeScript, MongoDB, Mongoose, Multer, Cloudinary, PDF parsing, Gemini API, React, Tailwind CSS, React PDF, PDF.js.

[Project documentation](./projects/02-ai-resume-analyzer/)

---

## 03. Movie Recommendation System

**Focus:** Redis caching and backend performance optimization.

Built a movie recommendation application to understand how caching can reduce repeated third-party API requests and improve backend response efficiency.

**Key engineering work**

- Integrated a third-party movie data API (OMDb).
- Connected the backend to a managed Redis Cloud database.
- Cached frequently requested API responses in Redis.
- Designed structured cache keys to organize cached resources.
- Implemented cache-hit and cache-miss handling.
- Added TTL-based expiration to manage cache freshness.
- Used the external API as the data source on cache misses, then stored the response in Redis.
- Encapsulated cache operations in a reusable Redis service.

**Request flow**

```text
Client
  |
  v
Express API
  |
  v
Movie service
  |
  v
Redis cache lookup
  |
  +------ Cache hit ------> Return cached response
  |
  +------ Cache miss -----> Request OMDb API
                                  |
                                  v
                            Store in Redis
                                  |
                                  v
                            Return response
```

**Technologies:** Node.js, Express.js, Redis, Redis Cloud, OMDb API.

[Project documentation](./projects/03-movie-recommendation/)

---

## 04. Event Ticket Booking

**Focus:** Asynchronous processing and background job architecture.

Built an event booking workflow to learn how to move slower operations out of API request-response cycles using BullMQ and Redis.

**Key engineering work**

- Created BullMQ queues and added jobs from the API application.
- Used Redis as the queue's backing store.
- Separated the API server from dedicated worker processes.
- Processed email-sending tasks asynchronously instead of holding the API request open.
- Managed the job lifecycle: waiting, active, and completed.
- Configured automatic retries and exponential backoff for transient failures.
- Updated booking status after the worker processed the job.

**Job processing flow**

```text
API process
    |
    v
User books event
    |
    v
Create booking
    |
    v
Add job to queue
    |
    v
Return API response

----------------------------

Worker process
    |
    v
Pick queued job
    |
    v
Send email
    |
    v
Update booking status
    |
    v
Complete job
```

**Technologies:** Node.js, BullMQ, Redis, MongoDB.

[Project documentation](./projects/04-event-ticket-booking/)

---

## Engineering Concepts Practiced

| Area                       | Concepts                                                           |
| -------------------------- | ------------------------------------------------------------------ |
| API development            | REST, routing, controllers, services, middleware                   |
| Data layer                 | MongoDB schemas, Mongoose models, CRUD operations                  |
| Authentication             | JWT, protected routes, password hashing                            |
| API protection             | Zod validation, rate limiting, centralized error handling          |
| Observability fundamentals | HTTP request logging, application and error logging                |
| Deployment                 | Linux, SSH, AWS EC2, PM2, NGINX                                    |
| File handling              | Multipart uploads, in-memory buffers, file validation              |
| Media management           | Cloudinary uploads, asset metadata, deletion                       |
| Document processing        | PDF text extraction, PDF rendering, PDF.js workers                 |
| AI integration             | Gemini API, prompt design, structured JSON output validation       |
| Caching                    | Redis, cache key design, TTL, cache hit/miss, fallback             |
| Background processing      | BullMQ, Redis queues, producer-consumer, workers, retries, backoff |

## How to Explore This Repository

Each project has its own documentation directory. Start with its overview, then explore the architecture and implementation learnings.

```text
projects/
├── 01-url-shortener/
├── 02-ai-resume-analyzer/
├── 03-movie-recommendation/
└── 04-event-ticket-booking/
```

The individual project pages are intended to document:

- Problem statement and project goals
- Functional flow and architecture
- Important implementation details
- Technology choices and their purpose
- Engineering learnings and trade-offs

## Future Improvements

This is an evolving lab. Future work may include deeper experiments and documentation around:

- Load testing and performance measurement
- Application monitoring and observability
- CI/CD workflows
- Failure scenarios and recovery strategies
- Scalability bottlenecks and architectural trade-offs

These are areas for further exploration, not claims about features already implemented in the current projects.

---

## About

I am a Full-Stack Engineer interested in backend engineering, system design, performance, and building practical software. This lab is a record of learning by implementation,understanding a concept, applying it in a working project, and documenting the engineering decisions behind it.

**The goal: build it, understand it, document it.**
