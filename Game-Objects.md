
## [`Achievement`]
[`Achievement`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Achievement.py

## [`Building`]
[`Building`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Building.py

## [`General`]
[`General`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/General.py

## [`Planet`]
[`Planet`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Planet.py

### Attributes
- `planet_id`: An ID uniquely representing the planet.
- `planet_x`: The x position of the planet on the galaxy map.
- `planet_y`: The y position of the planet on the galaxy map.
- `user_id`: An optional ID of the user that owns the planet. No user id means the planet is unowned.
- `planet_name`: TODO
- `building_materials`: TODO
- `rations`: TODO
- `settlements`: A relation with all the settlements that are present on the planet.
- `user`: A relationship linking to the user that owns the planet. No user means the planet is unowned.

### Methods
- `__init__`: Initialize a new planet.  
    Passing a `planet_id` is not required. If left out the id will be constructed based on the current date, time and a random number.

- `add_settlement`: TODO

- `add_resources`: TODO

- `transfer_resources`: TODO

- `update`: TODO

- `create_link_to`: Create a link from the planet the function is called on towards the other provided planet.

- `create_link_from`: Create a link to the planet the function is called on from the other provided planet.

- `remove_link_to`: Remove the existing link from the planet the function is called on towards the other provided planet.

- `remove_link_from`: Remove the existing link to the planet the function is called on from the other provided planet.

- `get_by_pos`: Get a planet from the database based on it's position in the galaxy.

- `get_by_uuid`: Get a planet from the database based on it's id.

- `save`: Save the planet to the database.

- `delete`: Delete the planet from the database

## [`Race`]
[`Race`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Race.py

## [`Settlement`]
[`Settlement`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Settlement.py

## [`Unit`]
[`Unit`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/Unit.py

## [`User`]
[`User`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/backend/game_classes/User.py
