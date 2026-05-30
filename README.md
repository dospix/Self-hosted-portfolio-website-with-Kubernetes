 # Self-hosting my Portfolio Website V2 using Docker

This project is meant as a learning tool in order to familiarize myself with Docker. I will be using it to self-host my portfolio website using a 3-tier architecture with Docker containers and Nginx and Gunicorn as servers.

## Architecture

- Web server: Serves a React build of my portfolio website using Nginx
- App server: Uses Gunicorn to run Flask code
- Database server: Uses MySQL to store information (currently just the data used by the task/habit tracker project)

## Tech stack

- Docker
- Nginx
- HTML/CSS(Tailwind)/JavaScript(React)
- Gunicorn
- Python / Flask
- MySQL
- AWS (DynamoDB database used by one of my projects)

## Getting started

- Clone the repository
- Inside /backend create a .env file based on .env.example (for the macronutrient project you will need AWS access keys for a DynamoDB database)
- Build React frontend by going to /frontend and running "npm install" "npm run build"
- Run "docker-compose up" in the root directory
- Access the app on "http://localhost"