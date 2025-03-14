# Welcome to the woodencog wiki!

This mod also adds to heated recipes, they work as the create recipes.

* `temperature` Set item output temperature 
* `copyheat` Enables the recipe to copy the heat of the input item (if enabled ignores temperature key)
* `cooling` Amount of temperature cooled by the recipe (only if copyheat enabled)


### Heated Pressing
woodencog:heated_pressing
### Heated Mixing
woodencog:heated_mixing
### Heated Compacting
woodencog:heated_compacting

Example:
```Json
{
    "type": "woodencog:heated_mixing",
    "ingredients": [
        {
            "ingredient": {
                "item": "tfc:metal/ingot/gold"
            },
            "min_temp": 1017.6,
            "max_temp": 3000
        }
    ],
    "results": [
        {
            "fluid": "tfc:metal/gold",
            "nbt": {},
            "amount": 100
        }
    ],
    "heatRequirement": 1017.6
}
```

```Json
{
    "type": "woodencog:heated_pressing",
    "ingredients": [
        {
            "ingredient": {
                "item": "tfc:metal/double_ingot/gold"
            },
            "min_temp": 699.6,
            "max_temp": 3000
        }
    ],
    "results": [
        {
            "item": "tfc:metal/sheet/gold",
            "temperature": 0,
            "copy_heat": true,
            "cooling": 0
        }
    ]
}
```

```Json
{
    "type": "woodencog:heated_compacting",
    "ingredients": [
        {
            "ingredient": {
                "item": "tfc:metal/ingot/gold"
            },
            "min_temp": 932.8,
            "max_temp": 3000
        },
        {
            "ingredient": {
                "item": "tfc:metal/ingot/gold"
            },
            "min_temp": 932.8,
            "max_temp": 3000
        },
        {
            "ingredient": {
                "item": "tfc:powder/flux"
            },
            "min_temp": 0,
            "max_temp": 0
        }
    ],
    "results": [
        {
            "item": "tfc:metal/double_ingot/gold",
            "temperature": 0,
            "copy_heat": true,
            "cooling": 0
        }
    ],
    "heatRequirement": 932.8
}
```