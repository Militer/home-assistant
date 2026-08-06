## Documentation
https://www.home-assistant.io/installation/linux
## Installation

To run the service locally, you'll need to have Docker and Docker Compose installed. Follow these steps:

1. To **start containers** to simulate the production env:
   ```bash
   docker compose up -d
   ```
2. To **remove containers and images**:
   ```bash
   docker compose down --rmi all
   ```
3. To **remove containers, images and all associated volumes** of the project from local developer Docker run the following command from **project's cicd folder**
   ```bash
   docker compose down --rmi all --volumes
   ```

