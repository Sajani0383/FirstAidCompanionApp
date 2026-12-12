# 🩹 First Aid Companion – Emergency Guide App

**Developed by:**  
Sajani G  
S. Kavynaya  
R.R. Monish Raj  
Anoop J.S  

**Institution:**  
SRM Institute of Science and Technology  

---

## 🖥️ Overview
**First Aid Companion** is a **Java Swing desktop application** built with **NetBeans** (Ant project) and **SQLite** (via the `sqlite-jdbc` driver).  
After a login screen, it lets the user look up **step-by-step first aid instructions** for common emergencies (such as burns, cuts and fever), call emergency numbers, keep a personal medical record and family contacts, and open a list of Chennai hospitals in the web browser.

### What the app does
- **Login:** a simple login screen. Credentials are checked against a fixed username/password in the code (no user database).
- **Symptom checker:** the user types a symptom; the instruction text is read from the local SQLite database `resources/firstaid.db` (table `symptoms`). If an illustration exists in `images/` (burn, cut, fever, fracture, snake bite, headache, choking, nosebleed), it is shown next to the instructions.
- **Emergency help:** buttons to dial **108** (ambulance) and **100** (police) through the operating system's `tel:` handler, plus links to the medical record and family contacts screens.
- **My Medical Record:** a form (name, contact, address, blood group, medical history) saved to and loaded from a plain text file, `medical_record.txt`, in the working directory.
- **Family / Emergency Contacts:** a table of contacts (name, number, relation, address) that can be added, deleted and saved to `family_contacts.txt` (comma-separated, one contact per line).
- **Nearby Hospitals:** see below.

### Hospitals and maps
- `HospitalScreen.java` shows a **fixed, hard-coded list of eight Chennai hospitals** (name and phone number). Each entry has a **Call** button (opens a `tel:` link via `Desktop.browse`) and a **View Map** button that opens a **Google Maps search URL** for that hospital in the default web browser.
- The **Find Current Nearby Hospitals** button opens the Google Maps search `hospitals near me` in the browser; the browser/Google Maps decides the location.
- `LocationService.java` is only a **placeholder**: `getCurrentLocation()` returns the fixed text `"Chennai, India (sample)"`. The app does **not** detect the device location and makes no API calls; it only opens links in the browser.

---

## 🧩 Modules
1. **Login Module:** simple username/password check before entering the app.  
2. **Symptom / Instruction Module:** looks up first aid instructions in SQLite and shows an illustration where available.  
3. **Emergency Module:** call ambulance (108) or police (100), my medical record, family contacts.  
4. **Hospital Module:** list of Chennai hospitals with call and Google Maps links.  

---

## ⚙️ Technologies Used
| Layer | Software/Tool | Notes |
|--------|----------------|------------|
| UI | Java Swing (`javax.swing`, `java.awt`) | Screens switched by `MainFrame` |
| Backend | Core Java (OOP) | `models`, `services` and `ui` packages |
| Database | SQLite via `sqlite-jdbc` 3.50.3.0 (JDBC) | `resources/firstaid.db`, table `symptoms` |
| File storage | Plain text files | `medical_record.txt`, `family_contacts.txt` |
| External links | `java.awt.Desktop` | Opens Google Maps URLs and `tel:` links |
| IDE / Build | NetBeans, Apache Ant | `build.xml`, `nbproject/` |

---

## ▶️ How to Run
1. Install **JDK 17 or newer** and **NetBeans**.
2. In NetBeans choose **File → Open Project** and select this project folder.
3. Click **Run** (or press F6).
4. Log in with the demo account: **username `admin`, password `1234`**.

The `lib/` folder already contains the SQLite driver (`sqlite-jdbc-3.50.3.0.jar`), so no extra download is needed. Run the app from the project root so the relative paths (`resources/firstaid.db`, `images/`, `medical_record.txt`, `family_contacts.txt`) are found. The two `.txt` files in the repository contain **sample data only**.

---

## 🎯 Objective
To help people take correct and immediate action during medical emergencies through a simple, accessible desktop app that works with local data.

---

## 🌐 Future Scope
- Voice-guided and AI-driven first aid support  
- Multilingual accessibility  
- Wearable device integration for accident detection  
- Collaboration with hospitals and Red Cross

---

## 🏁 Conclusion
**First Aid Companion** bridges the gap between **accident and hospital care**,  
reduces panic, and ensures quick and correct response in emergencies.

> “Your pocket emergency guide for critical moments.”

---
