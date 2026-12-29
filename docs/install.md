# Installing Ophiron

Ophiron is installed from ready-made Docker images: nothing is built on your server, and no source code is needed.
The install files (`docker-compose.yml`, `.env.example` and the install, update, backup and restore scripts) and the
step-by-step guide arrive in this repository with the first public release, **2026.12-GA**. Watch the repository
(**Watch > Custom > Releases**) to hear when it is out.

## What you will need

| | Small team (up to about 10 designers) |
|---|---|
| Operating system | Linux, 64-bit Intel or AMD (`linux/amd64`); ARM follows in a later release |
| Software | Docker 24 or later with Docker Compose v2 |
| Processor | 4 cores |
| Memory | 8 GB |
| Disk | 40 GB free |
| Network | Ports 80 and 443 for HTTPS, or 8088 (Web Studio) and 8089 (Ops Center) on a closed network |
| Browser | A current Chrome, Edge, Firefox or Safari on a laptop or desktop screen of at least 1366 × 768 |

Phones and touch tablets are not supported: they get a message instead of the app.

## What the installation will do

1. `install.sh` checks Docker and the server, makes every password and key for this installation (there are no
   default passwords), starts Web Studio, Ops Center and the built-in Job Engine, and prints the addresses and the
   first administrator's password.
2. At the first sign-in you set up two-step sign-in with an authenticator app and keep the recovery codes safe.
3. In the Ops Center you create projects and users; in Web Studio you design and run jobs. More Job Engines, on Linux,
   Windows or in Docker, are added from the Ops Center.
4. `update.sh` backs up and moves to a new release; `backup.sh` and `restore.sh` keep the database and the project
   history safe.

Each image is scanned for known vulnerabilities, comes with a list of its contents, and is signed, so you can check
that it was built by Panton Data's release pipeline.
