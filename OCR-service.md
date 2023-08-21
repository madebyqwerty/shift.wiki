# Goal
This service is responsible for scanning the image and obtaining student absence data
***

# Info
- **Language:** Python
- **Port:** 5001
- **Folder:** services/ocr
***

# Docker
- `sudo docker build . -t ocr-service`
- `sudo docker run ocr-service`

# Moon commands
## `start`
Starts the API server on localhost:5001
## `install`
Installs everything needed for development on fedora