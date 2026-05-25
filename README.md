# PSUSphere

### Authors
* **Ralph Justine Beronio**
* **Jan Wilhelm Celedonio**

# PSUSphere - Docker Deployment

This repository contains the Docker configuration files required to run **PSUSphere**, a Django-based student organization management system. It demonstrates how to containerize a Django application with SQLite and deploy it seamlessly using Docker and Docker Compose.

*Note: This repository contains only the Docker deployment configuration files, as per the activity requirements.*

## 📂 Repository Structure

* `Dockerfile`: Contains the step-by-step instructions to build the PSUSphere Python image.
* `docker-compose.yml`: The main compose file used for building the image locally.
* `requirements.txt`: The isolated Python dependencies required to run the application.
* `.dockerignore`: Prevents unnecessary local files (like the local database and virtual environments) from being copied into the container.
* `for_client/`: A dedicated directory containing a separate `docker-compose.yml` for project partners or instructors to pull and run the pre-built image from Docker Hub without needing the source code.

---

## 🚀 How to Run the Application (For Partners/Clients)

To test the application with a single command without building it from scratch, follow these steps:

1. **Prerequisites**: Ensure Docker Desktop is installed and running on your machine.
2. **Clone the Repository**:
   ```
   git clone [https://github.com/flenggo/PSUSphere_Docker_Submission.git](https://github.com/flenggo/PSUSphere_Docker_Submission.git)
   cd PSUSphere_Docker_Submission
3. Navigate to the Client Folder:
```
cd for_client
```
4. Run the Application:
Start the container using Docker Compose. This will automatically pull the pre-built image (ralphjustineberonio/psusphere-app:latest) from Docker Hub:
```
docker compose up -d
```
5. Access PSUSphere:
Once the container is running, open your web browser and navigate to:
http://localhost:8000
