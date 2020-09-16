## Add the about and contact pages

- If you navigate to the **About** and **Contact** pages, you will notice that you get a `404 | NOT FOUND` message.

- By now, it should be a straightforward process to add the **About** and **Contact** pages. You are free to skip to the next section if you don't need a step by step tutorial on how to add the **About** and **Contact** pages.

- First, let's add the `About` and the `Contact` component under `resources/js/Pages`.

- Paste the content of the `About` page:

```vue
<template>
    <div>
        <h1>About</h1>
        <p v-html="about.content"></p>
    </div>
</template>

<script>
    import Layout from './Layout'

    export default {
        layout: Layout,

        props: {
            about: Object,
        },
    }
</script>
```

- Now let's create the `AboutController` and the `ContactController`:

```console
vagrant@laravel-inertia-vue-spa:~/code$ php artisan make:controller AboutController
vagrant@laravel-inertia-vue-spa:~/code$ php artisan make:controller ContactController
```

- Update the content of the `app/Http/Controllers/AboutController`:

```php
<?php

namespace App\Http\Controllers;

use Inertia\Inertia;

class AboutController extends Controller
{
    public function index()
    {
        $about = [
            'content' => 'Welcome to the about page! <br/> We are using a <i>v-html</i> tag to render html.'
        ];

        return Inertia::render('About', [
            'about' => $about
        ]);
    }
}
```

Finally, add the routes in the `routes/web.php` file:

```php
<?php

use Illuminate\Support\Facades\Route;
use \App\Http\Controllers\HomeController;
use \App\Http\Controllers\AboutController;

Route::get('/', [HomeController::class, 'index']);
Route::get('/about', [AboutController::class, 'index']);
```

