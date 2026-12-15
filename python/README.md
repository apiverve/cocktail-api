Cocktail Recipe API
============

Cocktail Recipe retrieves cocktail recipes by drink name or ingredient, providing measured ingredients, preparation instructions, and recommended glassware. Responses include serving categories and ingredient counts, with support for pulling random drinks.


[![PyPI version](https://img.shields.io/pypi/v/apiverve-cocktailrecipe.svg)](https://pypi.org/project/apiverve-cocktailrecipe/)

This is a Python wrapper for the [Cocktail Recipe API](https://apiverve.com/marketplace/cocktail?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Installation

Using `pip`:

```bash
pip install apiverve-cocktailrecipe
```

Using `pip3`:

```bash
pip3 install apiverve-cocktailrecipe
```

---

## Configuration

Before using the Cocktail Recipe API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient

# Initialize the client with your APIVerve API key
api = CocktailAPIClient("[YOUR_API_KEY]")

query = { "name": "martini" }

try:
    # Make the API call
    result = api.execute(query)

    # Print the result
    print(result)
except Exception as e:
    print(f"Error: {e}")
```

---

## Usage

The Cocktail Recipe API documentation is found here: [https://docs.apiverve.com/ref/cocktail](https://docs.apiverve.com/ref/cocktail?utm_source=pypi&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```python
# Import the client module
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient

# Initialize the client with your APIVerve API key
api = CocktailAPIClient("[YOUR_API_KEY]")
```

---

## Perform Request

Using the API client, you can perform requests to the API.

###### Define Query

```python
query = { "name": "martini" }
```

###### Simple Request

```python
# Make a request to the API
result = api.execute(query)

# Print the result
print(result)
```

###### Example Response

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

## Error Handling

The API client provides comprehensive error handling through the `CocktailAPIClientError` exception. Here are some examples:

### Basic Error Handling

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient, CocktailAPIClientError

api = CocktailAPIClient("[YOUR_API_KEY]")

query = { "name": "martini" }

try:
    result = api.execute(query)
    print("Success!")
    print(result)
except CocktailAPIClientError as e:
    print(f"API Error: {e.message}")
    if e.status_code:
        print(f"Status Code: {e.status_code}")
    if e.response:
        print(f"Response: {e.response}")
```

### Handling Specific Error Types

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient, CocktailAPIClientError

api = CocktailAPIClient("[YOUR_API_KEY]")

query = { "name": "martini" }

try:
    result = api.execute(query)

    # Check for successful response
    if result.get('status') == 'success':
        print("Request successful!")
        print(result.get('data'))
    else:
        print(f"API returned an error: {result.get('error')}")

except CocktailAPIClientError as e:
    # Handle API client errors
    if e.status_code == 401:
        print("Unauthorized: Invalid API key")
    elif e.status_code == 429:
        print("Rate limit exceeded")
    elif e.status_code >= 500:
        print("Server error - please try again later")
    else:
        print(f"API error: {e.message}")
except Exception as e:
    # Handle unexpected errors
    print(f"Unexpected error: {str(e)}")
```

### Using Context Manager (Recommended)

The client supports the context manager protocol for automatic resource cleanup:

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient, CocktailAPIClientError

query = { "name": "martini" }

# Using context manager ensures proper cleanup
with CocktailAPIClient("[YOUR_API_KEY]") as api:
    try:
        result = api.execute(query)
        print(result)
    except CocktailAPIClientError as e:
        print(f"Error: {e.message}")
# Session is automatically closed here
```

---

## Advanced Features

### Debug Mode

Enable debug logging to see detailed request and response information:

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient

# Enable debug mode
api = CocktailAPIClient("[YOUR_API_KEY]", debug=True)

query = { "name": "martini" }

# Debug information will be printed to console
result = api.execute(query)
```

### Manual Session Management

If you need to manually manage the session lifecycle:

```python
from apiverve_cocktailrecipe.apiClient import CocktailAPIClient

api = CocktailAPIClient("[YOUR_API_KEY]")

query = { "name": "martini" }

try:
    result = api.execute(query)
    print(result)
finally:
    # Manually close the session when done
    api.close()
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=pypi&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=pypi&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
