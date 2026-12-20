&#x20;CodeAlpha Web Server Using Docker



&#x20;1. Project Overview



This project demonstrates how to build and deploy a simple web server using Docker and Nginx. The application runs inside a Docker container and serves a static HTML webpage.



&#x20;2. Technologies Used



\- Docker

\- Nginx

\- HTML

\- Git and GitHub



&#x20;3. Project Structure



\- Dockerfile

\- index.html

\- README.md

\- webserver-output.png

\- Docker-logs.png

\- docker-logs-2.png



&#x20;4. Dockerfile



The Dockerfile contains instructions to create the Docker image.



FROM nginx:latest

COPY index.html /usr/share/nginx/html/

EXPOSE 80



&#x20;5. Steps to Build and Run



Step 1: Build Docker Image



docker build -t codealpha-webserver .



&#x20;Step 2: Run Docker Container



docker run -d -p 8081:80 --name codealpha-container codealpha-webserver



&#x20;Step 3: Access the Web Server



Open your browser and visit:



http://localhost:8081



&#x20;6. Container Monitoring



Check running containers:



docker ps



View container logs:



docker logs codealpha-container



Inspect container details:



docker inspect codealpha-container



&#x20;7. Container Lifecycle Commands



\- docker start codealpha-container – Start a stopped container.

\- docker stop codealpha-container – Stop a running container.

\- docker restart codealpha-container – Restart a container.

\- docker rm codealpha-container – Remove a stopped container.

\- docker images – List available Docker images.



&#x20;8. Troubleshooting



Docker logs can be used to identify server errors and troubleshoot issues.



The Nginx server returned HTTP 200 for the homepage request, confirming that the webpage was served successfully.



A missing favicon may return HTTP 404, but it does not prevent the main webpage from loading.



&#x20;9. Docker Deployment Best Practices



\- Use official and trusted Docker base images.

\- Avoid storing passwords or sensitive information inside images.

\- Use meaningful image and container names.

\- Monitor container status and logs.

\- Keep Docker images updated.

\- Expose only the required ports.

\- Remove unused containers and images.



&#x20;10. Project Output



The web server successfully displays:



Welcome to CodeAlpha Web Server!



The application is accessible through localhost on port 8081.



&#x20;11. Conclusion



Successfully developed and deployed a web server using Docker and Nginx. This project provided practical experience with Docker images, containers, container lifecycle management, monitoring, troubleshooting, and deployment best practices.

