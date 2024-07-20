### Welcome to the flask-example web app test bot repository wiki!

#### 1. Creation of Flask Application

##### Setup and Installation
1. **Install Flask**: 
   ```bash
   pip install Flask
   ```
2. **Create Project Directory**: 
   - Navigate to the directory.
3. **Create Virtual Environment**:
   ```bash
   python -m venv venv
   ```
   - Activate it:
     - Windows: `venv\Scripts\activate`
     - MacOS/Linux: `source venv/bin/activate`
4. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

##### Application Structure
1. **Create `app.py`**:
   ```python
   from flask import Flask

   app = Flask(__name__)

   @app.route('/')
   def home():
       return 'Hello, Flask!'

   if __name__ == '__main__':
       app.run(debug=True)
   ```
2. **Run Application**:
   ```bash
   python app.py
   ```

##### Docker Setup
1. **Create `Dockerfile`**:
   ```Dockerfile
   FROM python:3.8-slim
   WORKDIR /app
   COPY . /app
   RUN pip install --no-cache-dir -r requirements.txt
   EXPOSE 80
   CMD ["python", "app.py"]
   ```
2. **Build and Run Docker**:
   ```bash
   docker build -t flask-example .
   docker run -p 4000:80 flask-example
   ```

