# BikeStore-Website

A multi-page bicycle shop website with Home, About, Services, Blog, Shop, FAQ and Contact pages. It is served by Nginx inside a Docker container.

## Tech Stack
- HTML5
- CSS3
- JavaScript
- Nginx (Alpine)
- Docker

## How to Build and Run with Docker
1. Open a terminal in the project folder.
2. Build the image:

    docker build -t bike-shop-website .

3. Run the container:

   docker run -d --name bike-shop -p 8081:80 bike-shop-website

4. Open http://localhost:8081 in the browser.

## How to Stop the Container and Clean Up
1. Stop the container:

   docker stop bike-shop

2. Remove the container:

   docker rm bike-shop

3. Remove the image (optional):

   docker rmi bike-shop-website

## Configuration Notes
- The container listens on port 80 (Nginx).
- The host port is 8081 (`-p 8081:80`). If this port is already in use, choose another one, for example `-p 8082:80`, and open that port in the browser.
- No environment variables are required.
- The website source code is in the `src/` folder (`html/`, `css/`, `js/`, `img/`).

## How to Test
1. Check that the container is running and healthy:

   docker ps

   The status should show `(healthy)`.

2. Open http://localhost:8081 in the browser.
3. The home page should load with styles and images. Use the navigation bar to open the other pages (About, Services, Blog, Shop, FAQ, Contact).

## Deployment on a VPS
Provider: iximiuz Labs (Docker Playground, free plan, 4 vCPU, 10 GiB RAM)

1. Check that Git and Docker are installed (both are pre-installed here):

    git --version && docker --version

   If they are missing on Ubuntu (then run Docker commands with `sudo`):

   sudo apt update && sudo apt install -y git docker.io

2. Clone the repository:

   git clone https://github.com/aessabaraka400-spec/BikeStore-Website.git
   
   cd BikeStore-Website

3. Build and run:

    docker build -t bikestore .
    
   docker run -d -p 8080:80 --name bikestore bikestore
   
   docker ps

4. Expose port 8080 as public from the playground UI.

**Note:** On the VPS I used port 8080, but locally I used port 8081.

## Production URL
https://6b2ccac293e40303baa6bcb2-7e742e.node-eu-10a1.iximiuz.com

This URL is temporary and stops working when the playground session ends.

## Attribution
Original work. This project was designed and developed for the OS Lab assignment.
