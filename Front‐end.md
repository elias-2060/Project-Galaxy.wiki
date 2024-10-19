# React Components

This code contains reusable components for React applications. These components allow you to easily create buttons, displayBoxes, ... with different styles and functionalities.

## Components

### App

- This component represents the main application.
- This file contains the routing configuration

### Game

- This component represents the main application layout and functionality.
- It displays various components such as buttons, display boxes, a dropdown menu, and a planet image.

### Register

- Renders a user registration page.
- Allows users to input a username, email, password and confirm password.
- The registration information is sent to the database when the form is submitted and accepted.

### Login

- Renders a user login page.
- Allows users to input a username and password.
- You'll be able to log in to your account with the right combination of username and password.

### ButtonWithPicture

- Renders a button with a background image.
- Props:
  - `imageUrl`: URL of the background image.
  - `width`: Width of the button.
  - `height`: Height of the button.
  - `event` (optional): onClick event handler.

### ButtonWithText

- Renders a button with text content.
- Props:
  - `value`: Text content of the button.
  - `width`: Width of the button.
  - `height`: Height of the button.
  - `event` (optional): onClick event handler.

### ButtonWithTextAndImg

- Renders a button with text content and an image.
- Props:
  - `value`: Text content of the button.
  - `width`: Width of the button.
  - `height`: Height of the button.
  - `event` (optional): onClick event handler.
  - `imgUrl`: URL of the image to be displayed.

### SegmentButton

- Renders a button with a background image.
- Props:
  - `imgUrl`: URL of the background image.
  - `width`: Width of the button.
  - `height`: Height of the button.
  - `event` (optional): onClick event handler.

### DisplayBox

- Renders a display box with specified text content, width, and height.
- Props:
  - `value`: Text content of the display box.
  - `width`: Width of the display box.
  - `height`: Height of the display box.

### AchievementContent

- Renders a container for achievement content with scrollable buttons.
- Displays a list of achievement buttons.
- Props: None.

### DisplayBoxWithPicture

- Renders a display box with an image and text content.
- Props:
  - `value`: Text content of the display box.
  - `width`: Width of the display box.
  - `height`: Height of the display box.
  - `imgUrl`: URL of the image to be displayed.

### DropDownMenu

- Renders a dropdown menu with buttons to toggle visibility of various content.
- Props: None.

### RaceContent

- Renders a container for race-related content.
- Displays buttons for creating and joining alliances.
- Props: None.

### SettingContent

- Renders a container for setting-related content.
- Displays a button for logging out.
- Props: None.

### Planet

- Renders a planet with segments and segment buttons.
- Props:
  - `imgUrl`: URL of the planet image.
  - `secondSettlementUnlocked`: Boolean indicating whether the second settlement has been unlocked.
  - `thirdSettlementUnlocked`: Boolean indicating whether the third settlement has been unlocked.


### BuildingGrid

- renders a building grid which players can use to build structures
- props -`buildMode`: use state variable indicating if the user is in buildmode -`toggleBuildMode`: function that toggles build mode -`structureType`: the currently selected structure type -`setStructureType`: function that sets the currently selected structure type

### GridRow

- renders a row of grid cells, used in displaying the building grid
- props -`buildMode`: use state variable indicating if the user is in buildmode -`toggleBuildMode`: function that toggles build mode -`structureType`: the currently selected structure type -`setStructureType`: function that sets the currently selected structure type

### GridCell

- renders a grid cell, used in desplaying the building grid
- props -`buildMode`: variable indicating if the user is in buildmode -`toggleBuildMode`: function that toggles build mode -`structureType`: the currently selected structure type -`setStructureType`: function that sets the currently selected structure type

### ShopBar

- renders a shop in sidebar form which players can use to buy structures
- props -`show`: variable indicating if the shop should be shown -`buildMode`: use state variable indicating if the user is in buildmode -`toggleBuild`: function that toggles build mode -`structureType`: the currently selected structure type -`setStructureType`: function that sets the currently selected structure type -`lvl` : lvl of the structure

### ShopItemButton

- renders a shop item button, used in the shop
- props -`children`: text displayed in the button -`buildMode`: use state variable indicating if the user is in buildmode -`toggleBuild`: function that toggles build mode -`structureType`: the currently selected structure type -`setStructureType`: function that sets the currently selected structure type

### RaceCreateMenu

- Renders a form for creating a new alliance.
- Allows users to input alliance name and description.
- Props: None.

### RaceJoinMenu

- Renders a list of existing alliances for users to join.
- Displays alliance names and descriptions in a scrollable list.
- Allows users to select an alliance to join.
- Props: None.

### RaceBox

- This will show the container for anything related to the race(creating, joining, chat).
- It will show this box when you click on the race button.
- There is a settings button in the raceBox that will bring you to the RaceSettingsMenu onClick.

### RaceSettingsMenu

- Renders information about the guild.
- Displays every member and their role, level.

### ChatBox
- Renders a chatbox where you can send a message. (the message will only be shown locally)

### BuildingInfo

- Renders information about a building structure.
- Displays the level, production rate, storage capacity, and upgrade requirements.
- Allows users to upgrade, delete, collect resources, and start training/farming/mining.
- Props:
  - `structureType`: Type of the structure.
  - `cellPosition`: Position of the cell where the building is placed.
  - `onUpgrade`: Function to handle the upgrade action.
  - `onDelete`: Function to handle the delete action.

### AttackMap

- Renders a draggable map that the player can use to scout other players' planets to attack them.
- Props:
  - `OpponentToggle`: Function to toggle visibility of the opponents information.

### OpponentInfo

- Renders an opponent's planet information
- Displays the player name, race name, building resources, food and troops
- Props:
  - `planet_posX`: X coordinate of the opponent's selected planet.
  - `planet_posY`: Y coordinate of the opponent's selected planet.

### SoldierSelection

- Renders a soldier selection menu for choosing soldier types.
- Allows users to select a soldier type and start training.
- Props:
  - `onClose`: Function to close the soldier selection menu.
  - `onStartFarming`: Function to start farming.
  - `setProductionType`: Function to set the production type.

### DevelopmentTimer

- Renders a timer for tracking development time.
- Displays the time left for development.
- Props:
  - `startTime`: Start time in milliseconds.
  - `totalTime`: Total time in milliseconds.

### SettlementAndPlanetMenu

- Menu that allows the player to unlock more settlements, buy new planets and switch between owned planets.
- Props:
  - `unlockSecondSettlement`: Function to unlock a second settlement.
  - `unlockThirdSettlement`: Function to unlock a third settlement.

### SendingTroops

- Renders the view that shows the player's troops being sent to another player's planet for them to attack.
- The player are able to see how much time is left before the troops arrive and can go into combat mode from this screen when the timer reaches 0.
- Props:
  - `toggleCombatMode`: Function to toggle the CombatMode view.
  - `playerPlanetName`: Name of the player's planet.
  - `opponentPlanetName`: Name of the opponent's planet.

### CombatView

- Renders the combat view.
- The player gets given an option to choose which unit they send into battle. They can see how many of the unit they own and its passive once selected.
- there are two buttons the player can press to start combat, one being the "battle" button which simulates one turn of combat and the other being the "autoplay button".
- Props:
  - `playerPlanetName`: Name of the player's planet.
  - `opponentPlanetName`: Name of the opponent's planet.

### Tutorial

- Message box that contains a tutorial that can be hidden by pressing the 'X' in the top right corner of the box
- Props:
  - `children`: The tutorial text.
  - `hideTutorial`: function that hides the tutorial.
  - `index`: Number corresponding to the index of the boolean in the array that controls the tutorials visibility.
  - `className`: ClassName of the div containing the tutorial, used to style the div with CSS.

### TutorialSwitch

- Switch that makes all tutorials visible/not visible
- Props:
  - `toggleTutorials`: Function that toggles the visibility of all tutorials to true/false.

### ErrorComponent

- Renders an error message overlay in the middle of the screen.
- Props:
  - `message`: The error message to be displayed.
- Example Usage:
  ```jsx
  <ErrorComponent message="An unexpected error occurred" />

### SpaceshipList

- Renders a list of spaceships with their details.
- Props:
  - None
- Functionality
  - This component renders a list of spaceships with their details.
  - It includes a button to toggle the visibility of the spaceship list.
  - Ingoing and outgoing spaceships are displayed separately.
- SpaceshipList Component Details
  - The component maintains the state of `showList` to control the visibility of the spaceship list.
  - It uses a hardcoded list of spaceships for demonstration purposes.
  - Each spaceship object includes:
    - `id`: Unique identifier of the spaceship.
    - `name`: Name of the spaceship.
    - `type`: Type of cargo carried by the spaceship.
    - `direction`: Direction of the spaceship (incoming or outgoing).
    - `arrivalTime`: Time when the spaceship is expected to arrive.
    - `departureTime`: Time when the spaceship is expected to depart.

### useEffect

```javascript
useEffect(() => {
//code
}, [])
```

- useEffect is a way to perform side effects in function components, it will run once by default after every render.
- You can also use the dependency array(the "[ ]") to control when it will run.

## Usage

1. Import the desired component into your React component:

```javascript
import { ButtonWithPicture, ButtonWithText, SegmentButton } from "./Buttons";
```

2. Use the components in your JSX:

```jsx
<ButtonWithPicture
  imageUrl="example.jpg"
  width={100}
  height={50}
  event={handleClick}
/>
```

## Adding Components

1. Create a function with the Components name.

```javascript
// Name the component
const LogOutComponent = () => {
  // Define the component, you can use existing components. And return it.
  // Example:
  return (
    <div className="logOut">
      {/* Rendering ButtonWithText component for logging out */}
      <ButtonWithText width={200} height={50} value="Log out"></ButtonWithText>
    </div>
  );
};
```

2. Export the component, so you can use it in other components.

```javascript
export default LogOutComponent;
```

3. Import the component where you need it.

```javascript
import LogOutComponent from "./LogOutComponent";
```

## Interaction

### axios 

```javascript
//GET request, for POST just change "get" with post
const response = await axios.get("http://localhost:8080/api/user", { withCredentials: true });
```

- axios is a library for making HTTP requests, it can send requests and handle responses.

### CORS/@cross_origin()

- This is from Flask_CORS and it will allow cross origin resource sharing from the specified origin, this is necessary when your flask server and client are not on the same domain(:8080, :5173).

### @app.route(/api/example, method=['POST'])

- When a POST request is send to the /api/example endpoint, it will call the function that is under it.

### Flask-session

```javascript
# Making a Flask app using the library
app = Flask("game_classes", template_folder="frontend/templates")

# Set the secret key to the secret key in the environment variables
app.config["SECRET_KEY"] = os.environ.get("SECRET_KEY")

# set the session to be permenant and use a signer
app.config["SESSION_PERMANENT"] = True
app.config["SESSION_USE_SIGNER"] = True
app.config["SQLALCHEMY_DATABASE_URI"] = db_url
app.config["SESSION_TYPE"] = "sqlalchemy"

db = SQLAlchemy(app)

app.config["SESSION_SQLALCHEMY"] = db

# Set the session to the app
Session(app)
```

- We have configured Flask-Session to use SQLAlchemy for storing session data in the postgres database, the session cookies are permenantly and signed for security.