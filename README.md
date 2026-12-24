# CircleCI

A practice repository for learning CircleCI continuous integration. It contains a minimal pipeline definition rather than an application, so the focus is on how the CI configuration is structured.

## Pipeline

The configuration lives in `.circleci/config.yml` (config version 2.1):

- **Job:** `build` runs in an `alpine:3.15` Docker executor.
- **Step:** a single `run` step ("The First Step") that prints `Hello world` and `this is the delivery pipeline`, verifying that the pipeline executes.
- **Workflow:** `build-workflow` runs the `build` job, so the job is triggered on pushes to the repository once the project is connected in CircleCI.

## Setup notes

- Connect this repository as a project in CircleCI for the pipeline to run on push.
- The Docker executor currently declares Docker Hub authentication with the placeholder username `mydockerhub-user` and the password read from the `DOCKERHUB_PASSWORD` environment variable. Replace the username with a real Docker Hub account and set `DOCKERHUB_PASSWORD` in the CircleCI project settings — or remove the `auth` block entirely, since the public `alpine` image does not require authentication to pull.
