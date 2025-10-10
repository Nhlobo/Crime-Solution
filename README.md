# 🥷 Crime Solution — Ninjas Programmers  
### VUT Internal Hackathon Project

> *Empowering Communities. Supporting Justice.*  
> **Team:** Ninjas Programmers  

---

## 🚀 Overview
**Crime Solution** is a hackathon web app prototype designed to help citizens, law enforcement, NGOs, and community watch groups work together for safer communities.  

For the **VUT Internal Hackathon**, this project is built as a **front-end demo only** using:
- **HTML**
- **CSS**
- **JavaScript**

The app demonstrates the **user experience**, **UI flow**, and **security-first system design** — without exposing or connecting to any real backend services.

---

## 🧠 Concept & Vision
The vision behind Crime Solution is to create a **secure, transparent, and collaborative** platform for incident reporting and response.

Our long-term plan (post-hackathon) includes:
- Backend hosted securely on **Render**
- Database on **Supabase** with **Row Level Security (RLS)**
- Environment variables hidden and managed on the server
- Secure communication between client, backend, and database via **Fetch API**  
*(none of this is active in the public demo for safety reasons)*

---

## 🧩 Hackathon Demo (Safe & Public)
This demo focuses purely on **front-end experience** and **system flow** — no secrets, no live endpoints.

**Includes:**
- Fully responsive UI  
- Registration and login mockups  
- Role-based registration pages (Citizen, Police, NGO, Watch)  
- Report submission page  
- Camera & geolocation demo (client-side only)
- About and Mission sections  

**Does not include:**
- Real API calls  
- Live authentication  
- Real database or network communication  

All interactions are simulated on the client for judging and demonstration purposes.

---

## 🛠️ Tech Stack
**Front-End (Hackathon Demo)**
- HTML5 (semantic and accessible markup)
- CSS3 (custom design system + responsive grid)
- JavaScript (client logic, simulated fetch flows)

**Planned (Post-Hackathon)**
- Backend: Node.js / Express (hosted on Render)
- Database: Supabase (PostgreSQL with RLS)
- Hosting: GitHub Pages
- Secure secret management: Render Environment Variables + GitHub Secrets

---

## 🧱 Project Structure
```

/
├─ index.html
├─ css/
│  └─ styles.css
├─ js/
│  └─ app.js
├─ assets/
│  └─ images/
├─ docs/
│  └─ team-profile.pdf
├─ .gitignore
└─ README.md

````

---

## 🧰 Environment Setup (For Future Integration)
All secrets and private keys are kept **off this repository**.  
For production development, use environment variables stored securely in your hosting platform.

**Example (Safe Placeholder Only)**
```bash
# .env.example
API_BASE_URL=https://<your-secure-backend-url>
SUPABASE_URL=https://<your-project>.supabase.co
SUPABASE_ANON_KEY=<public-placeholder>
````

> ⚠️ Never store or commit real keys, tokens, or service credentials in public repositories.

---

## 🔒 Security Commitment

We take security seriously — even during hackathons.
The following principles guide this project:

1. **No hardcoded secrets** — ever.
2. **RLS policies** protect user-specific data in Supabase (planned).
3. **All API secrets stay server-side**, not in front-end code.
4. **HTTPS only** for all real integrations (future).
5. **User privacy first** — no real PII used in demos.

---

## 💻 Running the Demo Locally

To view the demo on your machine:

```bash
# Clone repository
git clone https://github.com/<your-username>/crime-solution.git
cd crime-solution

# Run a local server (Python example)
python -m http.server 8000

# Visit in browser
http://localhost:8000
```

> The demo runs fully offline — no backend required.

---

## ☁️ Deployment

* The front-end demo is hosted on **GitHub Pages**.
* Future versions will connect securely to a backend hosted on **Render**.
* Secrets and credentials will be managed using **environment variables**, never hardcoded.

---

## 🧩 System Design (Planned Future Integration)

* **Frontend (GitHub Pages)** → calls → **Backend API (Render)**
* **Backend (Render)** → securely connects → **Database (Supabase)**
* **Database (Supabase)** → enforces → **RLS security policies**

All communication uses HTTPS, token-based authentication, and restricted API roles.

---

## 🧑‍💻 Team Ninjas Programmers

* A focused group of VUT innovators working towards **smart community safety**.
* Team profile and details included in the documentation folder.

---

## 📜 License

MIT License — free to use, modify, and expand with proper attribution.

---

## 🏁 Hackathon Pitch Summary

> *Crime Solution empowers citizens, strengthens law enforcement, and builds trust in community safety through digital innovation — securely and ethically.*

Built with passion by **Ninjas Programmers** for the **VUT Internal Hackathon** 🥷🔥

```
```
