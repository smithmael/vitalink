VitaLink: HIPAA-Compliant Medical IoT Dashboard
VitaLink is a high-performance, mission-critical medical dashboard built for the 2026 healthcare landscape. It provides real-time monitoring of patient vitals (Heart Rate, Blood Glucose) with a focus on security, offline resilience, and regulatory compliance.

-----

🚀 Key Features
🔐 Biometric Security (HIPAA 2026)
WebAuthn Integration: Secure, passwordless login using FaceID, TouchID, or hardware security keys.
PII Separation: Frontend architecture designed to prevent unencrypted Protected Health Information (PHI) from being stored in volatile memory.
Immutable Audit Trail: Every user action (READ, WRITE, LOGIN) is cryptographically logged to IndexedDB for medical audit compliance.
📡 Real-Time Clinical Streaming
IoT Data Mapping: Simulated WebSocket ingestion of heart rate and blood glucose data.
Signal-Based Reactivity: Powered by Zustand for ultra-low latency UI updates without unnecessary re-renders.
Visual Alert System: Dynamic "Glassmorphism" UI that triggers full-screen pulse animations when vitals exceed clinical thresholds (e.g., Tachycardia > 140 BPM).
📶 Offline-First Synchronization
IndexedDB Persistence: Uses Dexie.js to store records locally, ensuring zero data loss during network dropouts.
Background Sync: Automatic reconciliation of offline data once a stable connection is detected.
♿ Accessibility (WCAG 2.2 AAA)
D3.js Visualizations: High-contrast charts with keyboard-navigable data points.
Screen Reader Optimization: Every real-time chart includes a hidden, synchronized <table> fallback for full accessibility compliance.

-----
🛠️ Technical Architecture
Framework: Next.js 15 (App Router)
State Management: Zustand (Signal-based store)
Data Layer: Dexie.js (Encrypted IndexedDB wrapper)
Visualizations: D3.js (Encapsulated React components)
Styling: Tailwind CSS 4.0 (Glassmorphism & Motion-based alerts)
Animations: Framer Motion (motion/react)

------

🚦 Getting Started
Prerequisites
Node.js 20+
NPM 10+
Installation
Clone the repository:
code
Bash
git clone https://github.com/your-username/vitalink.git
Install dependencies:
code
Bash
npm install
Run the development server:
code
Bash
npm run dev
Open http://localhost:3000 and use the Biometric Auth button to enter the dashboard.

-----

⚖️ Compliance & Standards
HIPAA: Designed for 2026 Protected Health Information standards.
Accessibility: Target WCAG 2.2 Level AAA.
Performance: Optimized for "Zoneless" reactivity and low-power mobile devices.

Developed as a world-class medical interface for secure clinical environments.
