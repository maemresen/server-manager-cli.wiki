# Installation

## Local Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Build the project using Gradle:
   ```bash
   ./gradlew shadowJar
   ```
3. The runnable JAR will be located in the `build/libs/` directory.

## Docker Image

The Docker image for Server Manager CLI is available on Docker Hub. Pull the image using:
```bash
docker pull maemresen/server-manager-cli
```
