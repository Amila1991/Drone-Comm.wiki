# Drone-Comm
Drone Comm is a community platform which helps to meet drone owners and people who require drones. This community platform is a RESTful Service.
## Abstract
**Drone Comm** is a community platform which helps to meet drone owners and people who require drones. Using this platform people can request drones from the community. And drone pilots who have drones can hire their drones and can earn money. In this case drone requester publishes his/her task(purpose) description and requests drone through this community platform. This opened task request is forwarded to the respective drone pilot and drone pilot bids for the task.

## Deliverable
* Backend REST API
* Separate UI web application
* Separate Docker images for REST API and web application.

## Architecture
There is a separate frontend and a backend for the system. Backend exposes a REST API and REST API services use MongoDB to retrieve and persist Drone Comm data. NodeJS is used to develop backend services.(Express Framework used). Frontend is developed using Angular 4. And Frontend web application communicates with backend REST API over HTTP protocol.

## Getting Started
Following instructions must be used to setup the project. This project includes two separate parts and you need to set up both parts. Commands for running Docker Containers are also mentioned below.

### Pre-requisites 
* NodeJS 6.X or higher
* MongoDB Community edition
* Angular 4 CLI 1.1.1 or higher
* Docker (If you want to up docker containers)

### Up Drone-Comm REST API
1. `cd` in to the project home directory.
2. Run `npm install` to install the packages required to the project. 
3.  After the package installation run `npm start`

Then Drone Comm REST API is up on port 3000. 

### Up Drone-Comm App
1. `cd` in to the **webapp** directory.
2. Run `npm install` to install the packages required to the project. 
3.  After the package installation run `npm start`

Then Drone Comm web application is up on port 4200.

### Running Docker Containers 
#### Backend(Rest API) docker container up
1. `cd` in to the project home directory.
2. Run `docker-compose up`

#### Web app docker container up
1. `cd` in to the project home directory.
2. Run `docker-compose up`

Using below command you can stop(down) docker services.
    `docker-compose down`

### Reference
* [API Documentation](https://drive.google.com/open?id=1hbae5COEZc82dPIb3Jp3H5eDjJp8n1SFj0j6_l1avbU)