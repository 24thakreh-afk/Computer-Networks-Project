# Load Balancer – Network Traffic Distribution Simulator

A browser-based **Load Balancer Simulation System** developed as part of a Computer Networks project. The application demonstrates how incoming network traffic can be distributed across multiple backend servers using a sequential (Round Robin-style) distribution strategy.

The system simulates incoming requests, distributes them among available servers, and displays real-time server activity through an interactive monitoring dashboard. It helps demonstrate important networking concepts such as traffic distribution, server availability, workload monitoring, latency, throughput, and load management.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [How It Works](#how-it-works)
- [Features](#features)
- [Load Distribution Methodology](#load-distribution-methodology)
- [Performance Metrics](#performance-metrics)
- [Tools and Technologies](#tools-and-technologies)
- [Project Structure](#project-structure)
- [Installation and Execution](#installation-and-execution)
- [Learning Outcomes](#learning-outcomes)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

## Project Overview

A load balancer is a mechanism used in computer networks and distributed systems to distribute incoming requests across multiple servers. Its purpose is to prevent individual servers from becoming overloaded and to improve resource utilization and service availability.

This project provides an interactive simulation of a load balancing environment containing four backend servers:

- Backend A
- Backend B
- Backend C
- Backend D

Users can start and stop traffic generation, adjust the traffic generation interval, monitor server workloads, and observe how incoming requests are assigned to active servers.

The dashboard displays server statistics and traffic activity dynamically, making the load balancing process easier to understand.

## Problem Statement

When multiple clients send requests to a server system simultaneously, a single server may become overloaded. This can result in increased response time, reduced performance, and service interruptions.

A load balancing mechanism helps distribute incoming requests across multiple available servers instead of allowing all requests to reach a single server.

The objective of this project is to demonstrate the working principle of a load balancer through an interactive simulation that distributes requests sequentially among available backend servers and monitors their performance.

## Objectives

- Understand the fundamental concept of load balancing in computer networks.
- Simulate incoming network traffic and request distribution.
- Implement sequential request allocation across multiple servers.
- Demonstrate server availability and status management.
- Monitor server workload and processing latency.
- Calculate throughput and average response time.
- Visualize traffic distribution through a real-time dashboard.
- Understand how load balancing contributes to better resource utilization.

## How It Works

The application follows a continuous traffic simulation process.

1. **Initialize Servers:** Four backend servers are initialized with online status and zero workload.
2. **Generate Traffic:** The system generates simulated incoming requests at a configurable interval.
3. **Distribute Requests:** Each request is assigned to the next active server using sequential distribution.
4. **Simulate Processing:** A random processing duration is assigned to each request.
5. **Update Server Load:** The workload and handled-request count of the selected server are updated.
6. **Monitor Performance:** Metrics such as processed requests, average latency, throughput, and server workload are refreshed.
7. **Complete Requests:** After the simulated processing duration, the request is marked as completed and its workload contribution is reduced.

## Features

### 1. Sequential Load Distribution

Incoming requests are assigned to active backend servers one after another. Once the final active server is reached, allocation cycles back to the first active server.

### 2. Dynamic Traffic Generation

Users can start or stop the traffic simulation and adjust the traffic generation interval using a slider.

### 3. Multiple Backend Servers

The application simulates four independent backend servers, each with its own workload, request count, latency, and availability status.

### 4. Server Availability Management

Users can switch individual servers between online and offline states. Offline servers are excluded from subsequent request allocation.

### 5. Live Traffic Monitoring

The dashboard displays recently generated requests, their assigned backend servers, processing durations, and completion status.

### 6. Performance Dashboard

The system displays key monitoring metrics:

- Total processed requests
- Server uptime indicator
- Mean processing latency
- Request throughput per second

### 7. Workload Visualization

Color-coded workload indicators help users identify server utilization levels.

### 8. Reset Functionality

Users can reset the simulation to its initial state, clearing request history and restoring server statistics.

## Load Distribution Methodology

### Sequential / Round Robin-Style Scheduling

The project uses sequential request allocation, commonly associated with the Round Robin load balancing approach.

The system maintains an index that identifies the next active server.

For each incoming request:

1. Identify all currently active servers.
2. Select the server at the current index.
3. Assign the incoming request to that server.
4. Move the index to the next active server.
5. Repeat the process, cycling back to the first server when necessary.

**Example:**

| Incoming Request | Assigned Server |
|---|---|
| Request 1 | Backend A |
| Request 2 | Backend B |
| Request 3 | Backend C |
| Request 4 | Backend D |
| Request 5 | Backend A |
| Request 6 | Backend B |

This approach demonstrates how requests can be distributed across multiple available servers.

## Performance Metrics

The dashboard tracks the following metrics:

| Metric | Description |
|---|---|
| Processed Requests | Total number of requests handled |
| Uptime Indicator | Availability indicator displayed by the simulation |
| Mean Latency | Average simulated request processing duration |
| Throughput | Number of processed requests per second |
| Server Load | Current simulated workload of each server |
| Server Handled Count | Total requests assigned to each server |

## Tools and Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the web application |
| CSS3 | Styling, layouts, dashboard design and responsive presentation |
| JavaScript | Traffic simulation, request allocation and application logic |
| JavaScript DOM API | Dynamic interface updates and event handling |
| HTML Canvas API | Not required by this implementation |
| Browser Timers | Simulated traffic generation and request processing delays |
| Visual Studio Code | Development environment |
| Git | Version control |
| GitHub | Source code hosting and project collaboration |

## Project Structure

```text
Computer-Networks-Project/
│
├── README.md
├── cn.html
├── cn.css
└── cn.js
```

### File Description

- `cn.html` – Defines the application layout, control panel, dashboard and traffic monitor.
- `cn.css` – Contains the styling and visual presentation of the application.
- `cn.js` – Implements sequential request allocation, traffic simulation, server monitoring, and metric calculations.
- `README.md` – Contains project documentation.

## Installation and Execution

No additional package installation or backend configuration is required.

### Step 1: Clone the Repository

```bash
git clone https://github.com/24thakreh-afk/Computer-Networks-Project.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Computer-Networks-Project
```

### Step 3: Run the Application

Open `cn.html` directly in a modern web browser.

Alternatively, open the project folder in Visual Studio Code and use the Live Server extension.

### Step 4: Explore the Simulation

- Click **Start** to generate incoming traffic.
- Adjust the traffic rate using the slider.
- Observe how requests are distributed across active servers.
- Toggle server availability to observe changes in allocation.
- Monitor server load and performance metrics.
- Click **Reset** to restart the simulation.

## Learning Outcomes

Through this project, the following concepts can be explored:

- Fundamentals of computer networks.
- Load balancing and traffic distribution.
- Sequential request scheduling.
- Server availability and workload monitoring.
- Latency and throughput measurement.
- Event-driven JavaScript programming.
- Real-time dashboard development.
- Basic simulation of distributed system behavior.

## Limitations

- The application simulates network traffic within a browser; it does not send actual network requests to physical or remote backend servers.
- Server processing times are simulated rather than measured from real server execution.
- The current implementation uses sequential allocation rather than dynamic load-based scheduling.
- The uptime metric is an initialized simulation indicator, not a measured production uptime percentage.

## Future Enhancements

- Implement Least Connections and Least Response Time scheduling.
- Add Weighted Round Robin distribution.
- Integrate actual backend servers and HTTP request handling.
- Introduce server health checks and automatic failover.
- Add historical traffic charts and detailed analytics.
- Support configurable server capacity and processing power.
- Compare different load balancing algorithms under varying traffic conditions.

## Author

**Project:** Computer Networks – Load Balancer Simulation

**Repository:** [Computer-Networks-Project](https://github.com/24thakreh-afk/Computer-Networks-Project)

