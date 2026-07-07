LogSentinel - Log Analysis and Anomaly Detection System

Overview
LogSentinel is a web-based security monitoring application that analyzes system and web server logs to detect suspicious activities and security threats.

The system automatically identifies anomalies such as:
- Brute force login attempts
- Request flooding attacks
- Suspicious user agents
- After-hours access attempts

Results are displayed through an interactive dashboard with charts and security insights.

Features

Log Analysis
- Parses log files automatically
- Extracts useful security information
- Supports access and authentication logs

Threat Detection
- Brute force attack detection
- Flood attack detection
- Suspicious user agent identification
- After-hours access monitoring
Dashboard
- Interactive charts
- Security statistics
- Visual anomaly reports

 Reporting
- Security event summaries
- Log analysis reports
- Actionable security findings

Technologies Used

- Python
- Flask
- SQLite
- Pandas
- Regular Expressions (Regex)
- HTML
- CSS
- JavaScript
- Chart.js
 Project Structure

logsentinel/
├── app.py
├── db.py
├── detector.py
├── parser.py
├── requirements.txt
├── sample_logs/
├── static/
├── templates/
└── uploads/
```

Installation

1. Clone the repository

bash
git clone https://github.com/onalena/Log-analysis-and-anomaly-detection-system.git

2. Open the project directory
bash
cd Log-analysis-and-anomaly-detection-system

3. Install dependencies
bash
pip install -r requirements.txt

4. Run the application
bash
python app.py

5. Open your browser
http://127.0.0.1:5000
Future Improvements

- Machine learning anomaly detection
- Email alerts
- Real-time monitoring
- Threat intelligence integration
- Advanced reporting

Author
Onalena Log-analysis-and-anomaly-detection-system
 detects anomalies(brute force 04 ,floods, suspicious user agents ,after hours access)and visualizes findings on the interactive chart.js dashboard 
