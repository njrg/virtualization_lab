# Lab: Shared Development Environment

**Course**: Virtualization and Cloud @ IT-högskolan
**Author**: Nico Raag

## Scenario Summary

The lab focuses on setting up a shared development environment for a fictional service called "Mixologyfy". The goal is to use Vagrant for development/testing and Docker for production deployment, ensuring consistency and collaboration across the DevOps team.

## My Approach & Solutions

### Task 1: Vagrant Setup
- **Objective**: Set up a Vagrant environment for development and testing.
- **My Solution**:
  - Used Vagrant with AlmaLinux 9 as the base box.
  - Configured the Vagrantfile to provision the VM with necessary tools and dependencies.
  - Used `pyproject.toml` to define dependencies (see [pyproject_vagrant.diff](pyproject_vagrant.diff) for original version used during task 1).
  - Assumed Vagrant for dev/testing (and Docker for production), influencing setup decisions.

### Task 2: Docker Deployment
- **Objective**: Containerize the application for production deployment.
- **My Solution**:
  - Created a `Dockerfile` to build a production-ready image.
  - Ensured the image was lightweight and included only necessary dependencies.
  - Updated dependencies in `pyproject.toml` to match task requirements (see [pyproject_vagrant.diff](pyproject_vagrant.diff) for changes)
  - Used `docker compose` to define and manage the multi-container setup, including the app and its associated database.
  - Configured `docker-compose.yml` with health checks, restart rules, and build context for reliable deployment.
  - Deployed the stack using `docker compose up --build` and verified the setup.

## Files & Configuration
- `Vagrantfile`: Vagrant configuration for the AlmaLinux 9 VM, including provisioning scripts for development tools.
- `run-mixologyfy`: Wrapper script to set environment variables and run the app from
  a virtual environment.
- `Dockerfile`: Docker configuration for building the production image of the Mixologyfy service.
- `docker-compose.yml`: Docker Compose configuration for orchestrating the app and database.

## Reflection
- Learned the importance of separating dev and prod environments for consistency.
- Gained experience in automating environment setup with Vagrant and Docker.

## License
- **Code/Configs**:
  - `run-mixologyfy`: Licensed under [GPL-3.0](LICENSE-GPL) (original script logic).
  - `Vagrantfile`, `Dockerfile`, `docker-compose.yml`: boilerplate/configs provided as is/public domain (custom logic licensed under GPL-3.0 if applicable).
- **Lab Report**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (documentation and original comments).
- **Third-Party Materials**: Instructions or assets from the course are © Menacit AB and licensed under CC BY-SA 4.0 (see respective files).
