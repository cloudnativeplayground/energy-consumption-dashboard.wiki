

# Energy Consumption Dashboard - Wiki

## Overview

The **Energy Consumption Dashboard** is an open-source Java application designed to monitor and optimize energy usage. It enables real-time tracking of energy consumption and can send alerts based on specific usage patterns. The application is built using **Spring Boot**, integrates with **InfluxDB** for storing energy usage data, and uses **Thymeleaf** for the frontend. The system is designed for scalability and can be deployed with **Kubernetes**.

---

## Features

- **Real-time Energy Usage Tracking**: Monitors the energy consumption in real-time.
- **Alerts**: Provides alerts based on energy consumption thresholds.
- **InfluxDB Integration**: Uses InfluxDB for storing energy usage data.
- **Spring Boot Backend**: Provides a robust backend with Spring Boot.
- **Thymeleaf Frontend**: Renders dynamic web pages to visualize energy consumption.
- **Swagger API Documentation**: Automatically generates API documentation with Swagger.
- **Kubernetes Deployment**: The app is designed to be easily deployable using Kubernetes.
- **Actuator Endpoints**: Provides endpoints for monitoring health and metrics.

---

## Tech Stack

- **Backend**: Spring Boot (Java)
- **Database**: InfluxDB
- **Frontend**: Thymeleaf, HTML, CSS, JavaScript
- **API Documentation**: Swagger UI
- **Deployment**: Docker, Kubernetes
- **Monitoring**: Spring Boot Actuator

---

## Setup Instructions

### 1. Clone the Repository

Start by cloning the repository to your local machine:

```bash
git clone https://github.com/cloudnativeplayground/energy-consumption-dashboard.git
cd energy-consumption-dashboard
```

### 2. Configure InfluxDB

Ensure InfluxDB is installed and running. You can use Docker to run InfluxDB:

```bash
docker run -d -p 8086:8086 -e INFLUXDB_DB=energy_usage -e INFLUXDB_ADMIN_USER=user -e INFLUXDB_ADMIN_PASSWORD=password influxdb
```

### 3. Configure Application Properties

Update the `application.properties` file located at `src/main/resources/application.properties` with your InfluxDB connection details:

```properties
spring.influx.url=http://localhost:8086
spring.influx.username=user
spring.influx.password=password
spring.influx.database=energy_usage
```

### 4. Build and Run the Application

To build and run the application:

#### Build the application:

```bash
mvn clean install
```

#### Run the application:

```bash
mvn spring-boot:run
```

The application will be available at `http://localhost:8080`.

---

## Docker and Kubernetes Deployment

### Docker

To containerize the application, run the following commands:

#### Build Docker Image:

```bash
docker build -t energy-consumption-dashboard .
```

#### Run Docker Container:

```bash
docker run -d -p 8080:8080 energy-consumption-dashboard
```

### Kubernetes

To deploy on Kubernetes, you need to create the necessary Kubernetes configurations:

- `deployment.yaml`: Describes the deployment of the application.
- `service.yaml`: Describes how the app can be accessed internally in the cluster.
- `ingress.yaml`: Optionally, use this file for exposing the application via HTTP(S).

---

## Actuator Endpoints

Spring Boot Actuator is enabled to provide various monitoring endpoints. These endpoints can be accessed once the application is running.

- **Health Check**: `http://localhost:8080/actuator/health`
- **Metrics**: `http://localhost:8080/actuator/metrics`
- **Application Info**: `http://localhost:8080/actuator/info`
  
You can also configure additional endpoints for monitoring or management as per your need.

---

## Swagger API Documentation

Swagger UI is enabled to provide interactive API documentation for the application. To access the Swagger UI, visit:

- **Swagger UI**: `http://localhost:8080/swagger-ui/`

This provides detailed information on the REST APIs available, such as retrieving energy usage data, adding new usage records, and more.

---

## UI Screenshots

### Dashboard Home

The home page of the dashboard displays real-time energy usage data and trends over time. Users can view consumption patterns, trends, and receive alerts based on the defined thresholds.

**Screenshot Example**:
![Dashboard Home](images/dashboard-home.png)

### Energy Usage Data

Displays the detailed data of energy usage from various devices or sensors.

**Screenshot Example**:
![Energy Usage Data](images/energy-usage.png)

---

## Contributing

We welcome contributions! Here's how you can help improve the project:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature-name`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature/your-feature-name`).
5. Open a pull request.

---

## License

This project is licensed under the **GNU General Public License 3.0** - see the [[LICENSE](https://chatgpt.com/LICENSE)](LICENSE) file for details.

---

## Maintainer

The project is maintained by **Aditya Pratap Bhuyan**.  
[[LinkedIn Profile](https://linkedin.com/in/adityabhuyan)](https://linkedin.com/in/adityabhuyan)

---

## Contact

For any questions or feedback, please feel free to create an issue in the **GitHub repository** or contact the maintainer via LinkedIn.

---

### FAQ

**Q1: How do I configure alerts based on energy usage thresholds?**  
A1: Alerts are triggered when the energy usage exceeds the specified threshold. You can configure these thresholds via the application's settings or modify the backend logic to customize the alert criteria.

**Q2: Can I deploy the app on a cloud provider like AWS or GCP?**  
A2: Yes! The app is designed to be cloud-native. You can deploy it on any cloud provider that supports Docker and Kubernetes.

---

This wiki page outlines the project setup, features, and deployment instructions. Feel free to edit and customize it as necessary based on your repository and application.