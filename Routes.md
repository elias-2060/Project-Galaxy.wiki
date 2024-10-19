### @app.route("/api/register", methods=["POST"])
- This adds a user to the database and it immediatly also makes a planet with a settlement and a town_hall in it.
- The flask_session will also get the user_name and user_id.

### @app.route("/api/login", methods=["POST"])
- This logs a user in the game and loads everything that he has(Planets, Settlements, Buildings) from the database.

### @app.route("/api/logout", methods=["POST"])
- This logs out the user from the game by clearing the flask_session.

### @app.route("/api/coordinates_list", methods=["GET"])
- This will give a list of coordinates where the player can put a planet on.

### @app.route("/api/planet", methods=["POST", "GET"])
- POST, this will make/add a planet to the User.
- GET, this will get the planet with all its settlements on it.

### @app.route("/api/settlement", methods=["POST", "GET"])
- POST, this will make/add a settlement to the Planet. 
- GET, this will get the settlement wit all its Buildings in it.

### @app.route("/api/add_building", methods=["POST"])
- POST, this will add a building to the settlement.

### @app.route("/api/remove_building", methods=["POST"])
- This deletes a building from the settlement.

### @app.route("/api/upgrade_building", methods=["POST", "GET"])
- POST, upgrades the building.
- GET, gets the building level.

### @app.route("/api/get_resources", methods=["GET"])
- gets the resources that appear in the frontpage

### @app.route("/api/get_building_level", methods=["GET"])
- gets building_level, time and storage.

### @app.route("/api/race_members", methods=["GET"])
- gets the information of the members of the race.

### @app.route("/api/race", methods=["POST", "GET"])
- POST, makes a race and makes the user the leader of the race.
- GET, gets the name of the race for the homepage.

### @app.route("/api/join_race", methods=["POST", "GET"])
- POST, joins an existing race.
- GET, gets al the joinable racese from the database.

### @app.route("/api/leave_race", methods=["POST"])
- leaves the race that you're in.

### @app.route("/api/add_unit", methods=["POST"])
- adds a unit to the barrack.

### @app.route("/api/get_units_in_training", methods=["GET"])
- this gets you all the units that are currently in training.

### @app.route("/api/get_construction_time", methods=["GET"])
- this gives you the construction time for the Building that you want to make.

### @app.route("/api/get_unit_training_time", methods=["GET"])
- this gives you the time that is needed to train your unit.

### @app.route("/api/get_barrack_space", methods=["GET"])
- this gives you the amount of space that is already used from the barrack and the total capacity of the barrack.

### @app.route("/api/start_farming", methods=["POST"])
- this will start a timer and farm buildingmaterials/rations over time.

### @app.route("/api/collect_resources", methods=["POST"])
- this allows you to collect the resources after the timer is done.

### @app.route("/api/get_all_planets", methods=["POST"])
- this will give you a list with all your planets.