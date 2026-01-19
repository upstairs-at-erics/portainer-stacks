# Portainer Stacks Repository

This repository serves as the central location for all Docker stack files used within our Portainer environment.  
It provides a structured, version-controlled home for the deployment of web applications, supporting services, and infrastructure components.

## Purpose

A clean, organised collection of stack definitions that can be deployed directly through Portainer’s Git-based stack deployment feature.  

- Consistent, repeatable deployments  
- Clear version history and change tracking  
- A single source of truth for all service configurations  
- Easy rollback and auditing of changes  

## Web Application Hosting

Many of the stacks in this repository are designed specifically for hosting web applications.  
They support:

- **Port 80 (HTTP)** endpoints  
- **Websecure (HTTPS)** endpoints  
- **Automatic certificate provisioning** via Traefik or other reverse proxies  
- **Routing rules** for multiple domains and subdomains  
- **Scalable, containerised deployments** for public-facing services  

This structure allows web apps to be deployed cleanly behind a reverse proxy, with SSL termination, health checks, and routing handled automatically.

## Structure

Each stack is stored as an individual `.yml` file.  
Typical examples include:

- Application containers  
- Reverse proxy configurations  
- Monitoring tools  
- Supporting services (databases, queues, workers)  

Stacks are written to be:

- Portable  
- Declarative  
- Easy to understand  
- Ready for GitOps-style deployment  

## Usage

To deploy a stack in Portainer:

1. Navigate to **Stacks → Add Stack**  
2. Select **Repository**  
3. Enter this repository URL  
4. Choose the stack file path (e.g., `uptime-kuma.yml`)  
5. Deploy  

Portainer will pull the stack directly from GitHub and keep it in sync with future updates.

## Notes

- Ensure that any required environment variables or secrets are configured in Portainer before deployment.  
- Certificate management is handled by the reverse proxy (e.g., Traefik) and not by individual stacks.  
- Stacks are designed to run on Docker standalone Docker depending on the service.  

---

