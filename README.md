# PersonalWebsite02Library

![nick-rodriguez.info Logo](https://nick-rodriguez.info/website_assets_favicon/logo02_whiteBck-180x112.png)

This repository contains essential modules for the `PersonalWebsite02` Flask application.

## Components

- **Configuration**: The `config.py` file hosts the Configuration classes utilized by the main Flask application.

- **Models**: This module contains the data models for the application.

## Database

The application employs SQLite as its database, with SQLAlchemy acting as the ORM (Object Relational Mapper).

## Installation

### **Recommended: Editable Installation for Development**

For active development, install the library in editable mode. This allows you to make changes to the library code without reinstalling:

```bash
# Clone the repository
git clone https://github.com/costa-rica/PersonalWebsite02Library.git
cd PersonalWebsite02Library

# Activate your virtual environment (example)
source /path/to/your/venv/bin/activate

# Install in editable mode
pip install -e .
```

With editable mode (`-e` flag), any changes you make to the library source code will immediately be available to your Flask application without reinstalling.

### **Standard Installation**

For production or when you don't need to modify the library:

```bash
# Clone the repository
git clone https://github.com/costa-rica/PersonalWebsite02Library.git
cd PersonalWebsite02Library

# Activate your virtual environment
source /path/to/your/venv/bin/activate

# Install the package
pip install .
```

**After installation**, verify all packages are installed:

```bash
pip show pw-library
```

You should see the package installed with all subpackages: `pw_config`, `pw_models`, `pw_tools`, `pw_tools.blog`, and `pw_tools._common`.

## .env

- Ubuntu server

```env
DATABASE_ROOT = "/home/nick/applications/databases/PersonalWebsite02/"
PROJECT_ROOT = "/home/nick/applications/PersonalWebsite02/"
PROJECT_RESOURCES_ROOT = "/home/nick/applications/project_resources/PersonalWebsite02/"
CONFIG_ROOT="/home/nick/applications/_config_files/"
CONFIG_FILE_NAME="config_personalWebsite02.json"
FLASK_CONFIG_TYPE='prod'
DB_NAME_BLOGPOST = "BlogPosts.db"
CONFIG_FILE_NAME_SUPPORT="support20231118.json"
API_URL = "http://localhost:5001"
BACKUP_ROOT = "/home/nick/applications/_backups"
TEMPORARILY_DOWN=0
```

- local workstation

```env
DATABASE_ROOT = /Users/nick/Documents/_databases/PersonalWebsite02/
PROJECT_ROOT = /Users/nick/Documents/PersonalWebsite02/
PROJECT_RESOURCES_ROOT = /Users/nick/Documents/_project_resources/PersonalWebsite02/
CONFIG_ROOT=/Users/nick/Documents/_config_files/
CONFIG_FILE_NAME="config_personalWebsite02.json"
FLASK_CONFIG_TYPE='dev'
DB_NAME_BLOGPOST = "BlogPosts.db"
CONFIG_FILE_NAME_SUPPORT="support20231118.json"
API_URL = "http://localhost:5001"
BACKUP_ROOT = "/home/nick/applications/_backups"
TEMPORARILY_DOWN=0
```
