# 🔐 Cyber Password Analyzer

An interactive, cyber-themed password strength analyzer that evaluates password complexity and demonstrates educational password-attack simulations. Built as a lightweight, browser-based project using HTML, CSS, and JavaScript.

## ✨ Features

- **Live Password Strength Analysis** – Updates the strength indicator as you type.
- **Strength Classification** – Categorizes passwords as Critical, Weak, Moderate, Strong, or Fortress.
- **Password Visibility Toggle** – Show or hide the entered password.
- **Password Metrics** – Displays password length, character-set diversity, estimated entropy, and an estimated cracking-time category.
- **Common Password Detection** – Checks entered passwords against a built-in list of common passwords.
- **Pattern Detection** – Identifies selected weak patterns, such as repeated characters and predictable sequences.
- **Educational Attack Simulation** – Displays a terminal-style demonstration of dictionary and brute-force attack concepts.
- **Visual Result Feedback** – Shows whether the entered password was flagged as compromised or classified as secure by the demo.
- **Cyber-Themed Interface** – Includes a green terminal aesthetic, animated scanlines, a grid background, and typing effects.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling, layout, and visual effects |
| JavaScript | Password analysis and interactive behavior |
| Google Fonts | Orbitron and Share Tech Mono typography |

No backend, database, package manager, or build framework is required.

## 📁 Project Structure

```text
password-strength-analyzer/
│
├── index.html
├── favicon.ico
├── preview.png
├── cyber password analyzer.mp4
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- Git (optional, for cloning the repository)

### 1. Clone the Repository

```bash
git clone https://github.com/Durva9/password-strength-analyzer.git
cd password-strength-analyzer
```

### 2. Run the Project

Open `index.html` directly in your browser.

Alternatively, start a local development server with Python:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## 🔍 How to Use

1. Open the Password Analyzer in your browser.
2. Enter a password in the input field.
3. Use the visibility control to show or hide the password.
4. View the live strength indicator and password metrics.
5. Select the analyze action to start the terminal-style simulation.
6. Review the simulated results and security status.

## 📊 Password Analysis

The analyzer evaluates several password characteristics:

| Metric | Description |
|---|---|
| Length | Number of characters in the password |
| Character Types | Presence of lowercase letters, uppercase letters, digits, and special characters |
| Entropy | An approximate complexity estimate based on length and character-set size |
| Strength Score | A score derived from length, character diversity, and selected weak-pattern checks |
| Estimated Crack Time | A broad category derived from the estimated entropy |

### Strength Categories

- **Critical** – Password matches a common-password entry or receives a very low score.
- **Weak** – Password has limited length or character diversity.
- **Moderate** – Password has some complexity but could be improved.
- **Strong** – Password has better length and character diversity.
- **Fortress** – Password receives the highest strength classification in this analyzer.

## 🖥️ Educational Attack Simulation

The project includes a terminal-style demonstration that illustrates concepts associated with:

- Dictionary attacks
- Common-password matching
- Pattern analysis
- Brute-force feasibility

The terminal prints simulated attempts and displays a final result based on the analyzer's local checks.

**Important:** This is an educational visualization, not a real password-cracking engine. It does not execute a real brute-force attack or verify a password against an external system.

## 🔒 Privacy and Security Notes

- Password analysis is performed locally in the browser.
- The project does not require a user account or backend service.
- Do not enter real or reused passwords into demonstration tools.
- The displayed cracking-time estimates are simplified illustrations, not reliable predictions of real-world attack resistance.

The displayed hash is also a simulated placeholder, not a cryptographically generated bcrypt hash. It must not be used to store or protect passwords.

## ⚠️ Limitations

- The common-password dictionary is a built-in sample list, not a live or comprehensive breach-password database.
- Entropy and cracking-time calculations are simplified estimates.
- The attack terminal is a simulation; it does not perform actual dictionary or brute-force cracking.
- Strength categories are based on the project's own scoring rules and should not be treated as a formal security audit.

## 🌱 Future Improvements

- Integrate a more comprehensive common-password dataset.
- Add password recommendations based on detected weaknesses.
- Improve strength estimation with more realistic password-pattern analysis.
- Add accessibility improvements and additional interface themes.
- Include optional tests for the password-analysis logic.



**Cyber Password Analyzer** – Explore password strength and learn about common password attack techniques through an interactive cyber-themed demonstration. 🛡️
