# Python CI/CD with Jenkins, Docker & Docker Compose

A beginner-friendly starter project designed for learning Jenkins declarative pipelines, containerizing with Docker, and orchestrating with Docker Compose.

---

## 📁 Project Structure

```text
python jenkins/
│
├── app/
│   ├── __init__.py
│   └── main.py              # Lightweight Flask web app with `/` and `/health`
│
├── tests/
│   ├── __init__.py
│   └── test_main.py         # Pytest unit tests for the endpoints
│
├── .dockerignore            # Files excluded from the Docker build context
├── .gitignore               # Files excluded from git tracking
├── Dockerfile               # Container build instructions
├── docker-compose.yml       # Service orchestration definition
├── Jenkinsfile              # Declarative CI/CD pipeline script
├── requirements.txt         # Project dependencies (Flask, pytest)
└── README.md                # Guide and documentation
```

---

## 🚀 1. Run & Test Locally (Without Docker)

1. **Create and activate a virtual environment:**
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # Linux / macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run unit tests:**
   ```bash
   pytest -v
   ```

4. **Start the application:**
   ```bash
   python app/main.py
   ```
   Open [http://localhost:5000](http://localhost:5000) or test the health check at [http://localhost:5000/health](http://localhost:5000/health).

---

## 🐳 2. Run with Docker

1. **Build the Docker image:**
   ```bash
   docker build -t python-jenkins-app:latest .
   ```

2. **Run tests inside the container:**
   ```bash
   docker run --rm python-jenkins-app:latest pytest -v
   ```

3. **Run the container:**
   ```bash
   docker run -d -p 5000:5000 --name python-jenkins-app python-jenkins-app:latest
   ```

4. **Check status & stop:**
   ```bash
   docker ps
   docker stop python-jenkins-app
   docker rm python-jenkins-app
   ```

---

## 📦 3. Run with Docker Compose

1. **Start the service in detached mode:**
   ```bash
   docker compose up -d --build
   ```

2. **View live container logs:**
   ```bash
   docker compose logs -f
   ```

3. **Stop and remove container:**
   ```bash
   docker compose down
   ```

---

## 🔄 4. How Jenkins Runs This (CI/CD Pipeline)

The included [Jenkinsfile](file:///c:/Users/INDUS_PC_I/Desktop/python%20jenkins/Jenkinsfile) executes a **Declarative Pipeline** with these stages:

1. **Checkout**: Clones the repository code.
2. **Unit Tests**: Installs requirements and runs `pytest` on the build agent.
3. **Build Docker Image**: Builds `python-jenkins-app:<build_number>`.
4. **Test inside Container**: Runs `pytest` inside the newly built Docker container to ensure image integrity.
5. **Deploy with Docker Compose**: Runs `docker compose up -d` to deploy the app.
6. **Health Check**: Verifies the endpoint `http://localhost:5000/health` responds with HTTP 200.

### Setting up in Jenkins:
1. Push this folder to a GitHub/GitLab repository.
2. In Jenkins, create a new item -> select **Pipeline**.
3. Under **Pipeline Definition**, select **Pipeline script from SCM**.
4. Select **Git**, provide your repository URL and branch name.
5. Set Script Path to `Jenkinsfile` and click **Save**.
6. Click **Build Now**!
