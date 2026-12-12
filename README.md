# Lab 3 – CI/CD with GitHub Actions

A simple CI/CD workflow built with GitHub Actions.

## Structure

```
.github/
└── workflows/
    └── ci-cd.yml
```

## How it works

- **Trigger:** the workflow runs on every `push` to the `main` branch.
- **job1:** runs on `ubuntu-latest` and executes three steps:
  - `Hello` prints "Hello World"
  - `Welcome` prints "Welcome to Simple CI/CD"
  - `Show Directory` prints the working directory (`pwd`)
- **job2:** uses `needs: job1`, so it waits until job1 finishes successfully, then runs its own steps.

By default, jobs run in parallel. `needs` makes them run one after the other (job1 → job2).

## Viewing the results

Open the repository's **Actions** tab, select the latest **Simple CI/CD Demo** run, and you will see job1 connected to job2.
