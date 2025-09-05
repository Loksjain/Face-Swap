# Face Swap Flask App

A simple web application built with Flask and Materialize CSS that allows users to upload two images and swap the faces between them.


## Features

- Upload a source image (containing the face to be used).
- Upload a destination image (where the face will be placed).
- Performs face swapping using computer vision techniques.
- Displays the resulting image to the user.
- Simple and clean UI using the Materialize CSS framework.

## Tech Stack

- **Backend:** Python, Flask
- **WSGI Server:** Gunicorn
- **Frontend:** HTML, Materialize CSS
- **Core Logic:** OpenCV, dlib, NumPy

---

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You will need the following installed on your system:

- Python 3.7+
- `pip` package manager
- `virtualenv` (recommended)
- `cmake` (required for `dlib` installation)
- A C++ compiler (e.g., GCC on Linux, MSVC on Windows)

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/face-swap-flask-app.git
    cd "Face Swap Flask App"
    ```

2.  **Create and activate a virtual environment:**

    *On Windows:*
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

    *On macOS/Linux:*
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    A `requirements.txt` file should be included in the project. If not, you can create one with the essential packages.

    ```
    # requirements.txt
    Flask>=2.0
    gunicorn
    numpy
    opencv-python
    dlib
    ```

    Install the packages using pip:
    ```bash
    pip install -r requirements.txt
    ```
    > **Note:** Installing `dlib` can be complex. Ensure you have `cmake` and a C++ compiler installed before running this command.

4.  **Run the application:**
    You can run the app using the Flask development server or a Gunicorn server.

    *Using Flask's development server:*
    ```bash
    flask run
    ```

    *Using Gunicorn (as defined in the `Procfile`):*
    ```bash
    gunicorn app:app
    ```
    The application will be available at `http://127.0.0.1:5000` (Flask) or `http://127.0.0.1:8000` (Gunicorn).

## Deployment

This application is ready for deployment on platforms like Heroku, thanks to the included `Procfile`:
```
web: gunicorn app:app --timeout 60
```
The `--timeout 60` flag is set to allow for longer processing times that might occur during the face swap operation on slower dynos.