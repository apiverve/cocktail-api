Cocktail Recipe API
============

Cocktail Recipe retrieves cocktail recipes by drink name or ingredient, providing measured ingredients, preparation instructions, and recommended glassware. Responses include serving categories and ingredient counts, with support for pulling random drinks.


[![NuGet version](https://img.shields.io/nuget/v/APIVerve.API.CocktailRecipe.svg)](https://www.nuget.org/packages/APIVerve.API.CocktailRecipe)

This is a .NET wrapper for the [Cocktail Recipe API](https://apiverve.com/marketplace/cocktail?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Installation

Using the .NET CLI:
```
dotnet add package APIVerve.API.CocktailRecipe
```

Using the Package Manager:
```
nuget install APIVerve.API.CocktailRecipe
```

Using the Package Manager Console:
```
Install-Package APIVerve.API.CocktailRecipe
```

From within Visual Studio:

1. Open the Solution Explorer
2. Right-click on a project within your solution
3. Click on Manage NuGet Packages
4. Click on the Browse tab and search for "APIVerve.API.CocktailRecipe"
5. Click on the APIVerve.API.CocktailRecipe package, select the appropriate version in the right-tab and click Install

---

## Configuration

Before using the Cocktail Recipe API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```csharp
using System;
using APIVerve.API.CocktailRecipe;

class Program
{
    static async Task Main(string[] args)
    {
        // Initialize the API client
        var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

        var queryOptions = new CocktailRecipeQueryOptions {
            Name = "martini"
        };

        // Make the API call
        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                // Access response data using the strongly-typed ResponseObj properties
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Exception: {ex.Message}");
        }
    }
}
```

---

## Usage

The Cocktail Recipe API documentation is found here: [https://docs.apiverve.com/ref/cocktail](https://docs.apiverve.com/ref/cocktail?utm_source=nuget&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

###### Authentication
Cocktail Recipe API uses API Key-based authentication. When you create an instance of the API client, you can pass your API Key as a parameter.

```csharp
// Create an instance of the API client
var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");
```

---

## Usage Examples

### Basic Usage (Async/Await Pattern - Recommended)

The modern async/await pattern provides the best performance and code readability:

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.CocktailRecipe;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

        var queryOptions = new CocktailRecipeQueryOptions {
            Name = "martini"
        };

        var response = await apiClient.ExecuteAsync(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

### Synchronous Usage

If you need to use synchronous code, you can use the `Execute` method:

```csharp
using System;
using APIVerve.API.CocktailRecipe;

public class Example
{
    public static void Main(string[] args)
    {
        var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

        var queryOptions = new CocktailRecipeQueryOptions {
            Name = "martini"
        };

        var response = apiClient.Execute(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

---

## Error Handling

The API client provides comprehensive error handling. Here are some examples:

### Handling API Errors

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.CocktailRecipe;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

        var queryOptions = new CocktailRecipeQueryOptions {
            Name = "martini"
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            // Check for API-level errors
            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
                Console.WriteLine($"Status: {response.Status}");
                return;
            }

            // Success - use the data
            Console.WriteLine("Request successful!");
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
        catch (ArgumentException ex)
        {
            // Invalid API key or parameters
            Console.WriteLine($"Invalid argument: {ex.Message}");
        }
        catch (System.Net.Http.HttpRequestException ex)
        {
            // Network or HTTP errors
            Console.WriteLine($"Network error: {ex.Message}");
        }
        catch (Exception ex)
        {
            // Other errors
            Console.WriteLine($"Unexpected error: {ex.Message}");
        }
    }
}
```

### Comprehensive Error Handling with Retry Logic

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.CocktailRecipe;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

        // Configure retry behavior (max 3 retries)
        apiClient.SetMaxRetries(3);        // Retry up to 3 times (default: 0, max: 3)
        apiClient.SetRetryDelay(2000);     // Wait 2 seconds between retries

        var queryOptions = new CocktailRecipeQueryOptions {
            Name = "martini"
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Failed after retries: {ex.Message}");
        }
    }
}
```

---

## Advanced Features

### Custom Headers

Add custom headers to your requests:

```csharp
var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

// Add custom headers
apiClient.AddCustomHeader("X-Custom-Header", "custom-value");
apiClient.AddCustomHeader("X-Request-ID", Guid.NewGuid().ToString());

var queryOptions = new CocktailRecipeQueryOptions {
    Name = "martini"
};

var response = await apiClient.ExecuteAsync(queryOptions);

// Remove a header
apiClient.RemoveCustomHeader("X-Custom-Header");

// Clear all custom headers
apiClient.ClearCustomHeaders();
```

### Request Logging

Enable logging for debugging:

```csharp
var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]", isDebug: true);

// Or use a custom logger
apiClient.SetLogger(message =>
{
    Console.WriteLine($"[LOG] {DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}");
});

var queryOptions = new CocktailRecipeQueryOptions {
    Name = "martini"
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Retry Configuration

Customize retry behavior for failed requests:

```csharp
var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]");

// Set retry options
apiClient.SetMaxRetries(3);           // Retry up to 3 times (default: 0, max: 3)
apiClient.SetRetryDelay(1500);        // Wait 1.5 seconds between retries (default: 1000ms)

var queryOptions = new CocktailRecipeQueryOptions {
    Name = "martini"
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Dispose Pattern

The API client implements `IDisposable` for proper resource cleanup:

```csharp
var queryOptions = new CocktailRecipeQueryOptions {
    Name = "martini"
};

using (var apiClient = new CocktailRecipeAPIClient("[YOUR_API_KEY]"))
{
    var response = await apiClient.ExecuteAsync(queryOptions);
    Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
}
// HttpClient is automatically disposed here
```

---

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "count": 6,
    "filteredOn": "name",
    "cocktails": [
      {
        "name": "Espresso Martini",
        "glass": "martini",
        "category": "After Dinner Cocktail",
        "ibaCategory": "New Era Drinks",
        "ingredients": [
          {
            "unit": "cl",
            "amount": 5,
            "ingredient": "Vodka",
            "amountOz": 1.69
          },
          {
            "unit": "cl",
            "amount": 3,
            "ingredient": "Coffee liqueur",
            "label": "Kahlúa",
            "amountOz": 1.01
          },
          {
            "unit": "cl",
            "amount": 1,
            "ingredient": "Syrup",
            "label": "Sugar syrup",
            "amountOz": 0.34
          },
          {
            "special": "1 strong Espresso"
          }
        ],
        "garnish": "3 coffee beans",
        "preparation": "Pour all ingredients into cocktail shaker, shake well with ice, strain into chilled cocktail glass.",
        "ingredientCount": 4,
        "estimatedStrength": "medium"
      },
      {
        "name": "Lemon Drop Martini",
        "glass": "martini",
        "category": "All Day Cocktail",
        "ibaCategory": "Contemporary Classics",
        "ingredients": [
          {
            "unit": "cl",
            "amount": 3,
            "ingredient": "Vodka",
            "amountOz": 1.01
          },
          {
            "unit": "cl",
            "amount": 2,
            "ingredient": "Triple Sec",
            "amountOz": 0.68
          },
          {
            "unit": "cl",
            "amount": 1.5,
            "ingredient": "Lemon juice",
            "amountOz": 0.51
          }
        ],
        "preparation": "Pour all ingredients into a shaker with ice. Shake well and strain into a chilled cocktail glass.",
        "ingredientCount": 3,
        "estimatedStrength": "medium"
      },
      {
        "name": "French Martini",
        "glass": "martini",
        "category": "Before Dinner Cocktail",
        "ibaCategory": "New Era Drinks",
        "ingredients": [
          {
            "unit": "cl",
            "amount": 4.5,
            "ingredient": "Vodka",
            "amountOz": 1.52
          },
          {
            "unit": "cl",
            "amount": 1.5,
            "ingredient": "Raspberry liqueur",
            "amountOz": 0.51
          },
          {
            "unit": "cl",
            "amount": 1.5,
            "ingredient": "Pineapple juice",
            "amountOz": 0.51
          }
        ],
        "garnish": "Lemon peel oil squeezed over the drink",
        "preparation": "Pour all ingredients into cocktail shaker, shake well with ice, strain into chilled cocktail glass.",
        "ingredientCount": 3,
        "estimatedStrength": "medium"
      },
      {
        "name": "Dirty Martini",
        "glass": "martini",
        "category": "Before Dinner Cocktail",
        "ibaCategory": null,
        "ingredients": [
          {
            "unit": "cl",
            "amount": 6,
            "ingredient": "Vodka",
            "amountOz": 2.03
          },
          {
            "unit": "cl",
            "amount": 1,
            "ingredient": "Vermouth",
            "label": "Dry vermouth",
            "amountOz": 0.34
          },
          {
            "unit": "cl",
            "amount": 1,
            "ingredient": "Olive juice",
            "amountOz": 0.34
          }
        ],
        "garnish": "Green olive",
        "preparation": "Stir in mixing glass with ice cubes. Strain into chilled martini glass.",
        "ingredientCount": 3,
        "estimatedStrength": "medium"
      },
      {
        "name": "Dry Martini",
        "glass": "martini",
        "category": "Before Dinner Cocktail",
        "ibaCategory": "The Unforgettables",
        "ingredients": [
          {
            "unit": "cl",
            "amount": 6,
            "ingredient": "Gin",
            "amountOz": 2.03
          },
          {
            "unit": "cl",
            "amount": 1,
            "ingredient": "Vermouth",
            "label": "Dry vermouth",
            "amountOz": 0.34
          }
        ],
        "garnish": "Lemon peel oil squeezed over the drink, or green olives if requested",
        "preparation": "Pour all ingredients into mixing glass with ice cubes. Stir well. Strain into chilled martini cocktail glass.",
        "ingredientCount": 2,
        "estimatedStrength": "medium"
      },
      {
        "name": "Porn Star Martini",
        "glass": "martini",
        "category": null,
        "ibaCategory": "New Era Drinks",
        "ingredients": [
          {
            "unit": "cl",
            "amount": 5,
            "ingredient": "Vodka",
            "label": "Vanilla vodka",
            "amountOz": 1.69
          },
          {
            "unit": "cl",
            "amount": 2,
            "ingredient": "Passion fruit liqueur",
            "amountOz": 0.68
          },
          {
            "unit": "cl",
            "amount": 5,
            "ingredient": "Passion fruit puree",
            "amountOz": 1.69
          },
          {
            "special": "2 bar spoons vanilla sugar"
          },
          {
            "unit": "cl",
            "amount": 5,
            "ingredient": "Champagne",
            "label": "Served on the side",
            "amountOz": 1.69
          }
        ],
        "garnish": "Passion fruit cup and sugar",
        "preparation": "Pour all ingredients into cocktail shaker, shake well with ice, double strain into a large chilled cocktail glass. Accompany with a shot of champagne.",
        "ingredientCount": 5,
        "estimatedStrength": "medium"
      }
    ]
  }
}
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=nuget&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=nuget&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
