## Add the about

- If you navigate to the **About** and **Contact** pages, you will notice that you get a `404 | NOT FOUND` message.

- By now, it should be a straightforward process to add the **About** and **Contact** pages. Here is what you should do.

- First, let's add the `About` component under `resources/js/Pages`.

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

- Now let's create the `AboutController`:

```console
vagrant@laravel-inertia-vue-spa:~/code$ php artisan make:controller AboutController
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

Finally, update the `routes/web.php` file:

```php
<?php

use Illuminate\Support\Facades\Route;
use \App\Http\Controllers\HomeController;
use \App\Http\Controllers\AboutController;

Route::get('/', [HomeController::class, 'index']);
Route::get('/about', [AboutController::class, 'index']);
```

## Add the contact page

- Add the `Contact` component under `resources/js/Pages`.

- Paste the content of the `Contact` page:

```vue
<template>
    <div>
        <h1>Contact</h1>
        <div>
            <div>
                <label class="label" for="name">first name</label>
                <input class="input" id="name" />
            </div>
            <div>
                <label class="label" for="email">last name</label>
                <input class="input" id="email" />
            </div>
            <div>
                <label class="label" for="content">description</label>
                <textarea class="input" id="content" type="text" />
            </div>
            <button>
                <span>Send</span>
            </button>
        </div>
    </div>
</template>

<script>
    import Layout from './Layout'

    export default {
        layout: Layout,
    }
</script>
```

- Now let's create the model, controller and migration file for `Contact`:

```console
vagrant@laravel-inertia-vue-spa:~/code$ php artisan make:model Contact -c -m
```

- Update the content of the `app/Http/Controllers/ContactController`:

```php
<?php

namespace App\Http\Controllers;

use Inertia\Inertia;

class ContactController extends Controller
{
    public function index()
    {
        return Inertia::render('Contact');
    }
}
```

Finally, update the `routes/web.php` file:

```php
<?php

use Illuminate\Support\Facades\Route;
use \App\Http\Controllers\HomeController;
use \App\Http\Controllers\AboutController;
use \App\Http\Controllers\ContactController;

Route::get('/', [HomeController::class, 'index']);
Route::get('/about', [AboutController::class, 'index']);
Route::get('/contact', [ContactController::class, 'index']);
```

> Don't forget to run `npm run dev`!
