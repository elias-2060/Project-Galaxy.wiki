# Backend Farms, Mines and Barracks
## Building upgrades
- Buildings can now be upgraded
### Farms and Mines
- Farms and Mines gaining extra resources per hour per upgrade
- The gain of resources is started by calling the `start_gathering` function.
- Until collected, the resources are stored in the mine or farm itself and not available to the planet.
### Barracks
- Barracks unlocking extra capacity and unit-types (1 new unit per level)
- Barracks now have a training queue of at max 5 units they can train (in order of priority which is automatically assigned)
- Barracks can upgrade the units they train. This does not have an upgrade time.
- Buildings take time to upgrade (everything is in seconds)
## Settlement changes
- Settlements can now build buildings using the `build` function. This will do all checks and change everything that needs to be changed when building a building. 

**Important:** If the function returns `False` you **absolutely have to delete the building from the session.** You can do this with `session.delete(building)`.
## Unit changes:
- Added three attack units all with different stats
- Each unit now consumes food (rations) every hour, and if they don't have enough food, they starve. If you log in and more than an hour has passed, it calculates this automatically.
- An AttackUnit takes up space in the barrack (for example, a space marine takes up three spots)
- An AttackUnit now has a training time in a barrack, and will not contribute attack power and consume food until it is fully trained.
- An AttackUnit also has a certain training cost, which is different for all attack units.
### Space Marine
- This is the smallest unit so far, taking up three spaces. All the exact values are to be found in the getters in the backend.

### Space Comando
- This is a unit that is a bit bigger than the Space Marine, this takes up six spots. This unit is unlocked at barrack level two.

### Space Drones
- This is for now the most expensive unit by far and takes up 20 spots. This unit is unlocked at barrack level thee.


Something to be noted is that every value of the attack units is different for each type and level. Only the size stays the
same through levels, but is still different between units.

## Tests
- These are found in `backend/game_classes/Builings/tests/`
- You can run them by simply running `pytest` from anywhere above these tests, this could even be in the project root.

# Combat backend

## Attack class

There is now an `Attack` class that has multiple items:
### Definition
It is defined by the `planet_id` of the attacking planet and `planet_id` of the defending planet. 
They are both unique, which means a planet can only be attacked by one planet at once 
and a planet can only attack one planet at a time.
### Items
- `attacking_planet_id`: this is the UUID of the planet that is attacking.
- `defending_planet_id`: this is the UUID of the planet that is defending
- `attacking_planet`: The planet that is attacking, `Planet` instance
- `attacking_planet`: The planet that is attacking, `Planet` instance
- `_selected_attack_unit_id`: This is the UUID of the unit selected to participate in the next combat round for the attacking planet.
- `__selected_defence_unit_id`: This is the UUID of the unit selected to participate in the next combat round for the defending planet.

### Functions
- `__init__(self, attacking_planet_id: UUID, defending_planet_id: UUID) -> None`: 
Takes 2 UUID being that of the planet that is attacking and that of the planet that is being attacking.
- `get_attacking_units(self) -> list[AttackUnit]`: Gets the list of units the attacker can use.
- `get_defending_units(self) -> list[AttackUnit]`: Gets the list of units the defender can use.
- `select_unit_attacking(self, unit_id: UUID | None) -> None`: 
Selects a unit from the attacking planet for the next round.
- `select_unit_defending(self, unit_id: UUID | None) -> None`: 
Selects a unit from the defending planet for the next round.
- `play_round() -> tuple[int, int, bool, bool, str]`: Plays a round of combat.
  - Arguments:
    - `auto_select_attack`: automatically selects a unit for the attacking planet
    - `auto_select_defence`: automatically selects a unit for the defending planet
    - `auto_delete`: Automatically deletes the Attack from the database when drawn, won or lost
  - Return values:
    - `Return var 1`: Result of the roll that the attacking unit made
    - `Return var 2`: Result of the roll that the defending unit made
    - `Return var 3`: Result of whether the attacking unit lives or not
    - `Return var 4`: Result of whether the defending unit lives or not
    - `Return var 5`: String with all the passives that were activated
- `get_win() -> tuple[bool, bool, str]`: Calculates whether units live or die after combat. Also used in `play_round()`.
  - Arguments:
    - `attack_roll`: result of the roll from the attacking unit.
    - `defence_roll`: result of the roll from the defending unit.
    - `attacking_unit`: the unit that is attacking
    - `defending_unit`: the unit that is defending
  - Return values:
    - `Return value 1:` bool whether the attack unit lives
    - `Return value 2`: bool whether the defense unit lives
    - `Return value 3`: string with all the special passives that were used
- `lose() -> None`: Removes 10% of the attacking planets resources and deletes the attack from the database.
- `_win() -> None`: Gets 25% of the defenders' planet resources and deletes the attack from the database.
- `get_selected_attack_unit() -> AttackUnit | None`: Getter for the selected unit from the attacking planet.
- `get_selected_defence_unit() -> AttackUnit | None`: Getter for the selected unit from the defending planet.
- `set_selected_attack_unit() -> none`: Setter for the selected unit from the attacking planet.
- `set_selected_defence_unit() -> none`: Setter for the selected unit from the defending planet.

## Planet class
### Functions
- `attack(self, planet_to_attack_id: UUID) -> Attack`: This is used to attack another planet and get the `Attack` Class instance.

## AttackUnit class
### Functions
- `roll_dice()`: Generates a random number between zero and the attack power of the unit.
- `get_round_result()`: Virtual function that gets the dice results as input and uses the passives to calculate the outcome.
  - Arguments:
    - roll_unit: roll result of the attacking unit
    - roll_enemy: roll result of the defending unit
  - Return values:
    - The first item of the result is a bool that indicates whether the unit lives.
    - The second item of the result is a bool that indicates whether the opponent lives.
    - The third item is a string that indicates whether there were any passives used.

## Tests:
`backend/game_classes/Combat/tests_combat/test_attack_class.py`
`backend/game_classes/Units/AttackUnits/tests/test_attack_unit_getter_and_setters.py`

