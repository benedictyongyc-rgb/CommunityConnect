# CommunityConnect

CommunityConnect is a local web application that helps volunteers discover community service opportunities and request to participate. It is designed around the Harmony Community Association and the goal of supporting stronger, more sustainable communities.

Volunteers can create an account, browse available programs, submit a request with a short explanation, and check whether it is pending, approved, or rejected. Managers can create and update program listings, review volunteer requests, and approve or reject them. Listings can include dates, venue, volunteer capacity, and an image.

## Features

- Volunteer registration and sign-in
- Community program browsing and applications
- Application status tracking
- Manager registration and sign-in
- Program creation and management
- Application review, approval, and rejection

## Technology

- PHP
- MySQL or MariaDB
- HTML, CSS, and JavaScript

## Requirements

- Windows, macOS, or Linux
- PHP with the `mysqli` extension
- MySQL or MariaDB
- A local web server such as Apache (included with XAMPP)
- Git, or a browser to download the source as a ZIP

## Get the source

Using Git:

```bash
git clone https://github.com/benedictyongyc-rgb/CommunityConnect.git
```

Or download the ZIP from the repository's **Code** menu on GitHub and extract it. For the XAMPP instructions below, place the project folder under `C:\xampp\htdocs\` on Windows.

## Run locally with XAMPP

1. Install [XAMPP](https://www.apachefriends.org/) with Apache, MySQL, and PHP.
2. Copy or clone the project into XAMPP's `htdocs` directory. For example, the project should be at `C:\xampp\htdocs\CommunityConnect`.
3. Open the XAMPP Control Panel and start **Apache** and **MySQL**.
4. Open [phpMyAdmin](http://localhost/phpmyadmin), select **Import**, choose the project's `communityservice.sql` file, then select **Import**. The script creates the `CommunityServiceDB` database and its tables.
5. Open `db_connect.php` and configure the connection for your local database. The checked-in file currently points to a hosted database, so replace those connection settings with your local host, database username, password, and database name (`CommunityServiceDB`).
6. Visit [http://localhost/CommunityConnect/](http://localhost/CommunityConnect/) in your browser.

If you extracted the ZIP into a differently named folder, use that folder name in the URL. You can also use phpMyAdmin to create/import the database, or import it from a terminal with the MySQL client:

```bash
mysql -u YOUR_MYSQL_USER -p < communityservice.sql
```

Run that command from the project directory; enter your local MySQL password when prompted. The database connection in `db_connect.php` must use the same local credentials.

### Optional: PHP's built-in development server

If PHP is installed and available in your terminal, start MySQL separately, configure `db_connect.php`, then run this from the project directory:

```bash
php -S 127.0.0.1:8000
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser. This server is for local development, not production use.

## First use

- Register a volunteer account from the home page, then sign in and browse programs.
- Submit an application with a reason for volunteering. Its status appears in the volunteer dashboard.
- To use manager features, choose the **Manager** sign-in panel and register a manager account. The current registration logic requires the manager's name to end in `aM`.
- No demo accounts or sample programs are included; create a manager account and add a program to try the full workflow.

## Notes

- The schema is in `communityservice.sql`. It creates the `Volunteer`, `Manager`, `CommunityEvent`, `Application`, and `ServiceLikes` tables. Re-importing the script drops and recreates `ServiceLikes`, so do not import it over data you need to keep.
- Program image uploads are stored under `uploads/services/`. The web server needs permission to write to the `uploads` directory if you use image uploads.
- This project is intended for local development and demonstration. Do not expose it directly to the public internet without a security review and production hardening.
- The repository currently contains hard-coded database and FTP deployment credentials in application/deployment files. Replace them with credentials for your environment, rotate any credentials that have already been shared, and do not commit secrets. Do not use the checked-in deployment script as-is.

## License

No license file is currently included. Contact the repository owner before redistributing this project.
