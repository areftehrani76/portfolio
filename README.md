# Portfolio Project

A personal portfolio website built with [Flask](https://flask.palletsprojects.com/).

## Features

- Home page
- About page
- Projects page
- Contact page
- Clean, responsive templates

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Create and activate a virtual environment:

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the app:

```bash
python app.py
```

5. Open your browser at `http://127.0.0.1:5000`

## Project Structure

```
portfolio/
├── app.py              # Flask application entry point
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
├── .gitignore          # Git ignore rules
└── templates/          # HTML templates
    ├── index.html
    ├── about.html
    ├── projects.html
    └── contact.html
```

## Deployment

You can deploy this Flask app to platforms like Render, Railway, Fly.io, PythonAnywhere, or Heroku.

## License

MIT
