# Full Stack Open - Continuous Integration

This project is the "Pokedex" app from the [Full Stack Open: Continuous Integration](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-continuous-integration) course offered by the University of Helsinki. The application lets users browse a list of Pokémon and open a page with the details of each one. It is built with **React**, bundled with **Webpack** and served in production by a small **Express** server. The focus of the course is the **CI/CD pipeline**: linting, building, testing, deployment, versioning, notifications and health checks, all automated with **GitHub Actions**.

## 📜 Certificate of Completion

After completing all the exercises of the course, I earned the following certificate from the University of Helsinki:

**Continuous Integration Certificate**: [View Certificate](https://courses.mooc.fi/certificates/validate/nvhcy9757zvdv6a)

## 🧰 Tech Stack

| Area          | Technology                              |
| ------------- | --------------------------------------- |
| Frontend      | React, React Router, Axios              |
| Bundler       | Webpack and Babel                       |
| Server        | Node.js, Express                        |
| Linting       | ESLint                                  |
| Testing       | Jest, React Testing Library, Playwright |
| CI/CD         | GitHub Actions                          |
| Hosting       | Fly.io or Render                        |

## 🗂️ Project Structure

```
full-stack-open-ci-cd/
├── .github/
│   └── workflows/
│       ├── health-check.yml
│       ├── hello.yml
│       └── pipeline.yml
├── e2e-tests/
│   └── pokedex.spec.js
├── public/
│   ├── favicon.ico
│   └── index.html
├── src/
│   ├── App.jsx
│   ├── ErrorMessage.jsx
│   ├── index.jsx
│   ├── LoadingSpinner.jsx
│   ├── PokemonAbility.jsx
│   ├── PokemonList.jsx
│   ├── PokemonPage.jsx
│   ├── styles.css
│   └── useApi.js
├── test/
│   ├── App.jest.spec.jsx
│   ├── PokemonList.jest.spec.jsx
│   └── PokemonPage.jest.spec.jsx
├── .babelrc
├── .eslintrc.js
├── .gitignore
├── app.js
├── eslint.config.js
├── jest.setup.js
├── package-lock.json
├── package.json
├── playwright.config.js
├── README.md
└── webpack.config.js
```

## ✅ Pipeline Overview

### 🔍 Lint, build and test

- The pipeline installs the dependencies, lints the code with ESLint, creates a production build and runs the Jest tests.
- Playwright end-to-end tests check that the front page opens and that the user can navigate to the page of a Pokémon. The Playwright configuration starts the application itself.

### 🚢 Deployment

- The application is deployed automatically after a push to `main`. Pull requests run the checks without deploying.
- A health check verifies that the deployed application works.

### 🏷️ Versioning

- `anotherNick/github-tag-action` tags each release on `main` with a patch version bump.
- Tagging runs in a separate job that depends on the earlier jobs.
- A commit message containing `#skip` prevents both the deployment and the tag.

### 🔔 Notifications

- A Discord message reports a successful deployment of a new version or a failed build, with details of the commit that caused the failure.
- The webhook URL is not committed to the repository.

### 🩺 Periodic health check

- A separate workflow pings the deployed application on a schedule and can also be started manually with `workflow_dispatch`.

### 🛡️ Branch protection

- Status checks must pass before code is merged into `main`.

## ✅ Exercises Overview

During the development of the project in the Full Stack Open course, the following tasks were performed.

### 1: Warm up

- Wrote a short discussion of a CI setup for a language other than JavaScript/TypeScript: tools for linting, testing and building, alternatives to Jenkins and GitHub Actions, and self-hosted versus cloud-based environments.

### 2: The example project

- Created the exercise repository from the [fs-pokedex](https://github.com/fullstack-hy2020/fs-pokedex) example project.
- Installed the dependencies, ran the development server, the tests and the linter, and ran a production build locally.

### 3: Hello world!

- Created the first workflow, `.github/workflows/hello.yml`, which prints "Hello World!".

### 4: Date and directory contents

- Extended the workflow with steps that run `date` and `ls -l`. The output shows that the code is not available to a workflow by default.

### 5: Linting workflow

- Added a new workflow that lints the code on the GitHub Actions runner.

### 6: Fix the code

- Fixed the linting errors found in the workflow logs by specifying the proper environment for ESLint and silencing the rule for a single `console.log` line.

### 7: Building and testing

- Extended the workflow with the build and test steps.

### 8: Back to green

- Investigated the failing test and fixed the application code without changing the tests.

### 9: Simple end-to-end tests

- Set up Playwright in the same project and excluded `e2e-tests` from Jest.
- Wrote tests that open the front page and navigate to the page of a Pokémon.
- Added the `test:e2e` script, configured Playwright to start the application and included the tests in the pipeline.

### 10: Deploying your application to a cloud provider

- Deployed the application to a cloud provider (Fly.io or Render) and added the link to this README.

### 11: Automatic cloud deployments

- Made the deployment automatic as a part of the pipeline.

### 12: Health check

- Added a check which ensures that the deployed application is healthy.

### 13: Pull request

- Updated the workflow trigger to run on pull requests to `main`, then opened a pull request from a new branch.

### 14: Run the deployment step only for the main branch

- Added a condition so that the deployment runs only after a push or a merge to `main`:

```yaml
if: ${{ github.event_name == 'push' }}
```

### 15: Adding versioning

- Used `anothrNick/github-tag-action` to tag releases with a patch version bump.
- Configured tagging as a separate `tag_release` job that depends on the job which lints, tests and deploys.

### 16: Skipping a commit for tagging and deployment

- A commit message containing `#skip` prevents the deployment and the version tag.

**Example condition (simplified):**

```yaml
if: ${{ github.event_name == 'push' && !contains(join(github.event.commits.*.message, ' '), '#skip') }}
```

### 17: Adding protection to the main branch

- Protected the `main` branch so that all status checks must pass before merging.

### 18: Build status notification action

- Added Discord notifications for a successful deployment of a new version and for a failed build, with details of the commit that caused the failure.
- Kept the webhook URL out of the repository.

### 19: A more manageable workflow

- Split the workflow into logical jobs, so that independent jobs can run in parallel.

### 20: Periodic health check

- Created a separate scheduled workflow that pings the deployed application, with a `workflow_dispatch` trigger for manual runs.
- Simulated a failure to verify that the check detects it.

### 21: Your own pipeline

- Built a similar CI/CD pipeline for another application in a separate repository: [Phonebook-ci-cd](https://github.com/realNormanik/full-stack-open-phonebook-ci-cd)

### 22: Protect the main branch and ask for a pull request

- Required a review before merging, also for administrators.
- Opened a pull request, received a code review and merged it: [Pull request](https://github.com/realNormanik/full-stack-open-phonebook-ci-cd/pull/10)

### 23: Your GitHub repository

- Submitted the exercise repository, with links to the deployed Pokedex and the repository from exercises 21 and 22.

## 💻 Installation and Running

1. Clone the repository and go to its directory:

```bash
git clone https://github.com/realNormanik/full-stack-open-ci-cd.git
```

2. Install the dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm start
```

The application is available at [http://localhost:8080](http://localhost:8080).

### Production build

```bash
npm run build
npm run start-prod
```

The production server listens on port `5001` unless the `PORT` environment variable is set.

### Linting and tests

```bash
npm run eslint
npm test
npx playwright install chromium
npm run test:e2e
```

## 🚀 Demo

You can view a working version of the project here:
👉 [Vercel](https://part11-pokedex.vercel.app/)

## 🧠 Notes

- The frontend and the server are in the same repository, which simplifies the CI setup.
- The `e2e-tests` directory is excluded from Jest with `testPathIgnorePatterns`.
- Scheduled workflows use GitHub Actions minutes, so the health check should run rarely (at most once every 24 hours) once it has been verified.

## 📌 Conclusion

Completing the Continuous Integration course showed me how to build a CI/CD pipeline around an existing application: automated linting and tests, safe deployments from a protected main branch, versioned releases, notifications and regular health checks.