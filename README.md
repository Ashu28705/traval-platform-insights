# 🌍 AI Travel Map
### Intelligent Travel Insights & Crowd Analysis Platform

AI Travel Map is a Flask-based travel intelligence platform designed to help users explore destinations, understand weather conditions, analyze tourist reviews, and discover estimated crowd trends.

The platform combines web technologies, external APIs, data analysis, and machine learning logic to provide useful insights for smarter travel planning.

---

## ✨ Features

- **User Authentication:** User registration, login, and logout.
- **Destination Exploration:** Browse travel destinations with dedicated destination pages.
- **Weather Information:** Retrieve current weather information using OpenWeatherMap API.
- **Crowd Prediction:** Estimate tourist crowd levels using machine learning logic.
- **Analytics Dashboard:** Visualize travel trends and insights through interactive charts.
- **Review Sentiment Analysis:** Analyze user reviews using keyword-based sentiment analysis.
- **Interactive Visualizations:** Display analytics using Chart.js.
- **Responsive Interface:** Access the platform across desktop, tablet, and mobile devices.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Templates | Jinja2 |
| Backend | Python, Flask |
| Database | MySQL |
| Data Analysis | NumPy, Scikit-learn |
| Visualization | Chart.js |
| APIs | OpenWeatherMap |
| Database Management | phpMyAdmin |
| Development Tools | VS Code, Git, GitHub, XAMPP |

## 📂 Project Structure

```text
traval-platform-insights/
│
├── frontend/
│   ├── static/
│   │   ├── css/
│   │   ├── images/
│   │   └── js/
│   │
│   └── templates/
│       ├── analytics.html
│       ├── dashboard.html
│       ├── explore.html
│       ├── home.html
│       ├── location.html
│       ├── login.html
│       ├── register.html
│       └── reviews.html
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── database/
│   │   └── schema.sql
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── requirements.txt
│
├── docs/
│   ├── architecture.md
│   ├── roadmap.md
│   └── setup.md
│
├── .env.example
├── CONTRIBUTING.md
└── README.md
```

**Note:** The `models/`, `routes/`, `services/`, and `utils/` directories are intended for progressive code organization. Not all modules have been implemented yet.

## 🚀 Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Ashu28705/traval-platform-insights.git
```

```bash
cd traval-platform-insights
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r backend/requirements.txt
```

### 4. Configure MySQL Database

1. Start Apache and MySQL using XAMPP.
2. Open phpMyAdmin at `http://localhost/phpmyadmin`.
3. Create the required database.
4. Import the SQL schema from:

```text
backend/database/schema.sql
```

### 5. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Add your database credentials and API configuration:

```env
SECRET_KEY=your_secret_key

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=travel_insights

OPENWEATHER_API_KEY=your_api_key
```

Make sure the application configuration reads these environment variables. Never commit your actual `.env` file or API keys.

### 6. Run the Application

From the backend directory:

```bash
cd backend
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000
```

## 🧠 How It Works

The platform follows a simple application workflow:

1. Users register or log in to the platform.
2. Users explore destinations and access location information.
3. The Flask backend processes user requests.
4. External APIs provide weather information.
5. Crowd prediction logic estimates tourist activity.
6. Review analysis extracts basic sentiment insights.
7. Chart.js displays analytics through interactive visualizations.

## 📊 Analytics & Insights

The platform focuses on the following analytical areas:

- Estimated tourist crowd levels.
- Seasonal travel trends.
- Monthly travel insights.
- Weather information.
- Review sentiment analysis.
- Destination popularity.

*Note: Crowd predictions are estimates generated using the available prediction logic, not verified real-time visitor counts.*

## 🗺️ Sample Destinations

Explore destinations such as:

- Paris
- Tokyo
- Bali
- Maldives
- Dubai
- London
- Switzerland
- Amsterdam

## 🛣️ Roadmap

The following enhancements are planned for future releases:

- [ ] AI-powered travel chatbot.
- [ ] Personalized destination recommendations.
- [ ] Smart itinerary generation.
- [ ] Advanced crowd forecasting using historical datasets.
- [ ] Interactive travel maps and crowd heatmaps.
- [ ] Hotel and flight recommendation integration.
- [ ] Travel budget estimation.
- [ ] Saved destinations and wishlist functionality.
- [ ] Multi-language support.
- [ ] Improved authentication and account security.
- [ ] Docker and deployment automation.
- [ ] Automated testing and API documentation.

## 🔧 Current Development Status

The repository is undergoing an architectural improvement phase.

Current priorities include:

- Organizing frontend and backend directories.
- Improving Flask application structure.
- Preparing reusable service and route modules.
- Centralizing application configuration.
- Improving database management.
- Strengthening input validation and security.
- Improving project documentation.

Some architectural folders are currently reserved for future implementation. The existing application is still evolving and should not be considered production-ready.

## 🤝 Contributing

Contributions are welcome!

Whether you are a beginner or an experienced developer, you can contribute by improving the interface, fixing bugs, enhancing analytics, or adding new features.

### Contribution Steps

1. Fork this repository.
2. Clone your fork.
3. Create a new feature branch.
4. Make your changes.
5. Commit and push your changes.
6. Open a Pull Request.

```bash
git checkout -b feature/your-feature-name

git add .

git commit -m "Add: your feature description"

git push origin feature/your-feature-name
```

For detailed guidelines, refer to [CONTRIBUTING.md](CONTRIBUTING.md).

## 📚 Documentation

Additional project documentation:

- [Architecture Guide](docs/architecture.md)
- [Setup Guide](docs/setup.md)
- [Development Roadmap](docs/roadmap.md)
- [Contribution Guidelines](CONTRIBUTING.md)

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 👨‍💻 Developer

**Ashutosh Kamboya**

B.Tech – Information and Communication Technology

- GitHub: [@Ashu28705](https://github.com/Ashu28705)
- LinkedIn: [Ashutosh Kamboya](https://www.linkedin.com/in/ashutosh-kamboya/)

---

<div align="center">

### 🌍 Travel Smarter. Explore Better.

**AI Travel Map — Turning Travel Data into Meaningful Insights.**

Built with ❤️ using Python, Flask, and Machine Learning.

⭐ If you find this project useful, consider giving it a star!

</div>
