# Full-Stack Car Dealership Review Portal (`xrwvm-fullstack_developer_capstone`)

A cloud-native full-stack web application built with **Django**, **React**, **Node.js/Express**, **MongoDB**, and **IBM Cloud** services. Users can browse national car dealerships, filter dealers by state, read customer reviews with automated sentiment analysis, and submit new dealership reviews after registering and logging in.

## Architecture Overview

| Service / Component | Technology Stack | Role |
| :--- | :--- | :--- |
| **Frontend UI** | React, HTML5, CSS3, Bootstrap | Single-page application for browsing dealerships, viewing dealer details, user authentication, and posting reviews. |
| **Core Backend & Auth** | Python, Django, Gunicorn, SQLite | Serves the compiled React frontend, manages user registration/authentication, and proxies API requests to microservices. |
| **Dealership & Review API** | Node.js, Express, Mongoose, MongoDB | Containerized backend microservice (`docker-compose`) storing and serving dealership and customer review records. |
| **Sentiment Analyzer** | Python, Flask, NLTK, IBM Cloud Code Engine | Serverless microservice evaluating review text as `positive`, `neutral`, or `negative`. |
| **Containerization & Orchestration** | Docker, IBM Cloud Container Registry, Kubernetes | Packages the Django + React application into a container image (`us.icr.io/sn-labs-vks23192/dealership`) and runs it on Kubernetes. |

## Key Features

* **Dealership Directory:** View all dealerships nationwide or filter dynamically by U.S. state.
* **Customer Reviews & Sentiment Badges:** Inspect individual dealership pages displaying customer reviews tagged with real-time sentiment indicators (`positive`, `neutral`, `negative`).
* **User Authentication:** Register a new account, log in, and log out securely via Django authentication.
* **Authenticated Review Submission:** Logged-in users can submit new dealership reviews including purchase status, purchase date, car make, model, and year.
* **Django Admin Portal:** Manage car makes, car models, and registered users through `/admin`.

## Project Structure

* `server/database/` - Express and MongoDB backend service and Dockerfile
* `server/djangoapp/` - Django application, views, models, and sentiment analyzer microservice
* `server/djangoproj/` - Django project settings and URL routing
* `server/frontend/` - React frontend source and compiled production build
* `server/Dockerfile` - Production container image definition for Django and React
* `server/entrypoint.sh` - Container startup script (migrations, static collection, Gunicorn)
* `server/deployment.yaml` - Kubernetes Deployment and NodePort Service manifests
* `server/.dockerignore` - Docker build context exclusions
* `README.md` - Project overview and deployment instructions

## Running and Deploying the Application

1. **Start the Express and MongoDB backend (port 3030):**
   `cd server/database && docker build . -t nodeapp && docker-compose up`
2. **Configure microservice URLs in `server/djangoapp/.env`:**
   Set `backend_url` and `sentiment_analyzer_url`.
3. **Build, push, and deploy to Kubernetes (port 8000):**
   `cd server && docker build -t us.icr.io/sn-labs-vks23192/dealership:latest . && docker push us.icr.io/sn-labs-vks23192/dealership:latest && kubectl apply -f deployment.yaml`
