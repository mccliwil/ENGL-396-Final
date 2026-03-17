# Testing

## Running a Simulator Build

As referenced in [Overview for Developers](conceptual_dev.md#overview-for-developers), the app is built on three repositories. When testing new features, improved UI, or other software changes, it is important to view your changes with actual data before submitting a PR.

### What You Need

- Xcode and iOS Simulator installed. See [Core Tools](reference_dev.md#core-tools).
- PostgreSQL. See [Core Tools](reference_dev.md#core-tools).

From onboarding docs:

- Properly cloned repositories set up under a single `Dispatch` folder.
- Expo access.
- Ruby and Bundler for `dispatch-backend`.
- The correct Node version for `dispatch-app` and `dispatch-hub`.
- `.env` files set up in each repository, especially API base URLs.

### Step 1 - Open iOS Simulator and Install Demo Apps

![Expo projects view](md_images/tasks_testing_expo-projects.png)

![Expo development builds view](md_images/tasks_testing_expo-development-builds.png)

1. Open the Simulator app included with Xcode.
2. Choose the target device: **Device > iOS 26.2 > iPad (8th generation)**.
3. Install the Dispatch app:
   1. Sign in to the Dispatch Expo account.
   2. Select either the Dispatch Hub app or the Dispatch Patient app.
   3. Download a development or simulator build.
   4. Wait for the `.app` file to download.
   5. Drag and drop the `.app` file onto the open simulator.

### Step 2 - Start `dispatch-backend`

Starting the backend is required whether testing changes on the patient or staff app.

1. Open a terminal in the `dispatch-backend` repository and install dependencies.

```bash
cd /…/Dispatch/dispatch-backend
bundle install
```

2. Set up the database.

```bash
rake db:create
rake db:schema:load
```

3. Start Redis and Sidekiq.

```bash
brew services start redis
bundle exec sidekiq --verbose
```

4. Open another terminal tab and seed the database.

```bash
cd /…/Dispatch/dispatch-backend
rake db:seed
```

5. Start the Rails server.

```bash
./bin/rails s
```

#### Important Notes

- Keep Redis, Sidekiq, and Rails running while testing.

### Step 3a - Start Metro for Patient App

Open a separate terminal tab so you do not interrupt Redis, Sidekiq, or Rails.

```bash
cd /…/Dispatch/dispatch-app
env -u CI npx expo start --dev-client --localhost -c
```

### Step 3b - Start Metro for Hub App

```bash
cd /…/Dispatch/dispatch-hub
env -u CI npx expo start --dev-client --localhost -c
```

#### Important Notes

- The Hub app launches into a development screen where you must select the server. Your localhost should appear automatically.
- The patient app launches directly into the patient view as long as the backend is running.
- Use `env -u CI` so reload and watch mode work.
- Use `-c` to clear the Metro cache after dependency or configuration changes.

## Testing and Submitting Changes

### Step 0 - Set Up a Branch

1. Before making changes to any repository, create a branch from `main`.
2. Move into the repository you want to work in.

```bash
cd /…/Dispatch/dispatch-<backend|app|hub>
```

3. Update `main` and confirm that your working tree is clean.

```bash
git pull origin main
git status
```

The output should say that your branch is up to date with `origin/main` and that your working tree is clean.

4. Create a new branch.

```bash
git checkout -b <new-branch-name>
```

5. Use one of these naming conventions:
   - `feature/<feature-name>` for specific or large features.
   - `bugfix/<bug-name>` for bug or error correction.
   - `task/<task-description>` for refactors, optimizations, or other minor changes.

### Step 1 - Run RSpec Tests (Backend Only)

1. Run the backend RSpec test suite before submitting a PR.

```bash
cd /…/Dispatch/dispatch-backend
rspec
```

### Step 2 - Create a Pull Request and Wait for Agent Review

1. Commit your changes and push your branch to remote.
2. Open a pull request on your new branch.
3. Write a clear and detailed PR description so the AI reviewers can match your code to your intent.
4. Wait about 5 minutes for the AI review bots, **Sentry** and **CharlieCodes**, to finish.
5. Review their feedback.
6. Address valid comments in new commits or dismiss comments that are invalid.
7. Request human review.
