\# CodeAlpha Web Server Using Docker



\## Project Description

This project demonstrates how to build and deploy a simple web server using Docker and Nginx.



\## Technologies Used

\- Docker

\- Nginx

\- HTML



\## Project Structure

\- Dockerfile

\- index.html



\## Steps to Run the Project



\### 1. Build Docker Image

docker build -t codealpha-webserver .



\### 2. Run Docker Container

docker run -d -p 8081:80 --name codealpha-container codealpha-webserver



\### 3. Access the Web Server

Open your browser and visit:



http://localhost:8081



\## Docker Commands Used

\- docker build

\- docker run

\- docker ps

\- docker logs

\- docker inspect



\## Output

The web server displays:



Welcome to CodeAlpha Web Server!



\## Conclusion

Successfully created and deployed a web server inside a Docker container using Nginx.

