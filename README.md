<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:0ea5e9&height=180&section=header&text=Music-Recommendation&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="Music-Recommendation Banner" /></p>

<p align="center">
  <a href="https://github.com/xn-coder/Music-Recommendation/stats/participation"><img src="https://img.shields.io/github/xn-coder/Music-Recommendation?style=for-the-badge&label=Repo%20Stats" alt="GitHub Repo Stats" /></a>
  <img src="https://img.shields.io/github/languages/top/xn-coder/Music-Recommendation?style=for-the-badge&label=Top%20Lang" alt="Top Language" />
  <img src="https://img.shields.io/github/license/xn-coder/Music-Recommendation?style=for-the-badge" alt="License" />
  <img src="https://img.shields.io/github/commit-activity/m/xn-coder/Music-Recommendation?style=for-the-badge&label=Activity" alt="Commit Activity" />
</p>

# Music Recommendation System

A **Full-Stack Web Application** built with Django that delivers personalized music recommendations using machine learning and Spotify API integration.

## 📖 Overview

The application functions as a music recommendation engine that leverages collaborative filtering with song similarity matrices to recommend songs based on user input. It integrates with the Spotify API to fetch album cover art and features a complete user authentication system for personalized experiences.

## 🛠 Tech Stack

<div align="center">

| Category | Technologies |
|----------|-------------|
| **Backend** | Django 5.0.4 |
| **Machine Learning** | scikit-learn, pandas, numpy, nltk |
| **API Integrations** | spotipy (Spotify API) |
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap 4, Font Awesome |
| **Utilities** | pickle, streamlit |

</div>

## 📁 Project Structure

```mermaid
graph TD
    manage.py -->|Django Entry| music
    music -->|Settings| music/settings.py
    music -->|URL Routing| music/urls.py
    music -->|WSGI/ASGI| music/wsgi.py
    music -->|App| home
    home -->|Views| home/views.py
    home -->|Templates| home/templates
    home -->|Models| home/models.py
    home -->|Tests| home/tests.py
    home -->|Admin| home/admin.py
    static -->|Assets| static/img
    static -->|CSS| static/css
    static -->|JS| static/js
    static -->|Bootstrap| static/bootstrap
    static -->|Font Awesome| static/font-awesome
    
    style manage.py fill:#f9f,stroke:#333,stroke-width:2px
    style music fill:#bbdefb,stroke:#333,stroke-width:2px
    style home fill:#c8e6c9,stroke:#333,stroke-width:2px
    style static fill:#fff9c4,stroke:#333,stroke-width:2px
```

### Directory Layout

```
Music-Recommendation/
├── manage.py                  # Django CLI entry point
├── requirements.txt           # Python dependencies
├── setup.txt                  # Installation instructions
├── Model Training.ipynb       # ML model training notebook
├── music/                     # Django project package
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py           # Django settings
│   ├── urls.py               # URL routing
│   └── wsgi.py
├── home/                      # Django application
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations/
│   ├── models.py             # Empty (no DB models)
│   ├── tests.py
│   ├── views.py              # Core application logic
│   └── templates/            # 6 HTML files
├── static/                    # Assets
│   ├── css/                  # style.css, explore.css, signup.css
│   ├── js/                   # script.js
│   ├── bootstrap/            # Bootstrap 4 framework
│   ├── font-awesome/         # Icon library
│   └── img/                  # Background images, logos, UI assets
│       ├── guitar.png
│       ├── guitar2.jpg
│       ├── logo.png
│       ├── event/onTheRoadAgain.jpg
│       ├── about-bg.jpg
│       ├── background.jpg
│       ├── contact-bg.jpg
│       ├── dear.jpg
│       ├── ear-piece.png
│       ├── event-bg.jpg
│       └── footer-bg.jpg
```

## ⚙️ Installation & Setup

### Prerequisites

```bash
# Clone the repository
git clone https://github.com/xn-coder/Music-Recommendation.git
cd Music-Recommendation

# Install Python dependencies
pip install -r requirements.txt

# Ensure model files exist in static/
# The pickled files (df.pkl, similarity.pkl) should be in static/
```

### Environment Configuration

The application requires Spotify API credentials. These are currently **hardcoded** in `home/views.py`:

```python
CLIENT_ID = "70a9fb89662f4dac8d07321b259eaad7"
CLIENT_SECRET = "4d6710460d764fbbb8d8753dc094d131"
```

> **Note**: For production, consider moving these to environment variables or Django's `python-decouple`/`django-environ`.

### Running the Application

```bash
python manage.py runserver
```

Access the application at: **http://127.0.0.1:8000/**

### Available Endpoints

| Endpoint | Description |
|----------|-------------|
| `/` | Home page - music catalog exploration |
| `/explore/` | Browse available songs |
| `/recommend/` | Get song recommendations (POST) |
| `/register/` | User registration |
| `/login/` | User login |
| `/logout/` | User logout |

## 🎵 How It Works

### Recommendation Workflow

1. **User Input**: User selects a song from the catalog and clicks "Show Recommendation"
2. **Similarity Lookup**: Backend finds the song index in the pickled dataframe and retrieves top 5 similar songs from the similarity matrix
3. **Spotify Integration**: For each recommended song, the system queries the Spotify API via `spotipy` to fetch album cover art
4. **JSON Response**: Recommendations returned as JSON with song details and album art URLs
5. **Frontend Rendering**: JavaScript renders recommendation cards with album art and song information

### Core ML Components

- **Collaborative Filtering**: Uses song similarity matrices for recommendations
- **Text Processing**: `nltk` for preprocessing song metadata
- **Model Serialization**: `pickle` for saving/loading the similarity matrix and song dataframe

## 📊 Repository Statistics

| Metric | Value |
|--------|-------|
| **Primary Language** | Python (14.0%) |
| **Notebook Usage** | Jupyter Notebook (28.0%) |
| **Markup Languages** | HTML (31.2%), CSS (26.8%) |
| **License** | [Specify if applicable] |

## 🚀 Features

- **Personalized Recommendations**: Collaborative filtering based song suggestions
- **Spotify Album Art**: Automatic album cover fetching via Spotify API
- **User Authentication**: Complete registration and login system
- **Music Catalog**: Browse and explore available songs
- **Responsive Design**: Mobile-friendly interface with Bootstrap 4

## 🛠 Development

### Project Commands

| Command | Description |
|---------|-------------|
| `python manage.py runserver` | Start Django development server |
| `python manage.py test home` | Run test suite (currently empty) |
| `python manage.py createsuperuser` | Create admin user |

### Frontend Assets

The project includes extensive static assets:

- **Images**: `static/img/` contains guitar images, logos, background images, and event photos
- **CSS**: Custom styles in `static/css/` (style.css, explore.css, signup.css)
- **JavaScript**: `static/js/script.js` handles recommendation fetching
- **Bootstrap 4**: Framework CSS and JS components
- **Font Awesome**: Icon library for UI enhancement

## 📝 Notes

- The application requires pickled model files (`df.pkl`, `similarity.pkl`) in the `static/` directory
- These models are presumably generated from `Model Training.ipynb` (not included in repository)
- Spotify API credentials are hardcoded; consider environment variable configuration for production deployment
- No database models defined - all data loaded from pickled files at runtime

## 📄 License

<!-- License information would go here if specified -->

---

*Generated with ❤️ for the Music Recommendation System*
<div align="center">
  <a href="https://github.com/xn-coder/Music-Recommendation"><img src="https://img.shields.io/badge/GitHub-xn-coder/Music-Recommendation-black?style=for-the-badge&logo=github" alt="GitHub Repository"></a>
</div>

<!-- readme-builder:fingerprint=030a20e1c57f6e99 -->
