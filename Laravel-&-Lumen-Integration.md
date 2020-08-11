# Tus Server

1. Add `ankitpokhrel/tus-php` as your dependency.
    ```shell
    $ composer require ankitpokhrel/tus-php
    ```

2. Create a service provider, say `TusServiceProvider.php` or you can also use existing service provider. 
    > If you create a new service provider, do not forget to add it to `config/app.php`.
    ```php
    <?php

    namespace App\Providers;

    use TusPhp\Tus\Server as TusServer;
    use Illuminate\Support\ServiceProvider;

    class TusServiceProvider extends ServiceProvider
    {
        // ...

        /**
         * Register the application services.
         *
         * @return void
         */
        public function register()
        {
            $this->app->singleton('tus-server', function ($app) {
                $server = new TusServer('redis');

                $server
                    ->setApiPath('/tus') // tus server endpoint.
                    ->setUploadDir(storage_path('app/public/uploads')); // uploads dir.

                return $server;
            });
        }

        // ...
    }
    ```

3. Add a route to serve the request.
    ```php
    // routes/web.php

    Route::any('/tus/{any?}', function () {
        $response = app('tus-server')->serve();

        return $response->send();
    })->where('any', '.*');
    ```

4. For Laravel, open `VerifyCsrfToken.php` and exclude your tus server endpoint from Laravel’s CSRF validation.
    ```php
    // ...

    class VerifyCsrfToken extends BaseVerifier
    {
        // ...

        protected $except = [
            '/tus',
            '/tus/*',
        ];
    }
    ```

   > Note that disabling the CSRF validation is not recommended and you should use `X-CSRF-TOKEN` header in an ideal case. See [this](https://laravel.com/docs/7.x/csrf#csrf-x-csrf-token) and [#292](https://github.com/ankitpokhrel/tus-php/issues/292).

    You can now access tus server endpoints at `http://yourapp.dev/tus` or `http://yourapp.dev/tus/`.