# 1. Go into your monitoring folder
cd monitoring

# 2. Start all 3 containers in background
docker-compose up -d

# 3. Check all containers are running
docker ps


1. Login → username: admin   password: admin

2. Left sidebar → Connections → Data Sources → Add data source

3. Choose "Prometheus"

4. Set URL to:  http://prometheus:9090
   (use the container name, not localhost!)

5. Click "Save & Test" — you should see a green tick

6. Left sidebar → Dashboards → New → Import

7. Type dashboard ID:  1860
   (this is a famous pre-built Node Exporter dashboard)

8. Select your Prometheus data source → Import

9. You now have a full dashboard showing CPU, RAM, disk, network!
