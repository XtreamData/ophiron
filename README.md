<p align="center"><img src="docs/images/ophiron-icon.svg" alt="Ophiron" width="112"></p>

# Ophiron

Design, version and run data integration jobs in the browser, as a team, with a controlled path from design to
production.

**Coming soon: the first public release, 2026.12-GA.** © 2026 Panton Data.

![A job open in Ophiron Web Studio: the project's jobs on the left, the job's flow on the canvas](docs/images/web-studio-job.png)

## What is Ophiron Web Studio

Ophiron Web Studio is a web-based designer for data integration jobs. You draw a job on a canvas: read from files,
databases, cloud storage and APIs, transform and join the data, and write it where it needs to go. Ophiron turns the
job into Java, runs it on a Job Engine and shows the rows flowing through each link as it runs.

Ophiron has two applications that work as one:

- **Ophiron Web Studio**, where designers build, test and version jobs.
- **Ophiron Ops Center**, where operators deploy released jobs to environments such as DEV, QA and PROD, schedule
  them, chain them in execution plans and watch every run. It also manages users, projects, Job Engines and settings.

What it does:

- **A visual designer** with more than 700 components for files, databases, cloud storage, messaging, APIs and
  orchestration, a tMap editor, schemas, contexts and routines.
- **Teamwork:** several people in the same projects, with roles, edit locks, full history and automatic versions
  (Draft, Release candidate, Released).
- **Runs anywhere:** Job Engines on Linux, Windows or in Docker, added and updated from the Ops Center. They keep
  running while the studio cannot be reached.
- **Production ready:** schedules, retries, time limits, email alerts, execution plans and an audit trail of who did
  what.
- **Secure by default:** two-step sign-in, single sign-on with OpenID Connect, encrypted passwords and HTTPS set-ups.

It can also import existing Talend Open Studio and Talaxie projects.

## What problem does it solve

Data integration teams often build jobs in desktop tools that live on each person's computer. That brings the same
problems again and again:

- every designer installs and maintains a heavy desktop application;
- sharing work means exporting and importing files, and nobody is sure which version is the right one;
- the path from a designer's computer to a production server is manual, so runs, schedules and failures are hard to
  follow;
- teams that relied on Talend Open Studio lost their free, maintained tool when it reached its end of life.

Ophiron moves all of this into the browser and onto a server the team shares. Nothing is installed on the designers'
computers, every change is kept and versioned, and a released job goes to production in a few clicks, where it is
scheduled, watched and retried.

## Purpose

Ophiron gives data teams one place to design, release and run their data integration, with the control that
production work needs:

- **Designers** build and test jobs together, without desktop installs.
- **Data Ops** deploy released versions, schedule them and act when a run fails.
- **Administrators** manage users, access, Job Engines and security in one place, with an audit trail.

## Install

Ophiron runs from ready-made Docker images on a Linux server. The [installation guide](docs/install.md) lists what you
need; the install files and the step-by-step guide arrive here with 2026.12-GA. To hear when it is out, watch this
repository (**Watch > Custom > Releases**).

## Contact and bug reports

- **Bugs:** open an [issue](https://github.com/XtreamData/ophiron/issues/new/choose) and choose **Bug report**. Say
  which version you use (user menu > **About**) and what you did.
- **Ideas, requests and questions:** open an issue and choose **Feature request**.
- **Security weaknesses:** report them privately, as [SECURITY.md](SECURITY.md) explains, never in a public issue.

## Milestones and roadmap

Nine milestones are done or nearly done: the designer, the build service and Job Engines, metadata, the Ops Center,
about 600 components added as plug-ins, and Job Engines on Linux, Windows and Docker. Next comes the first public
release, 2026.12-GA, with ready-made Docker images. See [milestones and roadmap](docs/ROADMAP.md).

## Licence

Ophiron, © 2026 Panton Data, is licensed under the [Elastic License 2.0](LICENSE): you may use it free of charge, but
not offer it to others as a managed service. It is built on the Talend Open Studio and Talaxie Open Studio components
and frameworks (Apache 2.0); see [NOTICE](NOTICE). Talend is a trademark of its owner; Ophiron is not made or endorsed
by Talend.
