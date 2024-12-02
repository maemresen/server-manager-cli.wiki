# Running Locally
1. Build the JAR:
   ```bash
   ./gradlew shadowJar
   ```
2. Use the following commands to manage the server:

    - **Start the Server (`up`)**:
      ```bash
      java -jar build/libs/server-manager-cli-all.jar up
      ```

    - **Stop the Server (`down`)**:
      ```bash
      java -jar build/libs/server-manager-cli-all.jar down
      ```

    - **Check Server Status (`status`)**:
      ```bash
      java -jar build/libs/server-manager-cli-all.jar status
      ```

    - **View Server History (`history`)**:
      ```bash
      java -jar build/libs/server-manager-cli-all.jar history --from YYYY-MM-DD --to YYYY-MM-DD --sort desc --status UP
      ```

# Running with Docker

Run the CLI using Docker with the following commands:

- **Start the Server (`up`)**:
  ```bash
  docker run --rm -v /$(PWD)/data:/app/data maemresen/server-manager-cli up
  ```

- **Stop the Server (`down`)**:
  ```bash
  docker run --rm -v /$(PWD)/data:/app/data maemresen/server-manager-cli down
  ```

- **Check Server Status (`status`)**:
  ```bash
  docker run --rm -v /$(PWD)/data:/app/data maemresen/server-manager-cli status
  ```

- **View Server History (`history`)**:
  ```bash
  docker run --rm -v /$(PWD)/data:/app/data maemresen/server-manager-cli history
  ```