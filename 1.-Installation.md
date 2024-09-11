# Installing the Gutenberg TailwindCSS Bedrock Timber Twig project

This guide will walk you through installing and setting up the Gutenberg TailwindCSS Bedrock Timber Twig starter WordPress project.

## Requirements

Before starting, make sure you have the following installed:

- PHP >= 8.0
- Composer
- Node.js
- Yarn or npm
- MySQL or MariaDB

## Installation Steps

### 1. Clone the Repository

First, clone the project repository from GitHub.

```bash
git clone https://github.com/jverneaut/gutenberg-tailwindcss-bedrock-timber-twig.git
cd gutenberg-tailwindcss-bedrock-timber-twig
```

### 2. Install Composer Dependencies

Next, you need to install the required PHP dependencies using Composer:

```bash
composer install
```

### 3. Install NPM Dependencies

Once Composer has installed the PHP dependencies, install the necessary JavaScript dependencies:

If you're using **npm**:

```bash
npm install
```

Alternatively, if you're using **yarn**:

```bash
yarn install
````

### 4. Build Assets with Webpack Encore

The project uses Webpack Encore to compile assets. To build your assets for development:

```bash
npm run dev # or npm run watch
```

For production assets (minified and optimized):

```bash
npm run build
```

### 5. Set Up Environment Variables

To set up your environment variables, copy the .env.example file to .env and adjust the values to suit your local environment.

```bash
cp .env.example .env
```

In the .env file, set your database credentials, WordPress salts, and other necessary configurations. Example:

```bash
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
WP_ENV=development
WP_HOME=http://your-local-domain.test
WP_SITEURL=${WP_HOME}/wp
```

Refer to [Bedrock's official documentation](https://roots.io/bedrock/docs/installation/) for more details on configuring environment variables.

### 6. Database Setup

Once your environment variables are set, create the database (if you haven't already) and run the standard WordPress installation process.

```bash
wp core install --url="http://your-local-domain.test" --title="Your Site Title" --admin_user="admin" --admin_password="password" --admin_email="you@example.com"
```