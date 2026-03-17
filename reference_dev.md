# Common Tools and Commands Reference

## Core Tools

This reference describes the core tools used by Dispatch for development, along with relevant commands used to activate or best use tools.

## Ruby on Rails and Backend Commands

The `dispatch-backend` repository runs on Ruby on Rails. It handles the API, data storage, background jobs, smoke tests, and internal operational logic.

Common backend commands:

- Install Ruby dependencies: `bundle install`
- Create the local database: `rake db:create`
- Load schema into database: `rake db:schema:load`
- Seed the database with test data: `rake db:seed`
- Start the rails server: `./bin/rails s`
- Run the backend test suite: `bundle exec rspec`

*Example: Run these commands when setting up the backend locally or validating backend changes before opening a PR.*

## PostgreSQL

PostgreSQL is the primary local database used by the backend. It must be running for the backend to function correctly.

Download at: https://www.postgresql.org/download/

*Troubleshooting / example use: If Rails starts but data does not load correctly, confirm the database has been created, the schema has been loaded, and seeds have been run.*

## Redis

Redis is required for backend background-job processing (via Sidekiq).

Install Redis (one-time setup):

1. Install Homebrew from https://brew.sh/
2. Install Redis with `brew install redis`.

Start Redis with: `brew services start redis`

*Note: If Redis is not running, backend jobs and related local testing can fail.*

## Sidekiq

Sidekiq processes background jobs for the backend.

Start Sidekiq with: `bundle exec sidekiq --verbose`

## Expo

The frontend apps are distributed and updated through Expo. Expo is used for development builds, simulator builds, and OTA updates.

Start the Expo development server: `env -u CI npx expo start --dev-client --localhost -c`

*Example: After navigating to the patient app repo, use the above command to start a development server. Opening a simulator on your device, then accessing the Simulator build patient app (installed via drag-and-dropping the relevant `.app` from the Expo web account), the running server will be available to select and begin testing.*

*Note: Ensure you've been granted permissions to the Dispatch Care organization to access the newest simulator builds.*

## Xcode and Simulator

Xcode and the iOS Simulator are used to test frontend changes locally. A running simulator can install `.app` builds acquired from the Expo web account.

Download on the App Store, or at: https://developer.apple.com/xcode/

# Branch Structure Reference

This reference guides a developer on branch creation according to our policy and PR expectations.

## Create a Branch from `main`

Before making changes, update your local copy of `main` and confirm your working tree is clean.

```bash
git pull origin main
git status
git checkout -b <new-branch-name>
```

Expected command line return: `Your branch is up to date with origin/main, working tree clean`

## Branch Naming Convention

### `feature/<feature-name>`

Use for larger or user-facing features.

Example: `git checkout -b feature/add-room-filtering`

### `bugfix/<bug-name>`

Use for bug fixes and error corrections.

Example: `git checkout -b bugfix/fix-call-status-sync`

### `task/<task-name>`

Use for refactors, cleanup, optimizations, or smaller internal work.

Example: `git checkout -b task/cleanup-device-helpers`

## Pull Request Expectations

Push the branch to remote and open a pull request in GitHub. Write a clear description so reviewers and AI tools can understand your intent. Wait for automated review to finish, address valid comments, and request human review before merging.

Note: Backend changes should pass `bundle exec rspec` before a PR is opened.

# Data Model and Backend Entities Reference

This reference summarizes the main Rails models used in Dispatch and how they connect and surface in ForestAdmin, our data-surfacing warehouse tool. For more information on effective use of Forest for non-developers, please see our company documentation.

![ForestAdmin models view](md_images/reference_data-model-forestadmin.png)

## Organizations

The core unit model, such as a hospital floor or unit.

Organizations connect to rooms, devices, roles, care providers, and configuration.

## Rooms

Physical patient rooms inside an organization. A room belongs to an organization and room type, usually has one patient device, and can have many calls and care provider assignments.

## Care Providers

Staff records synced from the EHR. Care providers connect to organizations and roles through memberships, and to rooms through assignments.

## Devices

Physical Dispatch devices. Devices use a shared base model with types such as PatientDevice, StaffDevice, HubDevice, and HousekeepingDevice.

## Calls

Patient or staff requests. Calls belong to an organization, room, and call type, and usually move through statuses such as open, dispatched, resolved, and cancelled.

## Supporting Models

Room types, call types, call options, roles, and subscriptions drive routing and determine which roles and devices receive notifications.

## High-Level Relationships

- **Hospital** -> Organizations
- **Organization** -> Rooms, Devices, Roles, Configuration
- **Room** -> Calls
- **RoomType + CallType** -> CallOption
- **Role + Subscription + Device** -> Notification routing
- **CareProvider** -> Organization/Role (through memberships)
- **CareProvider** -> Room (through assignments)

## Where to Find These Models

Core Rails models live in `dispatch-backend/app/models/`. Custom Forest Admin collections live in `dispatch-backend/lib/forest_liana/collections/`. Forest is mounted at `/forest`. Data warehouse models are excluded from Forest.
