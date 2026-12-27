# DNS Query Visualizer

## Network Traffic Monitoring and Geographical Visualization

### Project Overview

DNS Query Visualizer is a Python-based network monitoring project designed to capture and analyze DNS (Domain Name System) queries. It helps users understand DNS traffic by displaying queried domain names, analyzing network activity, and visualizing geographical information about IP addresses.

The project provides a simple web-based dashboard to make DNS traffic analysis easier and more understandable.

### Objectives

- Capture and monitor DNS queries from network traffic.
- Identify domain names requested by devices.
- Analyze DNS traffic and identify frequently queried domains.
- Visualize available IP geolocation information on a map.
- Present network activity through a web-based dashboard.

### Features

- **DNS Traffic Monitoring:** Captures DNS packets using Python and Scapy.
- **Domain Analysis:** Identifies and analyzes domain names from DNS queries.
- **IP Geolocation:** Displays geographical information for IP addresses when available.
- **Interactive Map:** Uses Folium to visualize geographical information.
- **Data Analysis:** Uses Pandas and Matplotlib for organizing and analyzing DNS data.
- **Web Dashboard:** Uses Flask to display network monitoring information.

### Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Scapy | DNS packet capturing and analysis |
| Flask | Web-based dashboard |
| Folium | Interactive geographical map |
| Pandas | Data handling and analysis |
| Matplotlib | Data visualization |
| HTML and CSS | Dashboard design |

### Project Structure

```text
DNS-Query-Visualizer/
│
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── map.html
├── data/
│   └── dns_logs.csv
└── README.md
```

Note: This is a suggested project structure. Modify it according to the files in your actual repository.

### Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/yourusername/DNS-Query-Visualizer.git
```

**2. Navigate to the project directory**

```bash
cd DNS-Query-Visualizer
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

If you do not have a requirements file, install the libraries using:

```bash
pip install scapy flask folium pandas matplotlib
```

**4. Run the application**

```bash
python app.py
```

**5. Open the dashboard**

Open your browser and visit:

```text
http://127.0.0.1:5000
```

### Working Principle

1. The application captures DNS packets from the selected network interface.
2. Scapy analyzes the captured packets and extracts DNS query information.
3. The collected information is processed and organized for analysis.
4. IP address information is used for geographical visualization when available.
5. Flask displays the processed information through a web-based dashboard.
6. Users can view DNS activity and available geographical information.

### Applications

- Network traffic monitoring.
- DNS query analysis.
- Basic cybersecurity learning.
- Understanding domain name resolution.
- Educational network analysis and visualization.

### Security and Privacy

This project is intended for educational and authorized network monitoring purposes. Always obtain permission before capturing or analyzing traffic on a network.

IP geolocation provides an approximate location and should not be treated as an exact physical location.

