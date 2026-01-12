# ⚡ EV-Monitor: Intelligent Power Station Dashboard

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Status](https://img.shields.io/badge/Status-Prototype-orange.svg)]()

**EV-Monitor** is a high-performance, real-time analytics dashboard designed to monitor and manage Electric Vehicle (EV) charging infrastructure. Specifically tailored for urban environments like Coimbatore, this prototype provides actionable insights into power consumption, station availability, and charger distribution.

---

## 🚀 Key Features

- **📊 Real-Time Analytics**: Monitor active stations, current grid load, and total sessions at a glance.
- **🗺️ Interactive Station Mapping**: Visualize station density and availability across the city.
- **📈 Dynamic Usage Trends**: Track power consumption patterns with interactive charts (Day/Week/Month views).
- **📋 Detailed Station Health**: Live status tracking (Available, Busy, Offline) with per-station power rating and usage percentage.
- **⚡ Charger Distribution**: Categorized breakdown of connector types (Type 2, CCS, CHAdeMO).
- **🔎 Smart Search & Filtering**: Instantly find stations by name or location and filter by operational status.

---

## 🛠️ Technology Stack

| Category | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Custom Grid/Flexbox) |
| **Scripting** | Vanilla JavaScript (ES6+) |
| **Data Visualization** | [Chart.js](https://www.chartjs.org/) |
| **Time Manipulation** | [Moment.js](https://momentjs.com/) |
| **Utility** | [Lodash](https://lodash.com/) |
| **Data Format** | CSV |

---

## 📦 Installation & Setup

Since this is a lightweight prototype, it requires no backend installation.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ev-monitor.git
   cd ev-monitor
   ```

2. **Open the application:**
   Simply open `app.html` in any modern web browser.

   *Alternatively, use a local server for the best experience (recommended):*
   ```bash
   # If you have Python
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000/app.html`.

---

## 🚦 How It Works

1.  **Dashboard Overview**: The top stats grid provides an immediate pulse of the entire network.
2.  **Tracking Load**: The "Power Usage Over Time" chart uses synthetic data generation to simulate peak morning and evening charging hours.
3.  **Station Management**: Use the status table to identify high-traffic stations or those requiring maintenance (Offline status).
4.  **Scaling**: The architecture is designed to easily swap mock data with live API endpoints.

---

## 📂 Project Structure

```text
EV-Monitor/
├── app.html              # Main application entry point
├── th.jpeg               # Visual map asset
├── ev_power_station_...  # Sample charging session data
└── README.md             # Project documentation
```

---

## 🔮 Roadmap

- [ ] **Live API Integration**: Connect to real OCPP (Open Charge Point Protocol) backends.
- [ ] **Predictive Analytics**: Implement ML models to forecast peak demand.
- [ ] **User Auth**: Add multi-role access (Admin/Operator).
- [ ] **Mobile App**: Develop a PWA for field technicians.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 📧 Contact

**Project Lead** - [@thareesharts](https://github.com/thareesharts-ctrl)

Project Link: [https://github.com/thareesharts-ctrl/EV-Monitor](https://github.com/thareesharts-ctrl/EV-Monitor)

---
*Built with ❤️ for a Greener Future.*
