## Laravel setup

- The first step is to install correctly Laravel on your computer. I will be using [Laravel homestead](https://laravel.com/docs/8.x/homestead). If you have any question or something is missing, you should always refer to the [Laravel documentation](https://laravel.com/docs/8.x).

- As of September 2020, you should install [virtual box](https://www.virtualbox.org/wiki/Downloads) and [vagrant](https://www.vagrantup.com/downloads.html).

- Add the `laravel/homestead` box to Vagrant

```console
C:\Users\user_name> vagrant box add laravel/homestead
```

- Download [Composer](https://getcomposer.org/)

- Vagrant works better when installed per project. Be sure to use a **terminal with admin rights** in windows 10 _(you should use a terminal with admin rights initially when running `npm install` & `npm run dev` to avoid errors)_:

```console
C:\Users\user_name\code> composer create-project --prefer-dist laravel/laravel laravel-inertia-vue-spa
C:\Users\user_name\code> cd laravel-inertia-vue-spa
C:\Users\user_name\code\laravel-inertia-vue-spa> composer require laravel/homestead --dev
C:\Users\user_name\code\laravel-inertia-vue-spa> composer require inertiajs/inertia-laravel
C:\Users\user_name\code\laravel-inertia-vue-spa> vendor\\bin\\homestead make
C:\Users\user_name\code\laravel-inertia-vue-spa> npm install
C:\Users\user_name\code\laravel-inertia-vue-spa> npm run dev
```

- Check the `package.json` file and see if `vue` is installed, if not:

```console
C:\Users\user_name\code\laravel-inertia-vue-spa> npm install vue --save-dev
```

- Install the Inertia client-side adapters using NPM:

```console
C:\Users\user_name\code\laravel-inertia-vue-spa> npm install @inertiajs/inertia @inertiajs/inertia-vue --save-dev
```

## Connecting to databases
A `homestead database` is configured for both MySQL and PostgreSQL out of the box. To connect to your MySQL or PostgreSQL database from your host machine's database client, you should connect to `127.0.0.1` and port `33060` (MySQL) or `54320` (PostgreSQL). The username and password for both databases is `homestead / secret`.

> You should only use these non-standard ports when connecting to the databases from your host machine. You will use the default 3306 and 5432 ports in your Laravel database configuration file since Laravel is running _within_ the virtual machine.

- For more info, see [homestead documentation](https://laravel.com/docs/7.x/homestead#connecting-to-databases)

- Open the project and modify the `.env` file to point to the right database:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```

- Start the vagrant machine:

```console
C:\Users\user_name\code\laravel-inertia-vue-spa> vagrant up
```

- Your application is now available at `http://homestead.test`! However, what you see is the `blade` app. We need to setup [Inertia](https://inertiajs.com/) to use [Vue](https://vuejs.org/).

## Setup inertia

- Rename `welcome.blade.php` to `app.blade.php`. If refactor doesn't work, try `php artisan view:clear`, to clear the `storage/framework/views` folder.

- Add the **link** and **script** tag from [inertia](https://inertiajs.com/server-side-setup) to the `app.blade.php` file:

```php
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
    <link href="{{ mix('/css/app.css') }}" rel="stylesheet" />
    <script src="{{ mix('/js/app.js') }}" defer></script>
  </head>
  <body>
    @inertia
  </body>
</html>
```

- Update the `resources/js/app.js` file to boot the Inertia app:

```js
import { InertiaApp } from '@inertiajs/inertia-vue'
import Vue from 'vue'

Vue.use(InertiaApp)

const app = document.getElementById('app')

new Vue({
  render: h => h(InertiaApp, {
    props: {
      initialPage: JSON.parse(app.dataset.page),
      resolveComponent: name => require(`./Pages/${name}`).default,
    },
  }),
}).$mount(app)
```

- Add the `Home` page as a `vue` component in `resources/js/Pages/Home.vue`:

```vue
<template>
    <div title="Welcome">
        <h1>Welcome</h1>
        <p>{{ home.title }}</p>
    </div>
</template>

<script>
    import Layout from './Layout'

    export default {
        layout: Layout,

        props: {
            home: Object,
        },
    }
</script>
```

- Add the `Layout` as a `vue` component at `resources/js/Pages/Layout.vue`:

```vue
<template>
    <main>
        <header>
            <inertia-link href="/">Home</inertia-link>
            <inertia-link href="/about">About</inertia-link>
            <inertia-link href="/contact">Contact</inertia-link>
        </header>
        <article>
            <slot />
        </article>
    </main>
</template>

<script>
    export default {
        props: {
            title: String,
        },
        watch: {
            title: {
                immediate: true,
                handler(title) {
                    document.title = title
                },
            },
        },
    }
</script>
```

- With [Inertia](https://inertiajs.com/pages), each page in your application has its own controller and corresponding JavaScript component. This allows you to retrieve just the data necessary for that page, no API required.

- You may generate the `HomeController` with the `make:controller` Artisan command:

```console
vagrant@mlaravel-inertia-vue-spa:~/code$ php artisan make:controller HomeController
```

- Add the `index` function:

```php
<?php

namespace App\Http\Controllers;

use Inertia\Inertia;

class HomeController extends Controller
{
    public function index()
    {
        $home = [
            'title' => 'Hello and welcome to your first Inertia app!'
        ];

        return Inertia::render('Home', [
            'home' => $home
        ]);
    }
}
```

- Finally, update the `routes/web.php` file to include the route:

```php
<?php

use Illuminate\Support\Facades\Route;
use \App\Http\Controllers\HomeController;

Route::get('/', [HomeController::class, 'index']);
```

- If you want to learn more about `controllers`, see the [controllers documentation](https://laravel.com/docs/8.x/controllers).

- Navigate to `http://homestead.test`! You are now loading a the `Home` component with the `Layout` component!

## Asset versioning

- If you open the [vue-devtools](https://github.com/vuejs/vue-devtools) in your browser, you will notice there is a `version` parameter in the `Inertia` component. This version parameter is used for [asset versioning](https://inertiajs.com/asset-versioning).

- To enable automatic asset refreshing, you simply need to tell Inertia what the current version of your assets is. If you're using Laravel Mix, you can use the `mix-manifest.json` for this.

- Update the `app/Providers/AppServiceProvider.php` file to enable automatic asset refreshing:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Inertia\Inertia;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Inertia::version(function () {
            return md5_file(public_path('mix-manifest.json'));
        });
    }
}
```

- If you go to `homestead.test` and refresh, you should see that we are now provisioning the `version` parameter in the `Inertia` component.

- Asset refreshing in Inertia works on the assumption that a hard page visit will trigger your assets to reload. However, Inertia doesn't actually do anything to force this. Typically this is done with some form of cache busting. For example, appending a version query parameter to the end of your asset URLs.

- If you're using Laravel Mix, you can do this automatically by enabling [versioning](https://laravel.com/docs/8.x/mix#versioning-and-cache-busting) in your `webpack.mix.js` file.

- Add the `version` method to your `webpack.mix.js` file:

```js
mix.js('resources/js/app.js', 'public/js')
    .version();
```


