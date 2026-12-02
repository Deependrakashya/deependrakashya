<div align="center">

# Deependra Kashyap

**Full Stack Software Engineer, backend first**<br/>
Node.js · TypeScript · C# / ASP.NET Core · React · Flutter

<p>
  <a href="https://www.linkedin.com/in/deependra-kashyap-08aa74268"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://x.com/CodeByDeependra"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://www.instagram.com/deepu.zip"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <a href="mailto:deependrakashyapp@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail"/></a>
  <a href="https://play.google.com/store/apps/details?id=com.dtools.allfileviewer"><img src="https://img.shields.io/badge/Play_Store-My_Docs_is_live-34A853?style=flat-square&logo=google-play&logoColor=white" alt="Play Store"/></a>
</p>

</div>

I build the server and the app that talks to it. On the backend that means REST APIs in Node.js and TypeScript and services in C# with ASP.NET Core; on the client, React for the web and Flutter for Android, iOS and desktop. I've shipped 10+ production apps, and I build AI agents and automation workflows with Claude and Google Antigravity to take the repetitive work out of the job.

Noida, India · open to relocation · open to full stack and backend roles.

---

## Defaults I start with

1. **Problem, then design, then code, then measure.** *"First, solve the problem. Then, write the code."* — John Johnson
2. **One API contract.** Versioned REST under `/api/v1`, one response and error envelope, and an async handler wrapper so no route forgets its error handling.
3. **Auth that expires.** Short-lived JWT access tokens plus refresh tokens in httpOnly, secure cookies. Passwords hashed with bcrypt.
4. **Schema and indexes before queries.** Aggregation pipelines for read-heavy views.
5. **Databases store URLs, not blobs.** Uploads go Multer → temp storage → Cloudinary.
6. **Clients expect bad networks.** Offline-first on device; paginated, retry-safe calls.
7. **Servers stay stateless.** Scale out behind a load balancer and cache the hot reads.

<!-- TODO: add your public C# / ASP.NET Core repo here once it exists, and as the first entry under "Proof of work". -->

### [2.0.0] · Feb 2026 – present · Appspine, Full Stack Mobile App Developer

**Breaking:** went full stack, backend first.

**Added**
- REST APIs and backend services in Node.js and TypeScript
- Backend services and REST APIs in C# with ASP.NET Core
- React + TypeScript web interfaces on top of those APIs
- AI agents and automation workflows
- Claude and Google Antigravity for code generation, refactoring, review and tests

**Changed**
- Shipping and maintaining 10+ production Flutter apps for Android and iOS (Riverpod, GetX), with Firebase Cloud Messaging push sent from Node.js services

> Company code lives in private repositories, so none of it shows up on this profile.

### [1.0.0] · Jul – Dec 2025 · MindTurf, Flutter Developer

**Added**
- Flutter apps on MVVM with Provider
- Payments and subscriptions with Razorpay and Google Play In-App Purchases
- Integration tests, plus fixes for release defects

### [0.3.0] · Apr – Jun 2025 · Yumfac, Flutter Developer Trainee

**Changed**
- Refactored and modularized an existing Flutter codebase; introduced GetX for state and reactive UI

### [0.2.0] · Nov 2024 – Jan 2025 · GamersTag, Flutter Developer Intern

**Changed**
- Modularized app code and implemented GetX-based reactive state management

### [0.1.0] · Feb – Nov 2024 · Altakart, Flutter Developer Intern

**Initial release**
- App modules in Flutter with MVVM, BLoC, Firebase, SQLite and REST APIs
- Turned requirements and Figma designs into working features

## Proof of work

Personal projects, public so you can read the code.

### YouTube Backend · [repo](https://github.com/Deependrakashya/youtube_backend)

`Node.js` `Express 5` `MongoDB` `Mongoose` `JWT` `Cloudinary`

**Proves:** I can own the server side end to end.

Versioned `/api/v1` API with one response and error envelope. Access and refresh tokens in httpOnly cookies, bcrypt-hashed passwords. Avatar and cover uploads through Multer to Cloudinary. Channel profiles and watch history built with MongoDB aggregation.

### My Docs · [Google Play](https://play.google.com/store/apps/details?id=com.dtools.allfileviewer) · [website](https://deependrakashya.github.io/MY-Docs-Releases/)

`Flutter` `Kotlin` `MethodChannels` `ML Kit` `Provider`

**Proves:** I ship to real users on four platforms from one codebase.

Live on Google Play, with desktop builds for macOS, Windows and Linux. Excel and PDF processing runs on Kotlin background threads over MethodChannels, so the UI never blocks. On-device OCR with Google ML Kit; Android SAF for policy-compliant file access.

### My Doctor Buddy · [repo](https://github.com/Deependrakashya/my_doctor_buddy)

`Flutter` `Dart` `Firebase Auth` `Firestore`

**Proves:** I can model real-time, auth-gated data on a managed backend.

Patient–doctor app for Android and iOS. Firebase Auth and Firestore handle real-time data flows, on a clean Flutter architecture with a data model built to grow.

### Sonnet Sync · [repo](https://github.com/Deependrakashya/sonnetSync)

`Flutter` `REST APIs` `GetX` `AdMob` `MVVM`

**Proves:** I can build an API-driven app with offline-first local state.

Dynamic search and filtering, bookmarks stored locally for offline use, and AdMob placed so it never gets in the way.

## Toolbox

| Area | Tools |
|---|---|
| **Languages** | TypeScript · JavaScript · C# · Dart · Kotlin · C++ · C |
| **Backend** | Node.js · Express · ASP.NET Core · REST · GraphQL · JWT · Mongoose · Multer · Cloudinary |
| **Web** | React · HTML · CSS |
| **Data** | PostgreSQL · MongoDB · MySQL · Firestore · Firebase Auth |
| **AI** | Claude · Google Antigravity · AI agents · automation workflows · Gemini API |
| **Mobile & desktop** | Flutter · MethodChannels · Android SAF · ML Kit · FCM · Riverpod · BLoC · GetX · Provider |
| **Architecture** | Clean Architecture · MVVM · MVC · Repository pattern |
| **Shipping** | Git · GitHub Actions · Postman · Linux · Google Play Console · App Store Connect |

<div align="center">
<br/>
<sub>Say hi: <a href="mailto:deependrakashyapp@gmail.com">deependrakashyapp@gmail.com</a></sub>
</div>
