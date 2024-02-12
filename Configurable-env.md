# Determines whether to collect Docker metrics or not (true/false)
USE_DOCKER=false

# The port on which your application will listen
PORT=8080

# The label to watch for metrics collection
LABEL=metrics

# Time interval between each data collection for general stats (in milliseconds)
STATS_INTERVAL_TIME=5000

# Time interval between each data collection for Docker stats (in milliseconds)
DOCKER_STATS_INTERVAL_TIME=5000

# Time interval between system checks for new pods with the associated label (in milliseconds)
WATCH_INTERVAL_TIME=5000

# if you want to use an external database
## MongoDB connection URL
DB_URL=mongodb://database.metrics.svc.cluster.local

## MongoDB username
DB_USER=admin

## MongoDB password
DB_PASSWORD=password