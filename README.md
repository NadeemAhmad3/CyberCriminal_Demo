# 🔒 Operation BlackVault - Interactive Cybercriminal Attack Simulation

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Educational](https://img.shields.io/badge/Purpose-Educational-green)

> An interactive, browser-based educational simulation demonstrating a real-world cybercriminal ransomware attack lifecycle. Created for cybersecurity awareness and training.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [How It Works](#how-it-works)
- [Educational Objectives](#educational-objectives)
- [Attack Lifecycle Breakdown](#attack-lifecycle-breakdown)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Security & Ethics](#security--ethics)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)
- [Contact](#contact)

---

## 🎯 Overview

**Operation BlackVault** is an immersive, single-page web application that simulates a cybercriminal ransomware attack on a fictional hospital network. Unlike static presentations, this simulation lets users **actively experience** each phase of the attack through interactive elements, real-time visualizations, and hands-on engagement.

### 🎓 Educational Context

This project was developed as part of a cybersecurity course assignment titled **"Portray the Attacker"** - designed to help students understand different threat actor types, their motivations, tactics, and impacts through interactive storytelling.

### 🏥 Fictional Scenario

- **Target Organization**: MediCare Hospital Network (fictional)
- **Attacker Type**: Cybercriminals (BlackVault Group)
- **Attack Vector**: Spear-phishing + Ransomware
- **Motive**: Financial gain ($2.5M ransom demand)
- **Impact**: 72-hour system downtime, 15,000+ patient records encrypted

---

## ✨ Features

### 🎮 Interactive Simulation
- **Click-through phases**: Progress through 5 distinct attack stages
- **Real-time animations**: Watch servers get infected and encrypted live
- **Dynamic logging**: See attacker commands execute in real-time
- **Interactive artifacts**: Click phishing emails, malicious links, and defense mechanisms

### 📊 Visual Learning Elements
- ✅ **Progress tracker** showing current attack phase
- ✅ **LinkedIn profile reconnaissance** demonstration
- ✅ **Phishing email inbox** with realistic social engineering
- ✅ **Live server infection** visualization (color-coded status)
- ✅ **Encryption progress bar** with percentage tracking
- ✅ **Authentic ransom note** display (BlackVault-themed)
- ✅ **Impact statistics dashboard** with real-world consequences
- ✅ **Interactive defense checklist** with 7 countermeasures

### 🎨 Design Highlights
- Modern gradient-based UI with smooth animations
- Responsive design (works on desktop, tablet, mobile)
- Light theme optimized for presentations
- Accessibility-friendly color contrasts
- No external dependencies (pure HTML/CSS/JS)

---

### Quick Start
1. Open the `index.html` file in any modern browser
2. Click through each phase to experience the attack
3. Interact with emails, buttons, and checkboxes
4. Learn from real-time logs and statistics

---

## 💻 Installation

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No server required - runs entirely client-side
- No dependencies or frameworks needed

### Steps

#### Option 1: Clone Repository
```bash
# Clone the repository
git clone https://github.com/NadeemAhmad3/CyberCriminal_Demo.git

# Navigate to project directory
cd CyberCriminal_Demo

# Open in browser
open index.html
# or
start index.html  # Windows
# or
xdg-open index.html  # Linux
```

#### Option 2: Download ZIP
1. Click the green **Code** button above
2. Select **Download ZIP**
3. Extract the files
4. Double-click `index.html`

#### Option 3: GitHub Pages (Recommended for Sharing)
1. Fork this repository
2. Go to **Settings** → **Pages**
3. Set source to `main` branch
4. Your site will be live at `https://YOUR_USERNAME.github.io/operation-blackvault/`

---

## 🔍 How It Works

### Phase-by-Phase Breakdown

#### **Phase 1: Reconnaissance (🔍)**
- **What happens**: Attackers research MediCare Hospital staff on LinkedIn
- **Interaction**: View scraped employee profiles and attacker logs
- **Learning point**: Open-source intelligence (OSINT) gathering

#### **Phase 2: Phishing Delivery (📧)**
- **What happens**: Spear-phishing email sent to IT administrator Sarah Chen
- **Interaction**: Click the phishing email to open it, then click the malicious link
- **Learning point**: Social engineering tactics (urgency, authority, spoofed domains)

#### **Phase 3: Infection & Spread (💣)**
- **What happens**: Ransomware deploys and spreads across hospital network
- **Interaction**: Click "Watch Encryption Process" button
- **Visual effect**: Servers turn red (infected) then black (encrypted) with progress bar
- **Learning point**: Lateral movement and encryption techniques

#### **Phase 4: Impact & Ransom (💥)**
- **What happens**: Full ransom note displayed with demands
- **Interaction**: View authentic-looking BlackVault ransom screen
- **Learning point**: Double extortion tactics and real-world consequences

#### **Phase 5: Defense (🛡️)**
- **What happens**: Learn 7 critical countermeasures
- **Interaction**: Check off each defense mechanism to reveal completion message
- **Learning point**: Prevention strategies and security best practices

---

## 🎓 Educational Objectives

Students/viewers will understand:

1. **Attacker Motivation** (WHY)
   - Cybercriminals are driven by pure financial gain
   - Healthcare targets chosen for critical operations and willingness to pay
   - Double extortion maximizes profit (ransom + data sale)

2. **Attack Tactics** (HOW)
   - Social engineering through LinkedIn reconnaissance
   - Spear-phishing with domain spoofing
   - Malware deployment and lateral movement
   - Encryption and data exfiltration

3. **Target Selection** (WHO)
   - Healthcare institutions with weak security
   - Organizations with critical operations (can't afford downtime)
   - Entities with valuable data (medical records = $250+ per record)

4. **Real-World Impact** (SO WHAT)
   - Patient care disruption (surgeries cancelled, ER diversions)
   - Financial losses ($8.2M operational + $2.5M ransom)
   - Regulatory violations (HIPAA fines)
   - Reputation damage and lawsuits

5. **Defense Mechanisms**
   - Security awareness training
   - Multi-factor authentication (MFA)
   - Offline backups (air-gapped)
   - Network segmentation
   - Endpoint Detection & Response (EDR)
   - Email security filters
   - Incident response planning

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and semantic markup |
| **CSS3** | Styling, animations, gradients, responsive design |
| **JavaScript (Vanilla)** | Interactivity, phase transitions, real-time effects |
| **No Frameworks** | Pure vanilla code for maximum compatibility |

### Key Technical Features
- **CSS Grid & Flexbox**: Responsive layouts
- **CSS Animations**: Fade-ins, pulses, glitch effects
- **JavaScript DOM Manipulation**: Dynamic content updates
- **Event Listeners**: Click handlers for interactivity
- **SetInterval/SetTimeout**: Timed animations and logs

---

## 📁 Project Structure

```
operation-blackvault/
│
├── index.html              # Main HTML file (entire simulation)
├── README.md               # This file
```

### Single-File Architecture
The entire simulation is contained in **one HTML file** for:
- ✅ Easy deployment (no build process)
- ✅ Simple hosting (GitHub Pages, any web server)
- ✅ Offline capability (no external dependencies)
- ✅ Quick loading (no HTTP requests for assets)

---

## 📖 Usage

### For Students
1. **Experience the simulation**: Click through all 5 phases
2. **Take notes**: Observe attacker tactics at each stage
3. **Analyze defenses**: Check all countermeasures and understand why each matters
4. **Present**: Use in class presentations or security awareness training

### For Educators
1. **Classroom demonstration**: Project on screen and guide students through
2. **Assignment material**: Have students analyze each phase
3. **Discussion starter**: Use to introduce cybersecurity concepts
4. **Assessment tool**: Quiz students on attack lifecycle and defenses

### For Security Professionals
1. **Awareness training**: Show to non-technical staff
2. **Onboarding material**: Introduce new employees to threats
3. **Customization**: Modify scenario to match your organization
4. **Red team exercises**: Use as template for attack simulations

---

## 📸 Screenshots

### Phase 1: Reconnaissance
<img width="1836" height="952" alt="image" src="https://github.com/user-attachments/assets/9556a1de-d4a5-4c7a-b47b-61d90822b0cb" />
<img width="1799" height="671" alt="image" src="https://github.com/user-attachments/assets/6b6a47db-df79-4ab2-b0c3-ac4a207d47b3" />

*Attackers research targets on LinkedIn and collect emails*

### Phase 2: Phishing Attack
<img width="1275" height="949" alt="image" src="https://github.com/user-attachments/assets/f23b016d-c400-4cc0-a5b9-cae291f39528" />
<img width="1846" height="681" alt="image" src="https://github.com/user-attachments/assets/e04c15f4-1ef6-4ace-adfc-2334fec7ff4d" />
*Convincing spear-phishing email in victim's inbox*

### Phase 3: Live Encryption
<img width="1830" height="835" alt="image" src="https://github.com/user-attachments/assets/27195de5-9b4d-4eff-acdc-424769df4d2f" />
<img width="1830" height="867" alt="image" src="https://github.com/user-attachments/assets/41d2a604-bfce-45a0-bbe4-1b2b8d0c0416" />

*Watch servers get infected and encrypted in real-time*

### Phase 4: Ransom Demand
<img width="1833" height="971" alt="image" src="https://github.com/user-attachments/assets/9454395d-f4ce-4fd0-9e91-770b292fa83b" />
<img width="1835" height="874" alt="image" src="https://github.com/user-attachments/assets/458572a8-41dd-498b-a97a-36bf8e1fdd81" />

*Authentic-looking BlackVault ransomware screen*

### Phase 5: Defense Strategies
<img width="1834" height="963" alt="image" src="https://github.com/user-attachments/assets/4f647c50-a17f-4891-9689-da1766d38bb4" />
*Interactive checklist of 7 critical defenses*

---

## 🎯 Learning Outcomes

After completing this simulation, users will be able to:

- ✅ Identify phishing emails using red flags (urgency, spoofed domains, suspicious links)
- ✅ Explain the ransomware attack lifecycle (reconnaissance → delivery → execution → impact)
- ✅ Understand cybercriminal motivations (financial gain, target selection criteria)
- ✅ Recognize social engineering tactics (authority, fear, urgency)
- ✅ Implement 7+ defense mechanisms to prevent similar attacks
- ✅ Calculate real-world impact (downtime costs, ransom demands, reputation damage)
- ✅ Articulate the importance of security awareness training

---

## 🔐 Security & Ethics

### ⚠️ Important Disclaimers

**This is an EDUCATIONAL simulation with NO real exploits:**
- ❌ No actual malware or hacking tools
- ❌ No real IP addresses or C2 infrastructure
- ❌ No working exploit code
- ❌ Fictional organization (MediCare Hospital Network)
- ❌ Dummy Bitcoin addresses
- ✅ All data is fictitious for learning purposes only

### Ethical Use Policy

✅ **Permitted Uses:**
- Educational demonstrations in classrooms
- Security awareness training for employees
- Cybersecurity course assignments
- Red team exercise templates
- Personal learning and study

❌ **Prohibited Uses:**
- Actual hacking or penetration testing without authorization
- Creating real ransomware or malware
- Distributing malicious code
- Claiming this demonstrates working exploits
- Using to intimidate or threaten organizations

### Responsible Disclosure

If you discover actual security vulnerabilities while studying this project:
1. **DO NOT** exploit them on real systems
2. Follow responsible disclosure practices
3. Report to appropriate security teams
4. Use bug bounty programs if available

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Areas for Improvement
- [ ] Add more attacker types (Nation-State, Insider Threat, Script Kiddies)
- [ ] Create additional artifacts (network diagrams, forensic reports)
- [ ] Improve mobile responsiveness
- [ ] Add sound effects (optional)
- [ ] Translate to other languages
- [ ] Create video walkthrough
- [ ] Add quiz/assessment at the end

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/YourFeatureName
   ```
3. **Commit your changes**
   ```bash
   git commit -m "Add some amazing feature"
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/YourFeatureName
   ```
5. **Open a Pull Request**

### Code Style Guidelines
- Use semantic HTML5 tags
- Follow BEM naming convention for CSS classes
- Write clean, commented JavaScript
- Test on multiple browsers before submitting
- Maintain single-file architecture (unless adding assets)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### What This Means
- ✅ Free to use for personal and commercial projects
- ✅ Free to modify and distribute
- ✅ Attribution appreciated (but not required)
- ❌ No warranty provided

---

## 🙏 Acknowledgments

- **Inspiration**: Real-world ransomware attacks (Colonial Pipeline, Kaseya, JBS Foods)
- **Design**: Modern gradient-based UI inspired by contemporary web design trends
- **Educational Framework**: MITRE ATT&CK Framework for attack taxonomy
- **Security Concepts**: NIST Cybersecurity Framework, OWASP Top 10
- **Course Assignment**: "Portray the Attacker" cybersecurity education project

### Resources Used
- [MITRE ATT&CK](https://attack.mitre.org/) - Attack tactics and techniques
- [OWASP](https://owasp.org/) - Web security guidelines
- [NIST](https://www.nist.gov/cyberframework) - Cybersecurity framework
- [CISA](https://www.cisa.gov/) - Ransomware guidance

---

## 📬 Contact

**Project Maintainer**: [Your Name]
- GitHub: [@YourUsername](https://github.com/NadeemAhmad3)
- Email: nadeemahmad2703@gmail.com
- LinkedIn: [Your Profile](https://www.linkedin.com/in/nadeem-ahmad3/)


---

## 📊 Project Statistics

![GitHub stars](https://img.shields.io/github/stars/YourUsername/operation-blackvault?style=social)
![GitHub forks](https://img.shields.io/github/forks/YourUsername/operation-blackvault?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/YourUsername/operation-blackvault?style=social)

---

## 🗺️ Roadmap

### Version 1.0 (Current)
- [x] Interactive 5-phase attack simulation
- [x] Real-time server infection visualization
- [x] Phishing email interaction
- [x] Ransom note display
- [x] Defense countermeasures checklist

### Version 1.1 (Planned)
- [ ] Add sound effects (optional toggle)
- [ ] Create downloadable PDF report
- [ ] Add "Save Progress" functionality
- [ ] Include quiz/assessment module

### Version 2.0 (Future)
- [ ] Multi-attacker scenarios (Nation-State, Insider Threat)
- [ ] Network diagram visualization
- [ ] Forensic analysis phase
- [ ] Multi-language support

---

## 📚 Additional Resources

### Learn More About Cybersecurity
- [Cybrary](https://www.cybrary.it/) - Free cybersecurity courses
- [SANS Cyber Aces](https://www.cyberaces.org/) - Free tutorials
- [TryHackMe](https://tryhackme.com/) - Hands-on labs
- [HackTheBox](https://www.hackthebox.com/) - Pentesting practice

### Ransomware Protection Guides
- [CISA Ransomware Guide](https://www.cisa.gov/stopransomware)
- [FBI Ransomware Prevention](https://www.fbi.gov/scams-and-safety/common-scams-and-crimes/ransomware)
- [No More Ransom](https://www.nomoreransom.org/) - Free decryption tools

---

<div align="center">

### ⭐ Star this repository if you found it helpful!

**Made with ❤️ for cybersecurity education**

</div>

---

