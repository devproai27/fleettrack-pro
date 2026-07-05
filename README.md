# FleetTrack Pro

Real-time vehicle tracking, maintenance scheduling, and logistics management system for fleet operations.

## Tech Stack
- **Backend:** Python + Django
- **Frontend:** ReactJS
- **Database:** MySQL

## Features
- Real-time GPS tracking
- Vehicle maintenance scheduling
- Route optimization
- Fuel consumption monitoring
- Driver performance analytics
- Geofencing alerts
- Vehicle health diagnostics
- Trip history and reports
- Mobile-responsive dashboard
- Integration with IoT devices

## Getting Started

### Prerequisites
- Python 3.9+
- MySQL 8.0+
- Node.js v16+
- pip and npm

### Installation

```bash
# Clone the repository
git clone https://github.com/devproai27/fleettrack-pro.git
cd fleettrack-pro

# Install backend dependencies
cd backend
pip install -r requirements.txt

# Install frontend dependencies
cd ../frontend
npm install
```

### Configuration

1. Create `.env` file in backend directory
2. Configure MySQL database connection
3. Set API keys for GPS/location services

### Running the Application

```bash
# Start backend server
cd backend
python manage.py runserver

# Start frontend (in another terminal)
cd frontend
npm start
```

## Project Structure

```
fleettrack-pro/
├── backend/
│   ├── apps/
│   ├── migrations/
│   ├── settings.py
│   └── urls.py
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── package.json
└── docs/
```

## Key Features

### Real-time Tracking
- Live GPS location of all vehicles
- Speed and direction monitoring
- Arrival/departure notifications

### Maintenance Management
- Preventive maintenance scheduling
- Service history tracking
- Maintenance cost reports

### Analytics Dashboard
- Driver performance metrics
- Vehicle utilization reports
- Fuel consumption analysis
- Route efficiency analysis

## Project Presentation

A sample project presentation for **Fleet Management 5** is available in `docs/presentation/`:

- **[Interactive slides](docs/presentation/index.html)** — Open in a browser (arrow keys to navigate)
- **[Markdown source](docs/presentation/PRESENTATION.md)** — 17 slides; import into PowerPoint, Google Slides, or Marp

## API Documentation

API documentation available at `http://localhost:8000/api/docs`

## Contributing

Please read CONTRIBUTING.md for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
