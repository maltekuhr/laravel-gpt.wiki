For handling complex prompts, we provide a utility - `BladePromptService`. It helps streamline your code by taking a blade file from your GPTRequests directory and rendering it.

The `render` method of the service takes three parameters:

1. The path to your blade file.
2. The name of the blade file.
3. An array of variables that should be available in the blade file.

This design offers flexibility - feel free to place your blade files anywhere else for reuse or to accommodate your preferred folder structure.

#### Example
The blade file `system.blade.php` is located in the same directory as the `GPTRequest` class.
```php
return BladePromptService::render(__DIR__, 'system', [
    'customer' => $customer,
    'order' => $order,
])
```