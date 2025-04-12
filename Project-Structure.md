This page provides an overview of the code structure for Mursica-FM, detailing what is stored where and how the files and directories are organized. It serves as a guide to help you navigate the project efficiently. For a broader understanding of the overall project architecture and design principles, please refer to the [**Architecture**](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Architecture) page.

### Root Directory

The root directory contains general configuration files and documentation for the project:

- **`.gitignore`**: Specifies intentionally untracked files to ignore.
- **`.gitmodules`**: Defines submodules used in the project.
- **`docker-compose.yaml`**: Configuration for Docker containers.
- **`LICENSE`**: The license governing the use of the project.
- **`README.md`**: The main documentation file providing an overview of the project.
- **`CODE_OF_CONDUCT.md`**: Guidelines for maintaining a respectful and inclusive community.
- **`PRIVACY.md`**: Details about the project's privacy policies.
- **`SECURITY.md`**: Information about security practices and guidelines.

### Backend Directory (`backend/`)

This directory contains the backend code and related configurations:

- **`.env`**: Environment variables for the backend *(not stored in GitHub)*.
- **`.example.env`**: Example environment variables for reference.
- **`Dockerfile`**: Docker configuration for the backend container.
- **`nodemon.json`**: Configuration for Nodemon to auto-restart the server during development.
- **`package.json`**: Lists dependencies and scripts for the backend.
- **`tsconfig.json`**: TypeScript configuration for the backend.
- **`logs/`**: Stores backend logs *(not stored in GitHub)*.
- **`prisma/`**: Contains Prisma schema and migration files for database management.
- **`scripts/`**: Utility scripts for backend tasks.
- **`src/`**: The main source code for the backend, including API routes, services, and utilities.

### CDK Directory (`cdk/`)

This directory contains AWS Cloud Development Kit (CDK) code for managing infrastructure as code:

- **`.npmignore`**: Specifies files to ignore when publishing the CDK package.
- **`cdk.json`**: Configuration for the CDK Toolkit.
- **`jest.config.js`**: Configuration for Jest unit tests.
- **`package.json`**: Lists dependencies and scripts for the CDK project.
- **`tsconfig.json`**: TypeScript configuration for the CDK project.
- **`bin/`**: Entry point for the CDK app.
- **`lib/`**: Contains the CDK stack definitions.
- **`test/`**: Unit tests for the CDK app.

### Database Directory (`database/`)

This directory contains database-related files and stores data for local persistance:

- **`.env`**: Environment variables for the database *(not stored in GitHub)*.
- **`.example.env`**: Example environment variables for reference.
- **`data/`**: Stores database data files *(not stored in GitHub)*.
- **`logs/`**: Stores database logs *(not stored in GitHub)*.

### Documentation Directory (`docs/`)

This directory contains documentation files for the project. It is implemented as a Git submodule and directly linked as a separate Git repository for the project's wiki pages. This setup allows for centralized management of documentation, making it easier to update and maintain the wiki content alongside the codebase. Visit the [Developer Guide](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Developer-Guide) Wiki page for more details.

### Frontend Directory (`frontend/`)

This directory contains the frontend code and related configurations. The structure is organized as follows:

- **`package.json`**: Specifies dependencies, scripts, and metadata for the frontend project.
- **`tsconfig.json`**: TypeScript configuration file, defining compiler options and project settings for the frontend.
- **`src/`**: The main source code for the frontend logic.
- **`public/`**: Contains static assets such as images, icons, and the HTML and CSS files.
- **`dist/`**: The output directory for the production build, containing optimized and minified files ready for deployment *(not stored in GitHub)*.

### Media Directory (`media/`)

This directory contains media assets such as images, icons, and design files. For example:

- **`roadmap-dark.svg`** and **`roadmap-light.svg`**: Images for the project roadmap.
- **`images/`**: Additional images used in documentation or the application.

### Scripts Directory (`scripts/`)

This directory contains utility scripts that automate various tasks in the project:

- **`installation.sh`**: A script to set up the project environment, install dependencies, and configure services like Docker and AWS. This script is necessary for the AWS EC2 instances deployment.
- Other potential scripts for deployment, database migrations, or maintenance tasks will be added in the future.

### Server Directory (`server/`)

This directory contains server-related configurations and files for hosting the application:

- **`Dockerfile`**: Defines the Docker image for the server, including build and runtime configurations.
- **`nginx.conf`**: Configuration file for the Nginx web server, handling HTTP requests and reverse proxying to the backend.
- **`logs/`**: Stores server logs, such as `access.log` and `error.log`, for monitoring and debugging *(not stored in GitHub)*.

---

This structure is designed to keep the project modular and organized, making it easier for developers to navigate and contribute. If you have any questions or suggestions, feel free to reach out or refer to the [Contributing](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Contributing) page.
