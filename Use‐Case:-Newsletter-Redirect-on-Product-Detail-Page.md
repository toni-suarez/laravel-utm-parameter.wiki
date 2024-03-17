In this use case, we'll demonstrate how to implement a newsletter redirect feature on a product detail page. When users arrive at the product detail page via a newsletter link, they will be redirected to a special offer or promotion related to the product.

## Scenario
Consider an e-commerce platform that offers various products, each with its own product detail page. The platform runs a newsletter campaign to promote certain products and wants to provide subscribers with exclusive deals or promotions when they click on the newsletter links and land on the respective product detail pages.

## Implementation
To implement the newsletter redirect feature, we'll create a controller method that checks for the presence of specific UTM parameters associated with the newsletter campaign. If the required UTM parameters are found, the controller method will redirect the user to a designated page related to the product promotion.

```php
namespace App\Http\Controllers;

use Suarez\UtmParameter\Facades\UtmParameter;

class ProductDetailController extends Controller
{
    public function show($productId)
    {
        // Check if the UTM parameter 'source' has the value 'newsletter'
        if (UtmParameter::has('source', 'newsletter')) {
            // Redirect to a special offer or promotion related to the product
            return redirect()->route('product.special', $productId);
        }

        // Default behavior: Show the regular product detail page
        return view('product.detail', ['productId' => $productId]);
    }
}
```

In this controller method, the show() function receives the $productId as a parameter and checks if the UTM parameter source has the value newsletter. If the condition is met, indicating that the user arrived via the newsletter campaign, the controller redirects them to a special offer or promotion related to the product.

## Route Setup
To route incoming requests to the show() method, you need to define a corresponding route in your routes/web.php file:

```php
use App\Http\Controllers\ProductDetailController;

Route::get('/product/{productId}', [ProductDetailController::class, 'show'])->name('product.detail');
```

Now, when users click on the newsletter link and visit a product detail page (e.g., /product/{productId}), they will be automatically redirected to a special offer or promotion related to the product if they arrived via the newsletter campaign. Otherwise, they will see the regular product detail page.

## Conclusion
Implementing a newsletter redirect feature on a product detail page using the Laravel UTM-Parameters package is a powerful way to provide personalized experiences for users arriving via newsletter campaigns. By leveraging UTM parameters, you can increase user engagement and conversion rates on your e-commerce platform.
