# ZAHAV

The ZAHAV marketing website and business platform, in one repository.

| App | Path | Stack |
| --- | --- | --- |
| Website | `apps/website` | Static HTML, CSS and JavaScript, configured for Vercel |
| Platform | `apps/platform` | PHP 8+, MySQL, Bootstrap 5 |

## Structure

```
.
├── apps/
│   ├── website/             Static marketing site
│   │   ├── index.html
│   │   └── assets/          css, js, images
│   └── platform/            PHP/MySQL application
│       ├── app/
│       │   ├── Config/      App, database and division settings
│       │   ├── Core/        Auth, database and helpers
│       │   └── Views/       Shared layout partials
│       ├── bootstrap/       Application startup
│       ├── database/
│       │   └── migrations/  SQL files, run in numeric order
│       ├── public/          Web root: pages, dashboards, assets, uploads
│       └── storage/         Private customer documents
├── docs/                    Project documentation
└── vercel.json              Website deployment settings
```

## Website

Open `apps/website/index.html` in a browser. `vercel.json` publishes only `apps/website`.

## Platform

1. Copy `apps/platform` to `C:\xampp\htdocs\ZAHAV-GROUP`.
2. Start Apache and MySQL.
3. In phpMyAdmin, import the files in `database/migrations` in order, `001` to `004`.
4. If your database is not the XAMPP default, set `DB_HOST`, `DB_PORT`, `DB_USER` and `DB_PASS`.
5. Visit `http://localhost/ZAHAV-GROUP/public/`.
6. Create the first admin at `/public/setup_admin.php`, then delete that file from the server.

On a real server, point the web root at `public/` and set `APP_ENV` to something other than
`development` in `app/Config/app.php`.

The platform is a development foundation. Online payments, payouts and live GPS tracking are not
implemented. See [docs/CHANGELOG.md](docs/CHANGELOG.md) for feature history.
