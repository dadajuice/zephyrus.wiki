Zephyrus offre trois façon d'effectuer des évènements envoyés depuis le serveur (SSE) dans le but d'être reçu par une instance JavaScript client. 

# Polling SSE
Cette version de SSE permet d'effectuer un traitement qui sera répété automatiquement après un interval définie. Avec cette version, il n'y pas de lien entre deux appels. Cette technique est sensiblement la même chose que d'effectuer un _polling_ AJAX, c'est-à-dire qu'après l'interval définie, le client JavaScript va automatiquement rappeler la route ciblée de nouveau, et ce indéfiniment ou jusqu'à ce que l'objet EventSource soit fermée avec la méthode `close()`.

Exemple d'utilisation au sein d'un contrôleur :
```php
class ExampleController extends Controller
{
    public function initializeRoutes()
    {
        $this->get("/sse", "polling");
    }

    public function polling()
    {
        $data = time();
        return $this->ssePolling($data);
    }
}
```
Le script ci-dessus lance simplement le timestamp à toute les secondes. La méthode `ssePolling` prend trois arguments : les données à envoyer au client, l'identifiant de l'événement (optionnel, par défaut _stream_) et l'interval avant la prochaine demande (optionnel, par défaut 1 seconde)

# Streaming SSE
Cette version de SSE permet de maintenir une connexion active entre l'instance JavaScript et le serveur pour offrir une communication continue qui, contrairement au polling, permet de garder un contexte d'une requête à l'autre. L'idée est également d'agir beaucoup plus comme un réel stream dans le sens où le client reçoit un message uniquement lorsque le serveur détecte un changement.

Exemple d'utilisation au sein d'un contrôleur :
```php
class ExampleController extends Controller
{
    public function initializeRoutes()
    {
        $this->get("/sse", "streaming");
    }

    public function streaming()
    {
        return $this->sseStreaming(function () {
            $random = rand(0, 100);
            if ($random <= 30) {
                return "donnée envoyée";
            }
            return null;
        });
    }
}
```
L'utilisation est simple, l'idée est de fournir une fonction en _callback_ qui agit de façon a valider si le script doit retourner un message à l'instance JavaScript ou non. Tout retour considérer comme vide (null, chaîne vide "") n'est pas envoyé au client. Par ailleurs, si la fonction retourne `false`, la connexion est complètement interrompue avec le client (il devra réinitialiser un EventSource). L'exemple ci-dessus retourne donc uniquement un résultat lorsque le nombre aléatoire obtenu est entre 0 et 30. 

# Flow SSE
Cette version de SSE permet un contrôle plus manuelle sur les envoies de messages à l'instance JavaScript. Un exemple concret d'utilisation est, par exemple, d'offrir une barre de chargement (qui se met à jour réellement selon les étapes réalisées). Donc, ce type de SSE à une fin définie au niveau du serveur contrairement aux autres qui sont destinées à être appelé jusqu'à l'arrêt de l'instance JavaScript.

Exemple d'utilisation au sein d'un contrôleur :
```php
class ExampleController extends Controller
{
    public function initializeRoutes()
    {
        $this->get("/sse", "flow");
    }

    public function flow()
    {
        return $this->sseFlow(function ($send) {
            $start = microtime(true);
            $n = 37;
            $unitValue = 100 / (($n != 0) ? $n : 1);

            for ($i = 0; $i < $n; ++$i) {
                $send($i, ['message' => "test #$i", 'progress' => (($i) * $unitValue)]);
                sleep(1); // Simulation d'un traitement lourd
            }

            $secondsElapsed = microtime(true) - $start;
            $send('END', ['message' => 'Test effectué en ' . format('decimal', $secondsElapsed, 2, 2) . ' secondes', 'progress' => 100]);
        });
    }
}
```
L'utilisation est semblable au _streaming_ SSE puisqu'il faut fournir également un _callback_ à la méthode `sseFlow` qui constitue le corps des opérations qui se déroule dans le contexte du SSE. Par contre, ce callback reçoit en argument une fonction qui permet d'effectuer l'envoie du message simplement et correctement à l'instance JavaScript. Dans, dans l'exemple ci-dessus, `$send` est en réalité une fonction qui prend deux arguments : l'identifiant de l'évènement et les données.  

# Intégration JavaScript

```javascript
let sseInstance = new EventSource("/sse");
sseInstance.addEventListener('message', function (event) {
    console.log(event.data);
});
```  