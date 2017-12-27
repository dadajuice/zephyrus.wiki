Exemple de code pour le contrôleur

```php
<?php namespace Controllers;

use Zephyrus\Application\Controller;
use Zephyrus\Security\Cryptography;

class ExampleSseController extends Controller
{
    public function initializeRoutes()
    {
        $this->get('/sse-server', 'sseServer');
    }

    public function sseServer()
    {
        return $this->sseStreaming(function () {
            $random = Cryptography::randomInt(0, 100);
            if ($random <= 30) {
                return "win";
            }
            return null;
        }, 'test');
    }
}
```

Exemple de code pour la partie cliente en JavaScript
```js
var source = new EventSource("/sse-server");
source.addEventListener("test", function(e) {
    console.log(e.data);
}, false);
```