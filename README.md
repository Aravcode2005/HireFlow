<div align="center">

<img src="assets/banner.svg" width="100%" alt="AirHire (HireFlow): recruitment operations on autopilot"/>

# AirHire

**A recruitment-operations platform combining admin onboarding, AI-assisted job content, browser-driven LinkedIn posting, Gmail candidate screening, and cloud delivery infrastructure.**

[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-Node.js-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-OTP%20%7C%20State-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Playwright](https://img.shields.io/badge/Playwright-Browser%20Automation-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![AWS](https://img.shields.io/badge/AWS-Elastic%20Beanstalk%20%7C%20ECR-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)

<b><a href="#highlights">Highlights</a> &nbsp;·&nbsp; <a href="#architecture">Architecture</a> &nbsp;·&nbsp; <a href="#linkedin-automation">LinkedIn automation</a> &nbsp;·&nbsp; <a href="#gmail-candidate-pipeline">Gmail pipeline</a> &nbsp;·&nbsp; <a href="#remote-chromium-with-novnc">noVNC browser</a> &nbsp;·&nbsp; <a href="#getting-started">Getting started</a> &nbsp;·&nbsp; <a href="#ci-and-image-delivery">CI/CD</a> &nbsp;·&nbsp; <a href="#roadmap">Roadmap</a></b>

</div>

AirHire evolved from **RecruiterOS** and **HireFlow** into a multi-service Node.js application for automating repetitive recruitment operations. It provides secure administrator onboarding, scheduled LinkedIn content, Google account connectivity, Gmail-based candidate screening, and a candidate qualification pipeline.

The application also contains the Linux display infrastructure required to complete an interactive LinkedIn login on a headless cloud server.

> This README describes the source-verified snapshot reconstructed on **July 23, 2026**. Historical deployment URLs may no longer be available.

## Highlights

- Email or SMS OTP administrator onboarding
- Password hashing, JWT authentication, and durable Mongo-backed sessions
- Redis-backed OTP expiry and attempt tracking
- AI-assisted LinkedIn job-post formatting
- LinkedIn session capture with Playwright `storageState`
- Scheduled browser-driven LinkedIn text posting
- Google OAuth with stored and refreshed tokens
- Gmail scanning and candidate-reply processing
- Deterministic qualification rules with AI-assisted extraction
- Xvfb, Fluxbox, x11vnc, websockify, and noVNC for remote browser access
- Dockerized application and Redis runtime
- AWS Elastic Beanstalk deployment
- Jenkins pipeline publishing versioned images to Amazon ECR

## What AirHire Automates

```mermaid
flowchart TD
    A["Admin dashboard"] --> B["Schedule job content"]
    B --> C["AI formatting"]
    C --> D["Playwright publisher"]
    D --> E["LinkedIn"]
    F["Gmail inbox"] --> G["Message dispatcher"]
    G --> H["Candidate extraction"]
    H --> I["Qualification rules"]
    I --> J["Booking-link email"]
```

The current source contains two primary workflows:

1. **LinkedIn publishing:** an administrator schedules raw content, OpenAI formats it, and Playwright publishes it using a saved LinkedIn browser session.
2. **Candidate screening:** Gmail messages are scanned, candidate details are extracted, business rules determine qualification, and qualified candidates receive a booking link.

## Architecture

```mermaid
flowchart TD
    A["Browser: EJS dashboard"] <-->|"HTTP"| B["Express application"]
    B --> C["MongoDB"]
    B --> D["Redis"]
    B --> E["Google APIs"]
    B --> F["Email and SMS"]
    B --> G["Background schedulers"]
    G --> H["OpenAI"]
    G --> I["Playwright + Chromium"]
    I --> J["LinkedIn"]
```

The deployed snapshot runs the web server and background loops in **one Node.js process**. The HTTP server starts only after MongoDB connects successfully.

| Component | Responsibility |
| --- | --- |
| Express and EJS | Routes, forms, dashboard, sessions, and server-rendered pages |
| MongoDB and Mongoose | Admins, posts, external sessions, OAuth tokens, candidates, and processed-email records |
| Redis and ioredis | OTP packets, attempt counters, and expiry |
| JWT and express-session | Signed identity and server-side workflow state |
| OpenAI API | Job-content formatting and candidate-reply extraction |
| Playwright and Chromium | LinkedIn authentication and scheduled posting |
| Google APIs | Gmail access, token refresh, and Calendar helper |
| SendGrid and Twilio | Email and SMS OTP delivery |
| Xvfb and noVNC stack | Browser-accessible virtual Linux desktop |
| Jenkins and Amazon ECR | Image construction and registry delivery |

## Capability Status

| Capability | Status |
| --- | --- |
| Administrator signup and signin | Implemented |
| Hashed OTP with TTL and attempt limit | Implemented; rate limiting still needed |
| Mongo-backed session store | Implemented |
| Google OAuth connection | Implemented |
| LinkedIn session capture | Implemented |
| Scheduled LinkedIn text posting | Implemented but fragile |
| LinkedIn image posting | Not implemented |
| Gmail new-application scanning | Implemented but race-prone |
| Candidate reply processing | Implemented but race-prone |
| AI extraction and deterministic qualification | Implemented |
| Qualified-candidate booking email | Configuration-dependent |
| Automatic Calendar event creation | Helper exists but is not invoked |
| Dependency-aware health checks | Not implemented |
| Automated behavioral tests | Not implemented |
| Jenkins image build and ECR push | Implemented |
| Automated deployment after ECR | Not implemented |

## Tech Stack

| Area | Technologies |
| --- | --- |
| Application | Node.js, Express, EJS |
| Persistence | MongoDB Atlas, Mongoose |
| Temporary state | Redis, ioredis |
| Authentication | JWT, express-session, connect-mongo, bcrypt/bcryptjs |
| Uploads and validation | Multer, libphonenumber-js |
| Messaging | Nodemailer, SendGrid SMTP, Twilio |
| Automation | Playwright, Chromium, node-cron |
| AI | OpenAI SDK |
| Google integration | Gmail API, Google Calendar API, OAuth 2.0 |
| Remote browser | Xvfb, Fluxbox, x11vnc, noVNC, websockify |
| Infrastructure | Docker, Docker Compose, Jenkins, Amazon ECR, AWS Elastic Beanstalk |

## Repository Structure

```text
.
├── server.js
├── package.json
├── Jenkinsfile
├── Dockerfile
├── Dockerfile.genz
├── docker-compose.yaml
├── entrypoint.sh
├── controllers/
├── routes/
├── models/
├── middleware/
├── services/
├── scheduler/
├── config/
├── views/
├── public/
├── images/
└── content/
```

`Dockerfile` builds the AirHire application. `Dockerfile.genz` builds the custom Jenkins controller.

## Application Startup

`server.js` follows this boot sequence:

```text
Create Express and HTTP server
    -> register middleware and uploads
    -> configure Mongo-backed sessions
    -> configure EJS and /health
    -> mount administrator routes
    -> connect to MongoDB
    -> start LinkedIn scheduler
    -> start Gmail scanner
    -> start reply processor
    -> listen on PORT
```

If MongoDB cannot connect, the server exits instead of presenting a dashboard without its required database.

## Administrator Authentication

### Signup

1. Administrator submits name, email, phone number, and OTP delivery method.
2. The application generates a six-digit OTP and hashes it with bcrypt.
3. Redis stores the signup packet under a random token.
4. The record expires after 600 seconds and allows three attempts.
5. A successful OTP verification moves the verified identity into the session.
6. The administrator creates a username, password, and profile image.
7. MongoDB receives the permanent administrator record.

This keeps unverified registrations in temporary storage rather than the permanent database.

### Signin

The application verifies the password, regenerates the Express session, issues an administrator JWT cookie, and redirects to the protected dashboard.

The deployed snapshot uses both JWT and server-side sessions. This supports signed identity plus workflow state, but both lifecycles must remain consistent.

## LinkedIn Automation

### Session capture

The administrator opens a visible Chromium session and completes LinkedIn login manually. AirHire stores Playwright's `storageState`, allowing later browser contexts to restore the authenticated session.

### Scheduled publishing

```text
Due scheduled post
    -> AI formats the raw content
    -> Chromium restores LinkedIn state
    -> publisher opens the feed
    -> "Start a post" is selected
    -> content is entered
    -> Post is submitted
```

Browser automation is inherently fragile because selectors, page structure, login challenges, and saved sessions can change. Production use should include screenshots on failure, semantic locators, session-expiry detection, and explicit success verification.

> The current scheduler can remove a scheduled entry even after publication fails. Durable job status, attempts, error recording, and retry behavior should be added before relying on it for unattended production posting.

## Gmail Candidate Pipeline

```text
Gmail message
    -> deduplicate by message ID
    -> extract sender and reply
    -> AI-assisted parsing
    -> deterministic qualification rules
    -> update candidate stage
    -> send next email or booking link
```

Candidate information includes name, email, location, visa status, US arrival information, interest, qualification state, pipeline stage, and Gmail thread ID.

The qualification decision is made through hard business rules; AI is used to extract data from irregular natural-language replies.

### Current concurrency issue

`emailScanner.js` and `replyProcessor.js` both run every two minutes and only guard against overlapping with themselves. A reply worker can claim a brand-new application before the new-application scanner processes it.

The recommended fix is one inbox dispatcher that atomically claims each message and routes it to exactly one handler.

## Google OAuth

The Google flow:

1. Creates an authorization URL.
2. Receives the authorization callback.
3. Exchanges the code for tokens.
4. Saves tokens against the administrator.
5. Refreshes and persists tokens for Gmail and Calendar access.

For development, the Google account must be permitted by the OAuth consent-screen configuration. Public release requires the appropriate production configuration and verification.

The OAuth `state` parameter should be a random, one-time, server-validated value—not a raw administrator identifier.

## Remote Chromium with noVNC

Cloud servers do not have a physical display. AirHire provides a virtual desktop for interactive LinkedIn login:

```text
Playwright Chromium
    -> Xvfb display :99
    -> Fluxbox
    -> x11vnc :5900
    -> websockify/noVNC :6080
    -> administrator's browser
```

| Port | Purpose |
| --- | --- |
| `8080` | Express application |
| `5900` | Raw VNC traffic |
| `6080` | Browser-accessible noVNC traffic |

The startup script launches the virtual display stack and ends with `exec node server.js`, ensuring Node receives container signals correctly.

## Getting Started

### Prerequisites

- Node.js 20+
- MongoDB or MongoDB Atlas
- Redis
- Docker and Docker Compose for the containerized runtime
- OAuth and provider accounts for optional external integrations

### Clone

```bash
git clone https://github.com/Aravcode2005/DIVINA.git
cd DIVINA
```

### Configure environment

Create a local `.env` containing the values referenced by the application configuration. Depending on the enabled workflows, this includes:

- application port and environment
- MongoDB URI
- Redis URL
- session and JWT secrets
- SendGrid/Nodemailer configuration
- Twilio credentials and sender number
- OpenAI API credentials
- Google OAuth client ID, client secret, and callback URL
- booking URL and sender email
- VNC password

Never commit or distribute `.env`, OAuth tokens, Playwright storage state, or provider credentials.

### Important Compose correction

In the verified snapshot, `docker-compose.yaml` points the application build at `Dockerfile.genz`, which is the Jenkins image.

Before using `docker compose up --build`, change:

```yaml
build:
  context: .
  dockerfile: Dockerfile.genz
```

to:

```yaml
build:
  context: .
  dockerfile: Dockerfile
```

Then start the runtime:

```bash
docker compose up --build
```

Within Compose, the application must reach Redis through the service hostname:

```text
redis://redis:6379
```

`localhost` inside the application container refers to that same container, not the Redis service.

### Run directly

With MongoDB, Redis, environment values, and any required Linux browser dependencies configured:

```bash
npm ci
node server.js
```

## CI and Image Delivery

The Jenkins pipeline:

1. Checks out `Aravcode2005/DIVINA`.
2. Verifies Node.js, npm, Docker, Git, and environment configuration.
3. installs locked dependencies with `npm ci`.
4. runs the configured test stage.
5. builds the AirHire application image from `Dockerfile`.
6. tags the image with build number and Git commit.
7. inspects the image.
8. authenticates to Amazon ECR.
9. pushes the build-numbered image to the `airehirex` repository.

```mermaid
flowchart TD
    A["GitHub"] --> B["Jenkins"]
    B --> C["npm ci"]
    C --> D["Docker build"]
    D --> E["Versioned tag"]
    E --> F["Amazon ECR"]
```

The current Jenkinsfile ends at ECR publication. Deployment to Elastic Beanstalk or EC2 is a separate operation.

## Historical Deployment

The engineering record verifies an earlier successful deployment in AWS region `ap-south-1`:

```text
http://hirebappa.ap-south-1.elasticbeanstalk.com/HomePage
```

This is historical evidence, not an uptime guarantee.

## Security Notice

The verified deployment archive contained a `.env` file. Any credentials included in that archive should be treated as exposed and rotated.

Before a new production release:

- rotate previously packaged credentials
- keep `.env`, OAuth tokens, and browser state outside source control and archives
- enable secure cookies behind a trusted HTTPS proxy
- add CSRF protection
- add login and OTP rate limiting
- validate OAuth state securely
- restrict access to the noVNC interface
- encrypt or tightly protect stored LinkedIn browser state

## Known Engineering Gaps

- Compose currently references the wrong Dockerfile for the app build.
- Automated tests are placeholders rather than behavioral tests.
- LinkedIn image upload is not implemented.
- Scheduled posts can be deleted after failed publication.
- Gmail workers can race over new messages.
- Calendar event creation exists only as an unused helper.
- Health checks do not validate dependencies or workers.
- Session and JWT expiry periods are inconsistent.
- Cookies are not configured securely for production.
- Scheduler polling lacks distributed locking and atomic claiming.
- Candidate and post processing require stronger idempotency.
- The administrator controller has too many responsibilities.
- Naming is inconsistent across HireFlow, AirHire, AireHire, and infrastructure artifacts.

## Recommended Next Architecture

```mermaid
flowchart TD
    A["Web process"] --> B["MongoDB"]
    A --> C["Redis + job queue"]
    C --> D["LinkedIn worker"]
    C --> E["Email worker"]
    D --> F["Playwright"]
    E --> G["Gmail + Calendar"]
```

- **Web process:** dashboard, authentication, and schedule creation
- **LinkedIn worker:** atomically claims posts, publishes, and records results
- **Email worker:** claims messages, extracts candidate data, qualifies, and responds
- **MongoDB:** durable entities and audit history
- **Redis:** sessions, OTPs, distributed locks, and short-lived coordination

This separation prevents a browser-automation failure from taking down the main dashboard.

## Roadmap

- [ ] Fix the Compose application Dockerfile
- [ ] Rotate and centralize secrets
- [ ] Add unit, integration, and smoke tests
- [ ] Replace dual Gmail cron jobs with one atomic dispatcher
- [ ] Create a durable scheduled-post job model
- [ ] Implement retry, idempotency, and dead-letter handling
- [ ] Add LinkedIn image upload
- [ ] Invoke and verify Calendar event creation
- [ ] Split the large administrator controller into focused services
- [ ] Add dependency-aware readiness checks
- [ ] Add structured logs, audit events, and worker metrics
- [ ] Automate deployment and rollback after ECR publication

## Author

Built independently by **Arav Gupta**.

- GitHub: [@Aravcode2005](https://github.com/Aravcode2005)
- Repository: [Aravcode2005/DIVINA](https://github.com/Aravcode2005/DIVINA)

## Project Summary

AirHire demonstrates the integration of backend application design, authentication, temporary and persistent state, OAuth, browser automation, AI services, background scheduling, container networking, Linux display infrastructure, AWS deployment, and CI/CD in one working engineering project.
