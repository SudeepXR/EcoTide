# 🌊 EcoTide  
### Intelligent Floating System for Water Monitoring & Rejuvenation

---

## 📌 Overview  
EcoTide is an automated, floating, sensor-based embedded system designed to **monitor and restore contaminated water bodies in real time**.  

Unlike traditional stationary or manual testing methods, EcoTide moves across water surfaces, enabling **wide-area data collection** and **dynamic environmental monitoring**. It not only detects pollution but also **actively works to reverse it** using a closed-loop biological treatment system.

---

## 🚀 Features  
- Real-time water quality monitoring  
- Water Quality Index (WQI) computation  
- Autonomous floating navigation  
- Multi-parameter sensing (pH, turbidity, TDS, temperature, MQ135 gas detection)  
- Closed-loop pollution detection and automated treatment  
- IoT-enabled remote monitoring via web dashboard  

---

## 🛠️ Tech Stack  

### Hardware  
- ESP32 Microcontroller  
- Arduino-based sensor interfacing  
- pH Sensor  
- Turbidity Sensor  
- TDS Sensor  
- Temperature Sensor  
- MQ135 Gas Sensor  
- DC Motors  
- Motor Driver Module  
- Relay Module  
- Peristaltic Pump  
- Floating Platform  

### Software  
- Embedded C / C++  
- Arduino IDE  

### Web & IoT  
- HTML, CSS, JavaScript  
- Wi-Fi (ESP32)  
- Web Dashboard for real-time monitoring  

---

## ⚙️ How It Works  

1. Sensors continuously collect water quality data  
2. ESP32 processes the data and computes the Water Quality Index (WQI)  
3. Data is transmitted to a real-time web dashboard via Wi-Fi  
4. If WQI drops below a safe threshold:  
   - Relay activates the peristaltic pump  
   - Nualgi solution is dispensed into the water  
5. Biological restoration begins through diatom growth  

---

## 🌱 Impact  

- Improves dissolved oxygen levels  
- Reduces organic pollutants  
- Suppresses harmful algal blooms  
- Restores aquatic biodiversity  
- Enhances water clarity and reduces odor  

---

## 🧪 Applications  

- Urban lakes  
- Reservoirs  
- Industrial water bodies  
- Community water conservation projects  

---

## 🏆 Achievements  

- Built a working prototype integrating monitoring and treatment  
- Implemented real-time WQI computation  
- Developed a closed-loop intelligent restoration system  
- Integrated biological solution for sustainable remediation  

---

## 📚 Learnings  

- Embedded systems and sensor integration  
- IoT communication and real-time dashboards  
- Environmental science and ecosystem restoration  
- Interdisciplinary system design  

---

## 🔮 Future Scope  

- GPS-based autonomous navigation  
- AI-based predictive water quality analysis  
- Solar-powered system for long-term deployment  
- Multi-device coordination for large-scale monitoring  
- Enhanced dashboard with analytics and alerts

---

## 📁 Project Structure  

```
Boat_project/
├── server.py                 # FastAPI backend server
└── static/
    ├── index.html            # Web dashboard UI
    ├── script.js             # Frontend logic & API integration
    └── styles.css            # Dashboard styling
```

---

## 💻 Implementation Overview  

### Backend (server.py)  
- **Framework:** FastAPI  
- **Database:** SQLite  
- **Functionality:**
  - RESTful API endpoints for monitoring control  
  - Stores sensor readings with averages  
  - Computes Water Quality Index (WQI)  
  - CORS support for cross-origin requests  

**Key Endpoints:**
- `POST /monitor/start` - Start monitoring  
- `POST /monitor/stop` - Stop/pause monitoring  
- `GET /monitor/status` - Get current monitoring status  
- `GET /report` - Generate PDF reports with location data  

**Sensor Parameters Tracked:**
- Temperature (°C)  
- pH Level  
- Total Dissolved Solids (TDS)  
- Turbidity  
- Ammonia (NH3)  
- Water Quality Index (WQI)  

### Frontend (HTML, CSS, JavaScript)  
- **Dashboard Name:** AquaSense  
- **Features:**
  - Real-time sensor data visualization  
  - Interactive charts using Chart.js  
  - Backend connection status indicator  
  - Monitoring control buttons  
  - PDF report generation with location details  
  - Responsive dark-themed design  
  - Live updating (2-second intervals)  

---

## 🚀 Getting Started  

### Prerequisites  
- Python 3.7+  
- pip (Python package manager)  

### Installation  

1. **Clone or navigate to the project:**
   ```bash
   cd Boat_project
   ```

2. **Install dependencies:**
   ```bash
   pip install fastapi uvicorn sqlalchemy fpdf2 python-multipart
   ```

### Running the Project  

1. **Start the backend server:**
   ```bash
   python server.py
   ```
   The server runs on `http://localhost:8000`

2. **Open the dashboard:**
   - Open your web browser and navigate to `http://localhost:8000/static/index.html`
   - Or serve via a local web server for production deployment

### API Configuration  

In `script.js`, update the API endpoint if running on a different server:
```javascript
const API_BASE = "http://localhost:8000"; // Change this as needed
```

---

## 📊 Dashboard Features  

- **Real-time Monitoring:** Live sensor data with automatic updates  
- **Water Quality Index:** Color-coded WQI status (Excellent → Very Poor)  
- **Historical Charts:** Visual trends for all sensor parameters  
- **Monitoring Controls:** Start/pause data collection from the UI  
- **Report Generation:** Export water quality data as PDF with location info  
- **Status Indicators:** Backend connectivity and monitoring status  
- **Reading Counter:** Track total sensor readings collected  

---

## 🗄️ Database Schema  

Sensor data is stored in SQLite with the following structure:
- ID (Primary Key)  
- Temperature & Average  
- pH & Average  
- TDS & Average  
- Turbidity & Average  
- NH3 & Average  
- WQI Score & Quality Status  
- Total Reading Count  

---

## 🔧 Customization  

### Adjusting Update Interval  
In `script.js`, modify:
```javascript
const UPDATE_INTERVAL = 2000; // milliseconds
```

### Adding New Sensor Parameters  
1. Add column to `SensorTable` in `server.py`  
2. Create UI card in `index.html`  
3. Add corresponding data binding in `script.js`  
4. Update styles in `styles.css`  

### Changing Dashboard Theme  
Modify CSS variables in `styles.css` (`:root` section) for colors, fonts, and styling  

