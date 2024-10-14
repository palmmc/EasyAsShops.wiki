# Editing with JSON
For editing shop data directly as JSON, you'll have to write everything out manually. Here is the documentation for how new additions should be formatted.


***
## Main JSON Format
```
     "title": string,   # Form title.
     "content": string,   # Form description.
     "categories": [...]   # List of categories.
```
> ### Placeholders
> **{balance}** - EconomyPilot balance.
> 
> **{score:ID}** - Player scoreboard score.
> ### Example
> ```json
> {
>     "title": "Shop",
>     "content": "Balance: ${balance}",
>     "categories": []
> }
> ```
***
## Category JSON Format
```
     "title": string,   # Display title for category.
     "icon": string   # Path to icon image for category.
     "items": [...]   # List of items.
     "subcategories"?: [...]   # Optional list of subcategories.
```
> ### Placeholders
> 
> ### Example
> ```json
> {
>     "title": "Blocks",
>     "icon": "textures/blocks/grass_side_carried.png",
>     "items": [
>         {
>             "item": "minecraft:stone",
>             "title": "Stone",
>             "price": 0,
>             "value": 5,
>             "category": "blocks",
>             "icon": "textures/blocks/stone.png",
>             "currency": "default"
>         }
>     ]
> }
> ```
***
## Item JSON Format
```
    "item": string,   # Item identifier.
    "title": string,   # Display name for item.
    "price": int,   # Price of item.
    "value": int,   # Sell price of an item.
    "category": string,   # Category identifier.
    "icon": string   # Path to icon image for item.
```
> ### Placeholders
> 
> ### Example
> ```json
> {
>     "item": "minecraft:oak_log",
>     "title": "Oak Log",
>     "price": 10,
>     "value": 0,
>     "category": "blocks",
>     "icon": "textures/blocks/log_oak.png"
> }
> ```
***
`?` = Optional
