# Modern Monolithic PWA Admin Panel Boilerplate with SSR

Welcome to the Modern Monolithic PWA Admin Panel Boilerplate repository! This boilerplate combines the power of Laravel, Vue.js, Vite, Inertia.js, Tailwind CSS, and TypeScript to provide a feature-rich admin panel with Server-Side Rendering (SSR).

## Getting Started

### Installation

To install the project, use the following Composer command:

```
composer create-project anisaronno/multipurpose-admin-panel-boilerplate admin-panel
```
Navigate to the repository folder:

```
cd admin-panel
```

Run the database migrations (Make sure to set the database connection in .env before migrating):

```
php artisan migrate
```

Run the database seeder (Perform this after migrating your table):

```
php artisan db:seed
```

Run Jobs:

```
php artisan queue:work
```

Or:

```
php artisan schedule:run
```

Development
For frontend development, run:

```
npm run dev
```

To build the frontend:

```
npm run build
```

For SSR (Server-Side Rendering):

```
node bootstrap/ssr/ssr.mjs
```

Start the local development server:

```
php artisan serve
```

You can access the server at http://localhost:8000/.

Contribution Guide
Please follow the [Contribution Guide](https://github.com/anisAronno/multipurpose-admin-panel-boilerplate/blob/develop/CONTRIBUTING.md) to contribute to this project.

License
This application is open-source software licensed under the MIT license.


Feel free to use this complete template in your GitHub wiki's README.md file. If you have any more requests or need further assistance, don't hesitate to ask!