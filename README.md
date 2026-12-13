# 🛡️ Kavach – Scam Risk Analysis

**A digital payment scam detection and risk analysis platform designed to help users identify suspicious transactions and social engineering attempts before making payments.**

Kavach is a lightweight, interactive prototype that evaluates payment-related risk signals, detects suspicious call patterns, and provides warnings to help users make safer digital payment decisions.

---

## 🌟 Key Features

- **Payment Risk Analysis:** Evaluates payment details and generates a risk score from 0–100.
- **Scam Call Detection:** Identifies suspicious language patterns involving authority, urgency, secrecy, and payment requests.
- **Live Listening:** Supports browser-based speech recognition where available.
- **Bilingual Interface:** Supports English and Hindi.
- **Risk Breakdown:** Displays individual risk signals for payee, amount, call context, and device activity.
- **Payee Network:** Visualizes suspicious payee relationships.
- **Guardian Alerts:** Demonstrates notifications for high-risk payment situations.
- **Analytics Dashboard:** Displays payment history, risk distribution, trends, and sample scam reports.
- **Warning System:** Provides audio alerts and spoken warnings.

## 🧠 How Kavach Works

Kavach uses a JavaScript-based rule engine to evaluate multiple risk factors.

### Risk Scoring

| Risk Factor | Score |
|---|---:|
| New or unknown payee | +20 |
| Reported suspicious payee | +45 |
| Transaction above ₹10,000 | +15 |
| Transaction above ₹40,000 | +10 |
| Each detected scam-call stage | +10 |
| Payment made during a call | +15 |
| Screen-sharing app is open | +20 |

The final score is capped at 100.

### Risk Classification

| Score | Risk Level |
|---|---|
| 0–34 | 🟢 Low Risk |
| 35–64 | 🟠 Medium Risk |
| 65–100 | 🔴 High Risk |

## 🛠️ Technology Stack

- **HTML5** – Application structure
- **CSS3** – Styling and responsive interface
- **JavaScript** – Risk analysis and application logic
- **Web Speech API** – Browser-based speech recognition and speech synthesis
- **Google Fonts (Inter)** – Typography
- **SVG** – Risk visualizations and analytics charts

## 📂 Project Structure

```text
Kavach-Scam-Risk-Analysis/
│
├── index.html
└── README.md
```

The application is built as a single HTML file with embedded CSS and JavaScript. No separate build process or package installation is required.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Kavach-Scam-Risk-Analysis.git
```

### 2. Navigate to the Project

```bash
cd Kavach-Scam-Risk-Analysis
```

### 3. Run the Application

Open `index.html` directly in your browser.

Alternatively, use the VS Code Live Server extension.

### 4. Try the Demo

1. Open the **Live Check** section.
2. Select a payment scenario.
3. Try the simulated scam call.
4. Observe the changing risk score.
5. Test different payment amounts and payees.
6. Explore the Analytics dashboard.

## 🌐 Deployment

Kavach can be deployed using **GitHub Pages**.

1. Push the project files to a GitHub repository.
2. Open repository **Settings**.
3. Navigate to **Pages**.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Click **Save**.

Your application will be available at:

```text
https://YOUR-USERNAME.github.io/Kavach-Scam-Risk-Analysis/
```

## ⚠️ Important Limitations

- This is a demonstration prototype, not a production banking application.
- Risk scoring currently uses predefined JavaScript rules, not a trained AI/ML model.
- Payment transactions are simulated; no real money is transferred.
- Payee reports, guardian alerts, and transaction history are stored only in application memory and are not shared across devices or users.
- Live speech recognition depends on browser support, microphone permissions, and network/browser services.
- The application does not connect to UPI, banks, or payment gateways.
- Risk scores are indicative and cannot guarantee that a transaction is safe or fraudulent.

**Kavach should not replace official bank security systems or independent verification of payment requests.**

## 🔮 Future Scope

- Integration with AI/ML-based scam detection.
- Real-time UPI transaction risk monitoring through authorized integrations.
- Secure backend and database for persistent transaction history.
- Cloud-based suspicious payee reporting.
- Advanced voice and conversation analysis.
- Real-time guardian notifications.
- Integration with trusted banking and cybersecurity services.

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Commit and push your changes.
5. Open a Pull Request.

## 📄 License

This project is available under the MIT License. See the `LICENSE` file for details.

---

**Built with the vision of making digital payments safer.**

### 🛡️ Kavach – Stay Alert. Stay Protected.
