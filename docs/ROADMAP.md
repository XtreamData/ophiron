# Milestones and roadmap

Where Ophiron stands and what comes next. What changed in each release is on the [Releases](https://github.com/XtreamData/ophiron/releases) page.
Last updated: 29 December 2026 (Web Studio 0.71.2, Ops Center 0.37.0).

## Milestones

| # | Milestone | What it brings | Status |
|---|---|---|---|
| 1 | Foundation | Web app, server, PostgreSQL, accounts and roles | Done |
| 2 | Job model and import | Jobs stored as validated JSON; import of Talend Open Studio and Talaxie projects with a report | Done |
| 3 | Repository | Edit locks, full history, automatic semantic versions, Draft, Release candidate and Released | Done |
| 4 | Designer | Canvas, palette, links, settings, schemas, contexts, job settings, routines, problems, tabs | Done |
| 5 | Build and run | Jobs built into runnable Java with the original component templates; runs on a Job Engine with live statistics; child jobs | Done |
| – | tMap editor | Mapping lines, filters, expression editor and builder, auto map, live checks, tester | Done |
| 6 | Metadata | Database connections for every installed database, connections to services, file schemas, saved queries | Done |
| 7 | Ops Center | Environments and deployment, schedules, execution plans, monitoring and email alerts, error handling and retries, users and single sign-on, audit trail, projects and access | Done, except the API and command line (7I) |
| 8 | Components | Components as plug-ins added without a restart; about 600 components unlocked in batches; schemas from the database and data type mappings; editors for tRowGenerator, slowly changing dimensions and ELT; tJDBC and Snowflake components; change data capture from PostgreSQL | Mostly done (see below) |
| 9 | Job Engines | Linux, Windows and Docker Job Engines added from the Ops Center; live figures; pinned jobs; self-update, drain and restart; offline buffering; folders jobs may use | Done, except labels |

## Next

| When | What |
|---|---|
| 2026.12-GA | The first public release: ready-made Docker images for both applications, a public install repository, a fresh-install and update test, and a load and resilience test |
| 2026.12.x | Fix releases; images for ARM servers (`linux/arm64`) |
| 2027.03-GA | Editions and a licence key: a free Community edition, with a key for more users, more Job Engines and single sign-on |

## Planned, not scheduled

- **API and command line** for deployments and runs, for CI/CD pipelines (milestone 7I).
- **Job Engine labels**, to send a job to the engines that have what it needs (milestone 9, phase 2C).
- **Components:** multi-schema files (8E E3), the XML batch with tXMLMap, tWebService (8E E5), Choose table, Guess
  query and Guess schema for tJDBC and Snowflake, database connections for Hive, HBase, Impala and MapR-DB, SAP HANA.
- **One-colour component icons** that follow light and dark themes.
- **A Job Engines page** of its own in the Ops Center.
- **Alerts** in Microsoft Teams and Slack, besides email.
- **A macOS installer** for Job Engines.
- **Java 25** for the platform, with Java 21 or 25 chosen per Job Engine.

## Not planned for now

- Git branches and syncing with outside Git repositories: Ophiron's own versions, history and backups cover them.
- Talend MetaServlet compatibility.

Ideas and requests are welcome: open an [issue](https://github.com/XtreamData/ophiron/issues).
