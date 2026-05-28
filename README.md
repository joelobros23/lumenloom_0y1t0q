# LumenLoom - N0F1UVW

![Build Status](https://img.shields.io/github/workflow/status/your_org/lumenloom/ci.yml?style=flat-square&label=CI)
![Code Climate](https://img.shields.io/codeclimate/maintainability/your_org/lumenloom?style=flat-square)
![Test Coverage](https://img.shields.io/codecov/c/github/your_org/lumenloom?style=flat-square)
![License](https://img.shields.io/github/license/your_org/lumenloom?style=flat-square)
![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg?style=flat-square)
![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue.svg?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/your_org/lumenloom?style=flat-square)
![Stars](https://img.shields.io/github/stars/your_org/lumenloom?style=social)

**LumenLoom - Weaving Brilliance, Together.**

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [Vision & Mission](#vision--mission)
    *   [Problem Solved](#problem-solved)
    *   [Core Philosophy](#core-philosophy)
*   [Key Features](#key-features)
*   [Screenshots](#screenshots)
*   [Technology Stack](#technology-stack)
    *   [Backend](#backend)
    *   [Frontend](#frontend)
    *   [Database & Caching](#database--caching)
    *   [Background Jobs](#background-jobs)
    *   [Testing](#testing)
    *   [DevOps & Deployment](#devops--deployment)
    *   [Code Quality & Linting](#code-quality--linting)
*   [Prerequisites](#prerequisites)
*   [Installation Guide](#installation-guide)
    *   [1. Clone the Repository](#1-clone-the-repository)
    *   [2. Install Ruby & Bundler](#2-install-ruby--bundler)
    *   [3. Install JavaScript Dependencies](#3-install-javascript-dependencies)
    *   [4. Database Setup](#4-database-setup)
    *   [5. Environment Variables](#5-environment-variables)
    *   [6. Start Auxiliary Services](#6-start-auxiliary-services)
    *   [7. Run the Rails Server](#7-run-the-rails-server)
    *   [8. Access the Application](#8-access-the-application)
*   [Configuration](#configuration)
    *   [Database Configuration](#database-configuration)
    *   [Mailer Configuration](#mailer-configuration)
    *   [Cloud Storage Configuration](#cloud-storage-configuration)
*   [Running Tests](#running-tests)
*   [Code Style & Quality](#code-style--quality)
*   [Deployment](#deployment)
    *   [Pre-Deployment Checks](#pre-deployment-checks)
    *   [Typical Deployment Flow](#typical-deployment-flow)
    *   [Dockerized Deployment (Recommended)](#dockerized-deployment-recommended)
*   [Contributing](#contributing)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Contributing Code](#contributing-code)
    *   [Commit Message Guidelines](#commit-message-guidelines)
    *   [Pull Request Guidelines](#pull-request-guidelines)
    *   [Code of Conduct](#code-of-conduct)
*   [Roadmap](#roadmap)
*   [Support](#support)
*   [Team](#team)
*   [License](#license)
*   [Acknowledgments](#acknowledgments)

---

## About the Project

Welcome to **LumenLoom - N0F1UVW**, an innovative and powerful platform designed to empower creators, teams, and individuals to bring their ideas to life with unprecedented clarity and collaboration. In a world where creative projects often suffer from fragmented workflows, siloed communication, and disparate tools, LumenLoom emerges as the unifying fabric. It's more than just a project management tool; it's an ecosystem for inspiration, ideation, execution, and showcasing.

Imagine a digital workspace where your thoughts, designs, code, and content seamlessly intertwine, illuminated by shared vision and a collective drive. LumenLoom provides the structure and flexibility to manage diverse projects, from software development and graphic design to content creation and academic research, fostering an environment where every "lumen" (a unit of light) of an idea can be woven into a brilliant "loom" of accomplishment.

Built with the robustness and elegance of Ruby on Rails, LumenLoom is engineered for scalability, security, and a delightful user experience. We believe that technology should amplify human creativity, not complicate it, and LumenLoom stands as a testament to that philosophy.

### Vision & Mission

Our **vision** is to be the indispensable platform for creative collaboration, where every idea, regardless of its nascent stage, finds the support and tools to flourish into a tangible masterpiece. We envision a global community of innovators, artists, and problem-solvers who can seamlessly connect, share, and build together.

Our **mission** is to provide a comprehensive, intuitive, and secure online environment that integrates essential project management, communication, and resource-sharing functionalities. We aim to reduce friction in creative workflows, enhance team synergy, and provide robust tools that adapt to the unique needs of various creative disciplines, thereby accelerating the journey from concept to realization.

### Problem Solved

Traditional project management tools often fall short when it comes to the fluid and iterative nature of creative work. Common challenges include:

*   **Fragmented Tooling:** Teams often juggle multiple applications for communication (Slack), file sharing (Drive/Dropbox), task management (Trello/Jira), and version control (GitHub), leading to context switching and information silos.
*   **Lack of Context:** Discussions about creative assets are often separated from the assets themselves, making it hard to track feedback and revisions.
*   **Inefficient Collaboration:** Real-time collaboration features are frequently rudimentary, hindering spontaneous ideation and quick iteration.
*   **Visibility Gaps:** Stakeholders and team members struggle to get a holistic view of project progress, resource allocation, and dependencies.
*   **Security Concerns:** Sensitive creative assets and intellectual property are often scattered across various less-secure consumer-grade platforms.

LumenLoom addresses these pain points by offering a unified ecosystem designed from the ground up to support the dynamic requirements of creative endeavors.

### Core Philosophy

*   **Unified Experience:** All essential tools and communication channels reside under one roof.
*   **Contextual Collaboration:** Feedback, discussions, and decisions are directly tied to the project elements they concern.
*   **Empowering Creativity:** Provide tools that remove obstacles, allowing creators to focus on their craft.
*   **Scalability & Performance:** Built on a robust tech stack to handle growing user bases and complex projects.
*   **Security & Privacy:** Prioritize the protection of intellectual property and user data.
*   **Intuitive Design:** A clean, user-friendly interface that minimizes learning curves and maximizes productivity.

---

## Key Features

LumenLoom comes packed with a suite of powerful features designed to streamline your creative workflow and foster seamless collaboration:

*   **Intuitive Project Dashboard:**
    *   Centralized view of all active projects, deadlines, and team members.
    *   Quick access to project settings, recent activities, and notifications.
    *   Customizable widgets to display key metrics and progress.
*   **Comprehensive Project Management:**
    *   **Kanban Boards:** Visualize tasks, track progress, and manage workflows with drag-and-drop simplicity.
    *   **Gantt Charts (Upcoming):** Plan timelines, dependencies, and critical paths for complex projects.
    *   **Task Assignment & Tracking:** Assign tasks to specific team members, set priorities, and monitor status updates.
    *   **Time Tracking:** Log hours spent on tasks for accurate project billing and resource allocation.
*   **Advanced User & Team Management:**
    *   **Role-Based Access Control (RBAC):** Define granular permissions for different user roles (Admin, Project Manager, Editor, Viewer).
    *   **Team Creation & Management:** Easily form and manage project teams, inviting members with specific roles.
    *   **User Profiles:** Rich profiles showcasing skills, portfolios, and project contributions.
*   **Integrated Communication Suite:**
    *   **Real-time Project Chat:** Dedicated chat channels for each project, keeping conversations contextual.
    *   **Direct Messaging:** Private communication between individual users.
    *   **Comment Threads:** Attach comments and feedback directly to tasks, files, and project assets.
    *   **Announcement Board:** Broadcast important updates to the entire team or specific projects.
*   **Secure File & Asset Management:**
    *   **Cloud Storage Integration:** Seamlessly upload, store, and manage project files (documents, images, videos, audio).
    *   **Version Control for Files:** Track file revisions, revert to previous versions, and compare changes (for supported file types).
    *   **Preview Functionality:** In-app previews for common file formats without needing external software.
    *   **Sharing & Permissions:** Control who can view, edit, or download specific files.
*   **Dynamic Notification System:**
    *   Real-time notifications for task assignments, comments, file uploads, and project updates.
    *   Configurable notification preferences (email, in-app, desktop push).
*   **Powerful Search & Filtering:**
    *   Global search functionality across all projects, tasks, files, and discussions.
    *   Advanced filtering options to quickly find specific information.
*   **Reporting & Analytics (Pro Feature):**
    *   Generate reports on project progress, team performance, and resource utilization.
    *   Visualize key data with interactive charts and graphs.
*   **API for Integrations (Upcoming):**
    *   Robust API to allow integration with external tools and services, expanding LumenLoom's capabilities.
*   **Responsive Design:**
    *   Fully optimized for a seamless experience across desktops, tablets, and mobile devices.

---

## Screenshots

*(Placeholder: This section would typically contain images or GIFs demonstrating the user interface and key features of LumenLumen. For example:)*

![Project Dashboard Screenshot](https://via.placeholder.com/1200x600?text=Project+Dashboard+View)
*A glimpse of the intuitive project dashboard, showing active projects and key metrics.*

![Kanban Board Screenshot](https://via.placeholder.com/1200x600?text=Kanban+Board+for+Task+Management)
*Visualizing tasks and progress with the flexible Kanban board.*

![File Management Screenshot](https://via.placeholder.com/1200x600?text=Integrated+File+Management)
*Securely manage and preview project files within LumenLoom.*

---

## Technology Stack

LumenLoom is meticulously crafted using a modern, robust, and scalable technology stack. Our choices reflect a commitment to performance, maintainability, and developer happiness.

### Backend

*   **Ruby on Rails (v7.1.3):** The cornerstone of our application, providing convention-over-configuration for rapid development, a rich ecosystem, and powerful ORM. Rails 7 brings significant improvements in performance, frontend integration, and developer experience.
*   **Ruby (v3.2.2):** The elegant and dynamic language powering Rails, chosen for its expressiveness and extensive libraries.
*   **Puma (v6.x):** A fast and concurrent web server for Ruby applications, optimized for multi-threaded Rails deployments.
*   **Active Job:** For declarative background job processing.
*   **Action Cable:** Enables real-time features like chat and notifications with WebSockets, integrated directly into the Rails framework.
*   **Devise (v4.9.x):** A flexible authentication solution, providing robust user registration, login, password recovery, and more.
*   **Pundit (v2.3.x):** A lightweight and powerful authorization gem, ensuring fine-grained control over user permissions and actions.
*   **Active Storage:** For handling file uploads and attachments, seamlessly integrating with cloud storage providers like AWS S3 or Google Cloud Storage.
*   **Rails API:** Used for specific endpoints where a lighter, API-only response is beneficial, supporting potential future mobile app development.

### Frontend

*   **HTML5 & CSS3:** The foundational languages for web content and styling.
*   **Tailwind CSS (v3.x):** A utility-first CSS framework that allows for rapid UI development directly in your markup, providing highly customizable designs without writing custom CSS.
*   **Stimulus (v3.x):** A modest JavaScript framework by Basecamp (creators of Rails) that augments HTML with just enough behavior, keeping JavaScript minimal and well-structured, perfectly complementing the Rails philosophy.
*   **esbuild:** A blazing-fast JavaScript bundler used by default in Rails 7 for asset compilation, ensuring quick development cycles and optimized production builds.
*   **Hotwire (Turbo & Stimulus):** Leverages server-side rendering with sprinkles of JavaScript to deliver a rich, app-like experience without the complexity of a single-page application (SPA) framework. Turbo Drive handles page transitions, Turbo Frames for partial page updates, and Turbo Streams for real-time content changes.
*   **Action Text:** A rich text editor that provides editing capabilities for structured content, integrated with Active Storage for image and file attachments.

### Database & Caching

*   **PostgreSQL (v14.x):** Our primary relational database, chosen for its robustness, reliability, advanced features (JSONB, full-text search), and strong community support, making it ideal for scalable applications.
*   **Redis (v7.x):** Used as a high-performance in-memory data store for caching, session management, and as a backend for Sidekiq (our background job processor). It significantly speeds up data retrieval and offloads the primary database.

### Background Jobs

*   **Sidekiq (v7.x):** A robust, high-performance background job processing system for Ruby. It handles asynchronous tasks such as sending emails, processing images, generating reports, and performing complex calculations without blocking the main web request thread, ensuring a smooth user experience.

### Testing

*   **RSpec (v3.x):** The leading behavior-driven development (BDD) framework for Ruby, used for writing comprehensive unit, integration, and feature tests.
*   **Capybara (v3.x):** For simulating user interactions in web browsers during feature tests, ensuring a realistic testing environment.
*   **FactoryBot (v6.x):** A library for creating test data, making it easy to set up complex object graphs for tests.
*   **Shoulda Matchers (v5.x):** Provides additional RSpec matchers for common Rails functionality, reducing boilerplate in tests.
*   **Faker (v3.x):** Generates realistic fake data for testing purposes, enhancing the quality of test scenarios.

### DevOps & Deployment

*   **Docker & Docker Compose:** For containerization of the application and its services (PostgreSQL, Redis), ensuring consistent development, testing, and production environments.
*   **Git:** Version control system for tracking changes and collaborative development.
*   **GitHub Actions:** For Continuous Integration (CI) and Continuous Deployment (CD), automating testing, linting, and deployment processes.
*   **Cloud Provider (e.g., AWS, Heroku, DigitalOcean):** While not specific to the codebase, the application is designed for easy deployment to popular cloud platforms. Dockerization greatly aids this flexibility.

### Code Quality & Linting

*   **RuboCop (v1.x):** A Ruby static code analyzer and code formatter, enforcing consistent coding style and best practices across the codebase.
*   **Brakeman (v5.x):** A static analysis security vulnerability scanner for Ruby on Rails applications, helping identify potential security flaws early in the development cycle.
*   **ESLint:** For maintaining JavaScript code quality and style consistency.

---

## Prerequisites

Before you can set up and run LumenLoom locally, ensure you have the following software installed on your development machine:

*   **Git:** For cloning the repository.
    *   `sudo apt install git` (Ubuntu/Debian)
    *   `brew install git` (macOS)
*   **Ruby (v3.2.2):** We highly recommend using a Ruby version manager like `rbenv` or `RVM` to manage multiple Ruby versions.
    *   [rbenv installation guide](https://github.com/rbenv/rbenv#installation)
    *   [RVM installation guide](https://rvm.io/rvm/install)
*   **Bundler:** Ruby's dependency manager.
    *   `gem install bundler`
*   **Node.js (LTS recommended, v18.x or v20.x):** Required for JavaScript dependency management and asset compilation.
    *   [Node.js installation guide](https://nodejs.org/en/download/package-manager/)
*   **Yarn (v1.x or v2+/npm v8+):** JavaScript package manager. Yarn Classic (v1.x) is commonly used with older Rails setups, but newer Rails 7 projects might favor Yarn Berry (v2+) or npm.
    *   `npm install -g yarn`
*   **PostgreSQL (v14.x):** Our primary database.
    *   `sudo apt install postgresql postgresql-contrib` (Ubuntu/Debian)
    *   `brew install postgresql` (macOS)
*   **Redis (v7.x):** For caching and background job processing.
    *   `sudo apt install redis-server` (Ubuntu/Debian)
    *   `brew install redis` (macOS)
*   **ImageMagick (or GraphicsMagick):** Required by `image_processing` gem for image manipulation (e.g., resizing avatars).
    *   `sudo apt install imagemagick` (Ubuntu/Debian)
    *   `brew install imagemagick` (macOS)
*   **Docker & Docker Compose (Optional, but Recommended for Development):** If you prefer a containerized development environment.
    *   [Docker Desktop](https://www.docker.com/products/docker-desktop/)

---

## Installation Guide

Follow these steps to get LumenLoom up and running on your local machine for development.

### 1. Clone the Repository

First, clone the LumenLoom GitHub repository to your local machine:

```bash
git clone https://github.com/your_org/lumenloom.git N0F1UVW
cd N0F1UVW
```

### 2. Install Ruby & Bundler

Ensure you are using the correct Ruby version as specified in `.ruby-version` (or `3.2.2`). If you're using `rbenv`, it should automatically pick up the version.

```bash
# If using rbenv, ensure you have the correct Ruby version installed:
rbenv install 3.2.2
rbenv local 3.2.2

# Install Ruby dependencies using Bundler
bundle install
```

This command will install all the Ruby gems listed in the `Gemfile`.

### 3. Install JavaScript Dependencies

LumenLoom uses Yarn for managing frontend dependencies.

```bash
yarn install
```

This will install all packages listed in `package.json`.

### 4. Database Setup

LumenLoom uses PostgreSQL. You'll need to create the database, run migrations, and seed it with initial data.

```bash
# Create the development and test databases
rails db:create

# Run database migrations to set up the schema
rails db:migrate

# Seed the database with initial data (e.g., default admin user, sample projects)
# Review db/seeds.rb for what this command will create.
rails db:seed
```

**Note:** If you encounter `PG::ConnectionBad` errors, ensure your PostgreSQL server is running and you have appropriate user permissions. By default, Rails expects a user matching your OS username with database creation privileges. You might need to edit `config/database.yml` or configure PostgreSQL roles.

### 5. Environment Variables

LumenLoom relies on environment variables for sensitive configurations (e.g., API keys, secret keys, mailer credentials). We use the `dotenv-rails` gem for local development.

Create a `.env` file in the root of your project by copying the example:

```bash
cp .env.example .env
```

Now, open `.env` in your text editor and fill in the necessary values. **Do not commit your `.env` file to version control!**

Essential variables often include:

*   `RAILS_MASTER_KEY`: Automatically generated by Rails, used for decrypting `config/credentials.yml.enc`. Ensure this is correctly set (Rails handles this if `EDITOR` variable is set, otherwise you need to manually copy it from `config/master.key`).
*   `SECRET_KEY_BASE`: Rails will generate one for you if not present, but for consistency, it's good to define.
*   `DATABASE_URL`: Often handled by `database.yml`, but can be overridden.
*   `REDIS_URL`: `redis://localhost:6379/1` (for development)
*   `MAILER_SENDER`: e.g., `no-reply@lumenloom.com`
*   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET`: (If using AWS S3 for Active Storage)
*   `GOOGLE_APPLICATION_CREDENTIALS`: (If using Google Cloud Storage)
*   `DEFAULT_HOST`: e.g., `localhost:3000` (for mailer links)

### 6. Start Auxiliary Services

LumenLoom requires PostgreSQL and Redis to be running.

**Start PostgreSQL:**

```bash
# On macOS using Homebrew:
brew services start postgresql

# On Linux (systemd):
sudo systemctl start postgresql
```

**Start Redis:**

```bash
# On macOS using Homebrew:
brew services start redis

# On Linux (systemd):
sudo systemctl start redis
```

**Start Sidekiq (for background jobs):**

In a separate terminal tab/window:

```bash
bundle exec sidekiq
```

### 7. Run the Rails Server

Once all dependencies and services are running, you can start the Rails web server:

```bash
rails s
```

This will start the server, typically on `http://localhost:3000`.

### 8. Access the Application

Open your web browser and navigate to:

[http://localhost:3000](http://localhost:3000)

You should now see the LumenLoom welcome page or login screen. If you've run `rails db:seed`, there might be a default admin user you can log in with (check `db/seeds.rb` for credentials, usually `admin@example.com` / `password`).

---

## Configuration

LumenLoom's configuration is managed through standard Rails mechanisms, primarily `config/application.rb`, `config/environments/*.rb`, and `config/initializers/*.rb`. Sensitive data is handled via `config/credentials.yml.enc` and `.env` files.

### Database Configuration

The `config/database.yml` file defines database connections for different environments. For local development, it typically uses a PostgreSQL database named `lumenloom_development`.

```yaml
# config/database.yml
default: &default
  adapter: postgresql
  encoding: unicode
  # For details on connection pool, see:
  # https://guides.rubyonrails.org/configuring.html#database-pooling
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

development:
  <<: *default
  database: lumenloom_development
  username: <%= ENV.fetch("DATABASE_USERNAME") { ENV["USER"] } %>
  password: <%= ENV["DATABASE_PASSWORD"] %>
  host: <%= ENV.fetch("DATABASE_HOST") { "localhost" } %>
  port: <%= ENV.fetch("DATABASE_PORT") { 5432 } %>
```

You can override these values using environment variables in your `.env` file, which is highly recommended for production deployments.

### Mailer Configuration

Email delivery is configured in `config/environments/*.rb`. For development, it's often set up to use `MailCatcher` or simply log emails to the console. For production, you'll configure a real SMTP server.

Example `config/environments/development.rb`:

```ruby
# config/environments/development.rb
config.action_mailer.raise_delivery_errors = true
config.action_mailer.delivery_method = :letter_opener_web # Or :smtp for a local dev server like MailCatcher
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
config.action_mailer.asset_host = 'http://localhost:3000'
```

For production (in `config/environments/production.rb` and `.env`):

```ruby
# config/environments/production.rb
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address:              ENV['SMTP_ADDRESS'],
  port:                 ENV['SMTP_PORT'],
  domain:               ENV['SMTP_DOMAIN'],
  user_name:            ENV['SMTP_USERNAME'],
  password:             ENV['SMTP_PASSWORD'],
  authentication:       :plain,
  enable_starttls_auto: true,
  open_timeout:         5,
  read_timeout:         5
}
config.action_mailer.default_url_options = { host: ENV['DEFAULT_HOST'] }
config.action_mailer.asset_host = ENV['DEFAULT_HOST']
```

Make sure `SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_DOMAIN`, `SMTP_USERNAME`, `SMTP_PASSWORD`, and `DEFAULT_HOST` are set in your production environment variables.

### Cloud Storage Configuration

LumenLoom uses Active Storage for file uploads. The default configuration uses `local` storage in development, but you'll likely want to use a cloud provider like AWS S3 or Google Cloud Storage in production.

Configuration typically goes in `config/storage.yml`:

```yaml
# config/storage.yml
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>

test:
  service: Disk
  root: <%= Rails.root.join("tmp/storage") %>

amazon:
  service: S3
  access_key_id: <%= ENV["AWS_ACCESS_KEY_ID"] %>
  secret_access_key: <%= ENV["AWS_SECRET_ACCESS_KEY"] %>
  region: <%= ENV["AWS_REGION"] %>
  bucket: <%= ENV["AWS_BUCKET"] %>
  # Optional: For custom endpoint or path style access
  # endpoint: "https://<your-custom-endpoint>"
  # force_path_style: true

google:
  service: GCS
  project: <%= ENV["GOOGLE_CLOUD_PROJECT"] %>
  credentials: <%= ENV["GOOGLE_APPLICATION_CREDENTIALS"] %> # Path to JSON key file or JSON string
  bucket: <%= ENV["GOOGLE_CLOUD_BUCKET"] %>
```

Then, specify which service to use in `config/environments/production.rb`:

```ruby
# config/environments/production.rb
config.active_storage.service = :amazon # Or :google, etc.
```

Ensure all relevant environment variables (`AWS_*` or `GOOGLE_*`) are properly set in your production environment.

---

## Running Tests

LumenLoom employs a robust test suite using RSpec to ensure functionality, prevent regressions, and maintain code quality.

To run the entire test suite:

```bash
bundle exec rspec
```

To run tests for a specific file:

```bash
bundle exec rspec spec/models/user_spec.rb
```

To run tests for a specific line number:

```bash
bundle exec rspec spec/controllers/projects_controller_spec.rb:42
```

We aim for high test coverage and expect all new features and bug fixes to be accompanied by appropriate tests. Our CI/CD pipeline automatically runs the test suite on every pull request, and only green builds can be merged.

---

## Code Style & Quality

We adhere to strict code style and quality guidelines to maintain a clean, readable, and maintainable codebase.

*   **Ruby:** We use RuboCop to enforce the community-driven Ruby style guide. You can check for style violations with:
    ```bash
    bundle exec rubocop
    ```
    To automatically fix some issues (use with caution and review changes):
    ```bash
    bundle exec rubocop -A
    ```
*   **JavaScript:** ESLint is used for JavaScript linting.
    ```bash
    yarn eslint .
    ```
    To fix:
    ```bash
    yarn eslint . --fix
    ```
*   **Security:** Brakeman is used to scan for common security vulnerabilities in the Rails application.
    ```bash
    bundle exec brakeman -w2 -o brakeman_report.html
    ```
    Regularly review Brakeman reports and address any critical or high-severity warnings.

It is highly recommended to integrate these tools into your editor (e.g., VS Code extensions for RuboCop, ESLint) for real-time feedback. Our CI pipeline will also run these checks, and any violations will prevent merging.

---

## Deployment

LumenLoom is designed for flexible deployment to various cloud platforms. While specific steps may vary depending on your chosen provider, here's a general overview.

### Pre-Deployment Checks

Before deploying to a production environment:

1.  **Environment Variables:** Ensure all necessary environment variables (e.g., `RAILS_MASTER_KEY`, `DATABASE_URL`, `REDIS_URL`, `SECRET_KEY_BASE`, `MAILER_` and `AWS_`/`GOOGLE_` credentials) are set correctly in your production environment.
2.  **Database:**
    *   Create the production database on your host.
    *   Run `rails db:migrate` to set up the schema.
    *   Consider running `rails db:seed` for any essential initial data.
3.  **Assets:** Precompile assets for production: `RAILS_ENV=production bundle exec rails assets:precompile`. This is often handled automatically by deployment pipelines.
4.  **Master Key:** Ensure your `config/master.key` (or the `RAILS_MASTER_KEY` environment variable) is securely transferred and available to your production server to decrypt `credentials.yml.enc`. **Never commit `master.key` to your repository or expose it publicly.**
5.  **Web Server:** Configure your production web server (e.g., Nginx, Caddy) to proxy requests to your Puma server.
6.  **Sidekiq:** Ensure Sidekiq is running as a separate process to handle background jobs.
7.  **SSL/TLS:** Always use HTTPS in production. Configure your web server for SSL termination.

### Typical Deployment Flow (e.g., using Capistrano or custom script)

```bash
# On your local machine, after pushing to remote main branch
git push origin main

# SSH into your production server
ssh user@your_production_server_ip

# Navigate to your application directory
cd /var/www/lumenloom

# Pull latest code
git pull origin main

# Install/update dependencies
bundle install --without development test --deployment
yarn install --production

# Precompile assets
RAILS_ENV=production bundle exec rails assets:precompile

# Run database migrations
RAILS_ENV=production bundle exec rails db:migrate

# Restart your application server (Puma, Passenger, etc.)
# e.g., systemctl restart puma
sudo systemctl restart sidekiq
```

### Dockerized Deployment (Recommended)

For consistency and ease of deployment, a Docker-based approach is highly recommended. The repository includes a `Dockerfile` and `docker-compose.yml` for this purpose.

1.  **Build Docker Image:**
    ```bash
    docker build -t lumenloom:latest .
    ```
2.  **Run with Docker Compose (for production-like local test or small-scale deployment):**
    Ensure `docker-compose.production.yml` (or similar) is configured with production-ready services, environment variables, and volumes.
    ```bash
    docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d
    ```
    This will bring up the web server, Sidekiq, PostgreSQL, and Redis containers.

3.  **Cloud Native Deployment (e.g., AWS ECS, Kubernetes):**
    For larger deployments, push your Docker image to a container registry (e.g., Docker Hub, AWS ECR) and deploy it to a container orchestration service. Refer to your cloud provider's documentation for specific steps. Key considerations include:
    *   **Secrets Management:** Use Kubernetes Secrets, AWS Secrets Manager, or similar.
    *   **Persistent Storage:** For database volumes, ensure data persistence.
    *   **Load Balancing:** Distribute traffic across multiple application instances.
    *   **Logging & Monitoring:** Integrate with cloud logging/monitoring solutions.

---

## Contributing

We wholeheartedly welcome contributions to LumenLoom - N0F1UVW! Whether you're fixing bugs, adding new features, improving documentation, or refining the UI, your efforts help make LumenLoom better for everyone. Please take a moment to review our contribution guidelines.

### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on our [GitHub Issue Tracker](https://github.com/your_org/lumenloom/issues). Provide a clear and concise description of the issue, steps to reproduce it, expected behavior, and your environment details (OS, browser, Ruby/Rails version).
*   **Feature Requests:** Have an idea for an enhancement or a new feature? Open an issue on the [GitHub Issue Tracker](https://github.com/your_org/lumenloom/issues). Describe the proposed feature, its potential benefits, and any relevant user stories or use cases.

### Contributing Code

1.  **Fork the Repository:** Start by forking the `lumenloom` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your_username/lumenloom.git
    cd lumenloom
    ```
3.  **Create a New Branch:** Always create a new branch for your feature or bug fix. Use a descriptive name:
    ```bash
    git checkout -b feature/your-feature-name-N0F1UVW
    # or
    git checkout -b bugfix/fix-issue-xyz-N0F1UVW
    ```
4.  **Make Your Changes:** Implement your changes, following our code style guidelines (see [Code Style & Quality](#code-style--quality)).
    *   **Write Tests:** For new features, write comprehensive RSpec tests. For bug fixes, add a test that specifically reproduces the bug and then passes with your fix.
    *   **Run Tests:** Ensure all tests pass (`bundle exec rspec`).
    *   **Run Linters:** Check for RuboCop and ESLint violations (`bundle exec rubocop`, `yarn eslint .`).
5.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages (see [Commit Message Guidelines](#commit-message-guidelines)).
    ```bash
    git add .
    git commit -m "feat(module): Add awesome new feature (resolves #123)"
    ```
6.  **Push to Your Fork:** Push your new branch to your forked repository on GitHub:
    ```bash
    git push origin feature/your-feature-name-N0F1UVW
    ```
7.  **Create a Pull Request:** Go to the original `lumenloom` repository on GitHub and create a new Pull Request from your forked branch to our `main` branch.
    *   Provide a detailed description of your changes.
    *   Reference any related issues (e.g., `Closes #123`, `Fixes #456`).
    *   Ensure all CI checks pass.

### Commit Message Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification for commit messages. This helps us maintain a clear history, automate changelog generation, and understand the nature of changes.

**Format:** `<type>(<scope>): <description>`

**Type:**
*   `feat`: A new feature
*   `fix`: A bug fix
*   `docs`: Documentation only changes
*   `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semicolons, etc.)
*   `refactor`: A code change that neither fixes a bug nor adds a feature
*   `perf`: A code change that improves performance
*   `test`: Adding missing tests or correcting existing tests
*   `build`: Changes that affect the build system or external dependencies (e.g., bundler, npm)
*   `ci`: Changes to our CI configuration files and scripts
*   `chore`: Other changes that don't modify src or test files
*   `revert`: Reverts a previous commit

**Scope (Optional):** The part of the codebase affected (e.g., `users`, `projects`, `api`, `auth`, `ui`).

**Description:** A concise description of the change.

**Examples:**

*   `feat(projects): Implement Kanban board view`
*   `fix(auth): Correct password reset link expiration (fixes #789)`
*   `docs(installation): Update prerequisites for Node.js 18`
*   `refactor(users): Extract user profile logic into service object`

### Pull Request Guidelines

*   **One Feature/Fix per PR:** Each pull request should address a single feature or bug fix to keep reviews focused.
*   **Clear Description:** Provide a detailed description of your changes, including context, how to test them, and any potential side effects.
*   **Pass CI:** Ensure all automated tests and linters pass before submitting.
*   **Responsive:** Be prepared to address feedback and make requested changes from reviewers.
*   **Rebase, Don't Merge:** Please rebase your branch on `main` before submitting a PR to keep the commit history clean.

### Code of Conduct

To foster an open and welcoming environment, we expect all contributors to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it carefully.

---

## Roadmap

LumenLoom is continuously evolving! Here's a glimpse into our future plans and aspirations:

### Short-Term (Next 3-6 Months)

*   **Enhanced Notifications:** Granular user preferences for notification types and delivery channels.
*   **Advanced Task Dependencies:** Ability to link tasks, creating dependencies and visualizing them (e.g., using a simple Gantt-like view).
*   **Improved Search Functionality:** Implement full-text search with fuzzy matching and filtering across all content types (tasks, files, comments).
*   **Markdown Support:** Richer text editing with full Markdown rendering in comments and descriptions.
*   **Public API (Alpha):** Initial release of a read-only API for integrating LumenLoom data with other services.

### Mid-Term (Next 6-12 Months)

*   **Gantt Chart View:** Full-fledged interactive Gantt charts for project planning and resource allocation.
*   **Time Tracking & Reporting:** More robust time tracking features with detailed reports for billing and project profitability.
*   **Custom Fields:** Allow users to define custom fields for projects and tasks to tailor LumenLoom to their unique workflows.
*   **Whiteboard/Brainstorming Tool:** Integrated real-time collaborative whiteboard for ideation.
*   **Video Conferencing Integration:** Seamless integration with popular video conferencing tools for direct calls within projects.
*   **Mobile Applications:** Native iOS and Android applications to extend LumenLoom's reach.

### Long-Term (12+ Months)

*   **AI-Powered Insights:** Leverage AI for project risk analysis, task suggestion, and team performance insights.
*   **Advanced Analytics & Reporting:** Comprehensive dashboards and customizable reports for in-depth project and organizational oversight.
*   **Plugin/Extension Ecosystem:** Allow developers to build and share custom integrations and plugins.
*   **Project Templates:** Pre-built project templates for common creative workflows.
*   **Internationalization (i18n):** Support for multiple languages to cater to a global user base.

This roadmap is subject to change based on user feedback, community contributions, and evolving strategic goals. We encourage you to contribute to shaping LumenLoom's future!

---

## Support

Need help or have questions about LumenLoom? We're here to assist you!

*   **GitHub Issues:** For reporting bugs, suggesting features, or asking technical questions related to development, please use our [GitHub Issue Tracker](https://github.com/your_org/lumenloom/issues).
*   **Community Forum (Upcoming):** We plan to launch a dedicated community forum for general discussions, best practices, and peer support.
*   **Email Support:** For private inquiries or business-related questions, you can reach us at [support@lumenloom.com](mailto:support@lumenloom.com).

We strive to respond to all inquiries as quickly as possible.

---

## Team

LumenLoom is brought to you by a passionate team of developers, designers, and visionaries committed to fostering creativity and collaboration.

*   **Lead Architect & Founder:** [Your Name / Organization Name](https://github.com/your_org)
*   **Core Contributors:**
    *   [Contributor 1 Name](https://github.com/contributor1)
    *   [Contributor 2 Name](https://github.com/contributor2)
    *   [Contributor 3 Name](https://github.com/contributor3)
    *(Add more as applicable)*

We are always looking for enthusiastic individuals to join our mission! Check the [Contributing](#contributing) section if you're interested.

---

## License

LumenLoom - N0F1UVW is released under the [MIT License](LICENSE.md).

The MIT License is a permissive free software license, meaning you are free to use, modify, and distribute this software, even for commercial purposes, as long as you include the original copyright and license notice.

See the `LICENSE.md` file for the full text of the license.

---

## Acknowledgments

We extend our sincere gratitude to the incredible open-source community and the creators of the tools and libraries that made LumenLoom possible. Without their innovation and generosity, a project like this would be exponentially more challenging.

Special thanks to:

*   The Ruby on Rails Core Team and Community
*   The developers of PostgreSQL and Redis
*   Basecamp and the creators of Hotwire (Turbo & Stimulus)
*   The Tailwind CSS team
*   All gem maintainers and open-source contributors
*   Everyone who contributes to the ongoing development and improvement of open-source software.

Your contributions light the way for projects like LumenLoom!