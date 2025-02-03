# Welcome to the woodencog wiki!

This mod also adds to proxy recipes, they work as the create recipes.

* `temperature` Set item output temperature 
* `copyheat` Enables the recipe to copy the heat of the input item (if enabled ignores temperature key)
* `cooling` Amount of temperature cooled by the recipe (only if copyheat enabled)


### Heated Pressing
woodencog:heated_pressing
### Heated Mixing
woodencog:heated_mixing

Example:
```Json
{
  "type": "woodencog:heated_pressing",
  "ingredients": [
    {
        "type": "tfc:heatable",
        "min_temp": 921,
        "ingredient": {
          "item": "tfc:metal/ingot/bismuth_bronze"
        }
    }
  ],
  "results": [
    {
      "item": "tfc:metal/ingot/bismuth_bronze",
      "temperature": 500,
      "cooling": 100,
      "copyheat": true
    }
  ]
}
```
## Sequenced Assembly
This is not a new recipe type. In order copy heat through the sequence pressing should have copyheat enabled, deploying copies heat by default (no proxy recipe)
Here is an example that shoul cover all cases.
```Json
{
  "type": "create:sequenced_assembly",
  "ingredient": {
    "type": "tfc:heatable",
    "min_temp": 300,
    "ingredient": {
      "item": "gtceu:titanium_ingot"
    }
  },
  "transitionalItem": {
    "item": "gtceu:titanium_ingot"
  },
  "sequence": [
    {
      "type": "woodencog:heated_pressing",
      "ingredients": [
        {
          "item": "gtceu:titanium_ingot"
        }
      ],
      "results": [
        {
          "item": "gtceu:titanium_ingot",
          "copyheat": true
        }
      ]
    },
    {
      "type": "woodencog:heated_pressing",
      "ingredients": [
        {
          "item": "gtceu:titanium_ingot"
        }
      ],
      "results": [
        {
          "item": "gtceu:titanium_ingot",
          "copyheat": true
        }
      ]
    },
    {
      "type": "create:deploying",
      "ingredients": [
        {
          "item": "gtceu:titanium_ingot"
        },
        {
          "tag": "minecraft:planks"
        }
      ],
      "results": [
        {
          "item": "gtceu:titanium_ingot"
        }
      ]
    }
  ],
  "results": [
    {
      "item": "gtceu:naquadah_ingot"
    }
  ],
  "loops": 1
}
```
