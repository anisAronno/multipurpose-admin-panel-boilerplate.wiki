# Modern Monolithic PWA Admin Panel Boilerplate with SSR

Welcome to the Modern Monolithic PWA Admin Panel Boilerplate repository! This boilerplate combines the power of Laravel, Vue.js, Vite, Inertia.js, Tailwind CSS, and TypeScript to provide a feature-rich admin panel with Server-Side Rendering (SSR).

## Getting Started

### Installation

To install the project, use the following Composer command:

```shell
composer create-project anisaronno/multipurpose-admin-panel-boilerplate admin-panel
```
Navigate to the repository folder:

shell
Copy code
cd admin-panel
Run the database migrations (Make sure to set the database connection in .env before migrating):

shell
Copy code
php artisan migrate
Run the database seeder (Perform this after migrating your table):

shell
Copy code
php artisan db:seed
Run Jobs:

shell
Copy code
php artisan queue:work
Or:

shell
Copy code
php artisan schedule:run
Development
For frontend development, run:

shell
Copy code
npm run dev
To build the frontend:

shell
Copy code
npm run build
For SSR (Server-Side Rendering):

shell
Copy code
node bootstrap/ssr/ssr.mjs
Start the local development server:

shell
Copy code
php artisan serve
You can access the server at http://localhost:8000/.

Contribution Guide
Please follow the [Contribution Guide](https://chat.openai.com/link-to-contribution-guide) to contribute to this project.

License
This application is open-source software licensed under the MIT license.

vbnet
Copy code

Feel free to use this complete template in your GitHub wiki's README.md file. If you have any more requests or need further assistance, don't hesitate to ask!