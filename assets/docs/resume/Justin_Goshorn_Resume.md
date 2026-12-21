# Justin Goshorn

Harrisburg, PA (Open to Remote)
Email: goshornjustin3@gmail.com | LinkedIn: https://www.linkedin.com/in/justin-g-494652230/
GitHub: https://github.com/j-gosh | Portfolio: https://j-gosh.github.io/

Cross-platform mobile developer with hands-on native Android and iOS work and 3+ years shipping production apps across defense, fintech, health tech, and IoT. Deep experience bridging Flutter to native code (Java, Swift, JNI, Dart FFI) for Bluetooth and USB connected hardware and regulated products. Track record of stepping into an existing codebase, stabilizing it, and shipping to both app stores within a month, and cutting bugs by 90% through automated testing.

## Skills

- **Cross-Platform:** Flutter | Dart | Riverpod | Flutter Bloc | Hive | Bluetooth | USB Serial | Push Notifications | Deep Linking | QR/Barcode Scanning | Rive Animation | Widgetbook | React Native | Zustand | TanStack Query | Redux | WatermelonDB
- **Native & Platform:** Java | Kotlin | Swift | JNI | C++ Library Interop | Method Channels | Dart FFI | Home Screen Widgets
- **App Store & Release:** App Store Connect | Google Play Console | TestFlight | Code Signing & Provisioning | Store Review Compliance | CI/CD (GitHub Actions)
- **Backend & Cloud:** REST API | WebSocket | AWS (Cognito, Amplify) | SQL | NoSQL | Firebase | Supabase | C# / .NET Libraries | Encryption | Offline Storage
- **Tools & Practices:** Figma | Miro | Linear | Bruno | Claude Code (AI-assisted development) | Git | Agile | Automated Testing | Clean Architecture | Design Systems | Package Publishing (pub.dev) | Technical Documentation

## Experience

### Senior Mobile Developer (Contract) | Ventoscity | Remote
*September 2026 – November 2026*

- Took an in-progress Flutter app for a Bluetooth gut-health monitor to App Store and Google Play launch in one month as one of two core mobile developers, stabilizing the codebase and helping grow the test suite from 1 test file to 160 (1,400+ tests, 90%+ coverage) with GitHub Actions CI.
- Traced 4–7s API cold starts to the AWS database connection pool and guided the backend fix that cut typical loads to 1.1–1.5s, then ran a 16-point performance audit across app and backend.
- Led the UI overhaul, turning Figma designs into a design system (theme tokens, component library, Widgetbook catalog) and rebuilding core screens, the 24-hour device recording flow, and App Store–required account deletion and Cognito re-auth.
- App Store: https://apps.apple.com/us/app/ventos/id6743567127
- Google Play: https://play.google.com/store/apps/details?id=com.ventos&hl=en_US

### Senior Mobile Developer (Contract) | Wilcox Industries Corp. | Remote
*March 2026 – May 2026*

- Built the Android companion app for the Wilcox VIPR, a digital-reticle weapon sight publicly launched in September 2026, architecting the app and its core screens alongside a 10-person team of electrical, mechanical, and firmware engineers.
- Built the reticle template editor and weapon profile system, letting operators design custom reticles and store multiple profiles with up to three reticles each, persisted offline with Hive.
- Integrated the Applied Ballistics C++ library through Java JNI bindings and Flutter method channels to calculate live bullet-drop holds for each weapon and ammunition profile.
- Fine-tuned the Bluetooth and USB connections to the sight for real-time reticle updates (under 800ms worst case).
- VIPR Product Page: https://wilcoxind.com/products/combat-systems/fire-control-systems/vipr

### Founder & Independent Mobile Consultant | The Big 3 LLC | Remote
*June 2023 – Present*

Run a mobile development consultancy delivering production mobile applications across IoT, fintech, and health.

#### One Tank Propane Monitoring | IoT / Remote Monitoring
*October 2025 – March 2026*

- Migrated legacy native Java (Android) and Swift (iOS) codebases into one cross-platform Flutter app, reusing data models where possible; now used by 100+ customers as *One-Tank Pulse Monitor* on both app stores.
- Built real-time tank monitoring over REST (200ms loads for 50+ entry lists) with custom gauges and graphs, push alerts for low levels and anomalies, and encrypted offline caching of account credentials.
- App Store: https://apps.apple.com/us/app/one-tank-pulse-monitor/id6761924171
- Google Play: https://play.google.com/store/apps/details?id=com.lpg_tank_solutions.one_tank&hl=en_US

#### PopStock Educational Services | Fintech / EdTech
*September 2025 – November 2025*

- Converted a Kotlin MVP into a cross-platform Flutter app that gamifies financial education through real-time stock trading, in-app currency, and Rive character animations.
- Built WebSocket integrations for live market data and classroom updates at 500ms load times, with secure authentication and storage compliant with COPPA and FERPA.

#### Additional Client Work
*June 2023 – Present*

- Sole developer of an AI-powered dietary analysis app with on-device ML and a privacy-first cycle tracker with fully on-device encrypted storage.

## Projects

### NTWKD – Productivity Contact-Sharing App

- Cross-platform app for professional contact sharing with real-time profiles and native home-screen widgets on iOS and Android that display the user's QR code for faster sharing.
- App Store: https://apps.apple.com/us/app/ntwkd/id6465403912
- Google Play: https://play.google.com/store/apps/details?id=com.Morgana.youCard

### Open Source – Flutter Chat Packages

- Published two packages on pub.dev under The Big 3's verified publisher: a pure-Dart messaging core (models, link previews, 15-language localization) and a theme-able Flutter chat UI kit.
- chat_message_core: https://pub.dev/packages/chat_message_core
- chat_message_ui_kit: https://pub.dev/packages/chat_message_ui_kit

## Education

**B.S., Management Information Systems** | Penn State University
Application Development Concentration
