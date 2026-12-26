# CircleCI

A practice repository for learning CircleCI continuous integration. It contains a minimal pipeline definition rather than an application, so the focus is on how the CI configuration is structured.

## Pipeline

The configuration lives in `.circleci/config.yml` (config version 2.1):

- **Job:** `build` runs in an `alpine:3.15` Docker executor.
- **Step:** a single `run` step ("The First Step") that prints `Hello world` and `this is the delivery pipeline`, verifying that the pipeline executes.
- **Workflow:** `build-workflow` runs the `build` job, so the job is triggered on pushes to the repository once the project is connected in CircleCI.

## Setup notes

- Connect this repository as a project in CircleCI for the pipeline to run on push.
- The `alpine:3.15` image is public, so no Docker Hub authentication is needed. If you switch to a private image, add an `auth` block with your own Docker Hub username and a `DOCKERHUB_PASSWORD` environment variable set in CircleCI project settings.
