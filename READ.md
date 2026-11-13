AWS EC2 Monitoring with Prometheus & Grafana

Monitor AWS EC2 instance CPU, Memory, Disk using Prometheus + Node Exporter and visualize in Grafana Dashboard.


EC2 (Ubuntu) -> Node Exporter (Port 9100) -> Prometheus (Port 9090) -> Grafana (Port 3000)

### Tech Stack
     * AWS EC2 - Ubuntu 22.04
     * Prometheus - Metrics Collection
     * Node Exporter - System Metrics
     * Grafana - Visualization

#### Project Steps #####

### Step 1: EC2 Create

     * Launch Ubuntu EC2 Instance
     * Security Group Ports Open:
         - 22 - SSH
         - 9090 - Prometheus
         - 9100 - Node Exporter
         - 3000 - Grafana

### Step 2: Prometheus Install

      * Download Prometheus on EC2
      * Run on Port 9090
      * Check: `http://<EC2-Public-IP>:9090`

### Step 3: Node Exporter Install

      * Download & Run Node Exporter
      * Run on Port 9100
      * Check: `http://<EC2-Public-IP>:9100/metrics`

### Step 4: Connect Prometheus + Node Exporter

     * Edit `prometheus.yml`
     * Add Node Exporter as target:
```yaml
### scrape_configs: 

     * job_name: 'node_exporter'

### static_configs:

     * targets: ['localhost:9100']

Restart Prometheus:

### Step 5: Grafana Install & Dashboard
    
    * Install Grafana on EC2
    * Open: http://<EC2-Public-IP>:3000
    * Login: admin / admin
    * Add Prometheus as Data Source
    * Import Dashboard ID: 1860 - Node Exporter Full
    * View Live CPU, Memory, Disk Graphs

Screenshots:
    * EC2 Running
    * Prometheus Targets UP
    * Grafana Dashboard

Cleanup:
* Stop / Terminate EC2 after use to avoid charges
* Free Tier - No charges

Author:
*** AWS Learning Project ***

--UDAY