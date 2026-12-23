# SmartEnergy Lab

## Overview

**SmartEnergy Lab** is an IoT-based energy management system designed to monitor, analyze, and optimize energy consumption in real time. The system collects data from smart meters and simulated IoT devices, providing insights into electricity consumption, solar power generation, battery status, and grid interaction.

The platform processes real-time energy data, generates energy consumption forecasts using machine learning algorithms, and provides intelligent recommendations to improve energy efficiency and reduce electricity costs.

## Key Features

- **Real-Time Monitoring:** Tracks electricity consumption, solar generation, battery charge levels, and grid power exchange.
- **Energy Forecasting:** Uses LightGBM machine learning models to predict energy consumption for 24 hours, 7 days, and one month.
- **Smart Recommendations:** Analyzes energy data and forecasts to suggest ways to optimize energy usage.
- **Notifications:** Alerts users about high energy consumption, low battery levels, energy surpluses, and deficits.
- **IoT Integration:** Collects and processes data from IoT devices using the MQTT protocol.
- **Data Visualization:** Provides dashboards and historical data analysis.
- **WebSocket Communication:** Delivers real-time updates to the frontend.

## Technology Stack

### Backend
- Python 3.11
- FastAPI
- SQLAlchemy
- PostgreSQL
- MQTT
- WebSocket

### Frontend
- React
- TypeScript

### Machine Learning and Data Processing
- LightGBM
- Pandas
- NumPy
- Scikit-learn
- Joblib

### IoT and Infrastructure
- HiveMQ MQTT Broker
- Wokwi (IoT device simulation)
- Docker
- Docker Compose

## Architecture

The system consists of several interconnected components:

1. **IoT Devices:** Simulate energy meters, solar panels, and battery systems.
2. **MQTT Broker:** HiveMQ handles communication and data exchange between IoT devices and the backend.
3. **Backend:** FastAPI processes incoming data, manages business logic, generates forecasts, and provides API endpoints.
4. **Database:** PostgreSQL stores user information, historical measurements, notifications, and recommendations.
5. **Frontend:** React provides the user interface for monitoring energy consumption and managing the system.
6. **Machine Learning:** LightGBM models analyze historical data and generate energy consumption forecasts.

## Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Python 3.11
- Node.js and npm
- Docker and Docker Compose
- Git

### 1. Clone the repository

```bash
git clone <repository-url>
cd SmartEnergy-Lab
```

### 2. Configure environment variables

Create a `.env` file in the project root (or in the directory expected by Docker Compose) and configure the required database and MQTT connection settings.

Use the project's `.env.example` file as a reference, if available.

### 3. Run with Docker Compose

Build and start the application:

```bash
docker compose up --build
```

To run the containers in the background:

```bash
docker compose up -d --build
```

To stop the application:

```bash
docker compose down
```

### 4. Run the frontend separately (development)

Navigate to the frontend directory:

```bash
cd frontend
npm install
npm run dev
```

### 5. Run the backend separately (development)

Create and activate a Python virtual environment:

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI application using the project's configured entry point:

```bash
uvicorn main:app --reload
```

*Note: The backend entry-point module and working directory must match the actual project structure.*

## Project Goal

The main goal of SmartEnergy Lab is to make energy management more efficient, intelligent, and accessible by combining IoT technologies, real-time data processing, and machine learning.
