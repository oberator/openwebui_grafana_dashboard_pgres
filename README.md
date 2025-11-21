# OWUI Grafana Dashboard
This repository contains a Grafana dashboard for monitoring OpenWebUI activity and performance using a PostgreSQL data source.

# Features

- Model usage statistics
- Token throughput and generation metrics
- Time-to-first-token analysis
- Daily active users
- Chat message volume
- Recent user feedback and ratings
- User request activity by time of day

# Requirements

- Grafana 12+
- Running OpenWebUI Instance with PostgreSQL (default is SQLITE) and access to the database (Read-Only-User recommended)

# Installation
- Create a Datasource of your PSQL Database in Grafana (use a read-only User)
- Dashboards → Import
- Upload or paste the contents of the JSON file
- Select your PostgreSQL data source when prompted

# Known Issues / TODOs
- Load of the requests can be very large (depending on your datasource) -> Solution: Bind to PSQL Materialized view with cronjob in the future
- Adding a picture of the dashboard to the Readme.md
- Adding other relevant metrics

# License
MIT
