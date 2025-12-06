# SAMRIDDHI Mobile App 📱
### *Empowering Communities Through Digital Inclusion*

**SAMRIDDHI (System for Automated Monitoring, Relief, and Integrated Disbursement for Human Dignity)** is a citizen-centric mobile application designed to facilitate the Direct Benefit Transfer (DBT) process for victims under the SC/ST (Prevention of Atrocities) Act. This app serves as the primary interface for beneficiaries to track their FIRs, manage their Digital Victim IDs, and receive automated relief payments without bureaucratic hurdles.

---

## 🚀 Key Features

*   **🔐 Digital Victim ID:** Secure, blockchain-backed identity generation linked to Aadhaar for instant verification.
*   **📄 Automated Claim Trigger:** Automatically detects FIR registration and initiates the relief claim process (no manual application needed).
*   **📍 Real-Time Status Tracking:** Live tracking of the application from "FIR Registered" to "Payment Disbursed" with push notifications.
*   **📂 Secure Document Vault:** Upload and store necessary documents (Caste Certificate, FIR copy) securely using IPFS.
*   **🗣️ Multilingual Support:** Powered by **Bhashini**, supporting 12+ regional languages to ensure accessibility for all communities.
*   **🆘 Panic & Grievance Module:** One-touch access to emergency support and a dedicated channel to raise grievances if timelines are breached.

---

## 🛠️ Tech Stack

*   **Framework:** Flutter (Dart) for cross-platform (iOS & Android) support.
*   **State Management:** Provider / Riverpod.
*   **Authentication:** Aadhaar e-KYC / OTP-based Auth.
*   **Backend Integration:** GraphQL / REST APIs connecting to the Samriddhi Core Node.
*   **Storage:** Secure Encrypted Local Storage (Hive) & IPFS for documents.
*   **Language AI:** Bhashini API integration for real-time translation.

---

## ⚙️ Installation & Setup

### Prerequisites
*   Flutter SDK (v3.0+)
*   Android Studio / Xcode
*   Git

### Steps

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-org/samriddhi-mobile.git
    cd samriddhi-mobile
    ```

2.  **Install Dependencies**
    ```bash
    flutter pub get
    ```

3.  **Configure Environment**
    Create a `.env` file in the root directory:
    ```env
    API_BASE_URL=https://api.samriddhi.gov.in
    BHASHINI_API_KEY=your_translation_key
    AADHAAR_SANDBOX_KEY=your_sandbox_key
    ```

4.  **Run the App**
    ```bash
    # For Android
    flutter run -d android

    # For iOS
    flutter run -d ios
    ```

---

## 📱 User Flow

1.  **Login:** User logs in via Mobile Number linked to Aadhaar.
2.  **Dashboard:** View active cases, "Digital ID" card, and pending actions.
3.  **Case Details:** Click on a case to see the timeline (e.g., "FIR Uploaded: Sept 22", "Verification: Complete").
4.  **Action:** Upload pending documents if flagged by the AI.

---

## 🤝 Contributing

We welcome contributions! Please see `CONTRIBUTING.md` for our code of conduct and pull request guidelines.

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.
