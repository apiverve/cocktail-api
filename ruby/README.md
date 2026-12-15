# Cocktail Recipe API - Ruby Gem

Cocktail Recipe retrieves cocktail recipes by drink name or ingredient, providing measured ingredients, preparation instructions, and recommended glassware. Responses include serving categories and ingredient counts, with support for pulling random drinks.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_cocktail'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_cocktail
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_cocktail'

# Initialize the client
client = APIVerve::Cocktail::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({ name: "martini" })

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ name: "martini" })
  puts response["data"]
rescue APIVerve::Cocktail::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Cocktail::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Cocktail::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
```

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

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/cocktail?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/cocktail?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/cocktail?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
