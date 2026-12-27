# Massawa Digital City Passport

## Overview

The Massawa Digital City Passport is a web-based architectural heritage documentation platform developed as part of an independent software development consultancy supporting a master's thesis in architecture.

The application provides an interactive digital representation of Massawa's architectural and urban heritage, organizing historical, architectural, environmental, social, economic and technical information into a structured and navigable platform.

The platform translates architectural research, visual documentation and heritage assessment materials into an accessible digital information system.

## Key Features

- **City Passport:** Documentation of urban history, architectural characteristics, cultural values, environmental conditions and urban infrastructure.
- **Building Passport:** Structured representation of individual buildings, architectural characteristics and heritage assessments.
- **Architectural Elements:** Documentation of architectural components and their associated characteristics.
- **Material Passport:** Organization and presentation of architectural material information.
- **Hierarchical Content Organization:** Structured navigation across multiple levels of architectural documentation.
- **Multimedia Visualization:** Integration of images, maps, illustrations and textual research materials.
- **Modular Interface:** Reusable templates and interface components supporting consistent presentation across different documentation categories.

## Technical Architecture

The application follows a modular, server-rendered web architecture that separates application routing, content representation and presentation.

- Python dictionaries provide hierarchical representations of architectural information and associated multimedia resources.
- Flask manages application routing and server-side content rendering.
- Jinja2 enables template inheritance, reusable components and dynamic content generation.
- Bootstrap provides interface components, navigation and responsive layout functionality.
- File-based content management integrates textual and visual research materials without requiring a dedicated database.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Template Engine | Jinja2 |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap |
| Application Server | Gunicorn |
| Deployment Configuration | Render |
| Version Control | Git, GitHub |

## Project Structure

```text
Massawa-Digital-City-Passport/
├── app.py
├── Buttons.py
├── img.py
├── text.py
├── templates/
│   ├── Base.html
│   ├── Buildings.html
│   ├── Elements.html
│   ├── Materials.html
│   ├── macros.html
│   └── components/
├── static/
├── text/
├── requirements.txt
├── render.yaml
└── README.md
```

## Installation and Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/samuelkibret/Massawa-Digital-City-Passport.git
cd Massawa-Digital-City-Passport
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Access the application at:

```text
http://127.0.0.1:5000
```

## Deployment

The repository includes a Render deployment configuration and Gunicorn application server configuration.

```bash
gunicorn app:app
```

The deployment configuration specifies the Python environment, dependency installation and application startup commands.

## Research and Development Context

This project was developed through an interdisciplinary collaboration between software development and architectural research. The primary objective was to translate a conceptual architectural documentation framework into a functional digital platform.

The development process involved:

- Translating architectural research requirements into software components.
- Designing hierarchical data and content representations.
- Developing reusable interface and application components.
- Integrating heterogeneous textual and visual research materials.
- Configuring the application for cloud deployment.

## Future Development

Potential extensions include:

- Database-backed content management.
- Geographic Information System (GIS) integration.
- Full-text search and advanced filtering.
- Interactive geospatial visualization.
- Integration with Heritage Building Information Modelling (HBIM).
- Administrative interfaces for updating architectural records.
- Improved accessibility and automated application testing.

## Acknowledgements

Developed as an independent software development consultancy supporting academic research in architectural heritage documentation.

The architectural research and associated documentation remain attributable to their respective authors and rights holders.
