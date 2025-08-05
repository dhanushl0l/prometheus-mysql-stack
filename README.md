# MySQL Monitoring with Prometheus & Grafana (Docker Compose)

## Overview

This setup provides monitoring for a MySQL database using:

- **Prometheus** – for scraping and storing metrics  
- **Grafana** – for visualizing metrics  
- **MySQL Exporter** – exposes MySQL metrics to Prometheus  
- **MySQL** – the monitored database (local or cloud)

## Files Included

- `docker-compose.yml`: Sets up all services (MySQL, Prometheus, Grafana, MySQL Exporter)  
- `prometheus.yml`: Prometheus scrape configuration  

## Setup Instructions

### 1. Clone the repo or create the required files manually.

### 2. Configure `prometheus.yml && .my.cnf`.  
If you change any default ports (e.g. MySQL port), make sure to update them in all related configs.

### 3. Run the following command to start all services:

```bash
docker-compose up
```

Everything will be set up and running.
