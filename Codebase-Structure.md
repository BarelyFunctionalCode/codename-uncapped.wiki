## Singletons

- NetworkManager
	- Manage network peers
	- Accepts/Rejects connections
	- Authentication

	```
	+ Dictionary<PeerID, PlayerID> Peers
	+ Func	CreatePlayer
	```

- PlayerManager
	- Manage players
	- Listen to player inputs
	- Send/Receive chat between players

	```
	+ List<PlayerID> Players
	```

- EntityManager
	- Manages entities
	- Loading entities
		- Characters
		- Projectiles
		- Flags
		- Vehicles
	- Interactions between entities
		- Damage checks
		- Collision checks

	```
	+ List<Projectiles> Projectiles
	+ List<Characters>  Characters
	+ List<Flags>	    Flags
	+ List<Vehicles>    Vehicles
	+ Func	Spawn
	+ Func	SpawnRPC
	+ Func	Despawn
	+ Func	DespawnRPC
	```

- LevelManager
	- Manage level geometry
	- Load/Unload level

	```
	+ Scene CurrentLevel
	```

- GameManager
	- Manages game mode    
	- Assign players to teams
	- Load game mode
	- Track stats
        - Kill count
        - Deaths
        - Flag captures

	```
	+ GameModeBase CurrentGameMode
	```

## Classes

- Entity
    ```
    + float Health
    + float Energy
    + float Speed
    + OnHit: Event
    ```

- Static: Entity
    - Barriers
    - Bridges
    - Walls
    - Towers

- Item:	Entity
    - Pickups
    - Thrown Grenades

- Character: Entity
    ```
    + PlayerController: Component
        + PlayerID
        + Latency
        + Camera
            + Cinemachine Brain
            + Audio Listener
        + HUD
            + Canvas
            + Scaler
            + Raycaster
            + ChatBox: UI
        + PlayerInfo:	  Component
        + PlayerControls: Component
        + PlayerLoadout:  Component
            + ClassType
            + Weapons
            + Core
            + GrenadePrefab
    ```

- Weapon
    ```
    + int AmmoCount
    + ProjectilePrefab:	Component
    + UI:		        Component
        - Reticle Sprite
        - Ammo Text

    + OnFired:	Event
    ```
	
	
- Projectile
    ```
    + float Damage
    + float Speed
    + float Impulse

    + OnImpact:	Event
    ```


- GameModeBase
    ```
    + isComplete

    + TeamStructure: Component
    + PhaseSystem:   Component
    + GameStats:	 Component
    + WinConditions: Component
    ```


- TeamStructure
    ```
	+ List<string>			  TeamNames
	+ Dictionary<int, string> TeamAssignments
	+ EventHandler			  OnPlayerChangedTeam
	+ Event					  PlayerChangedteam
    ```
	
	
- PhaseSystem
    - Game mode session state
        - WARMUP
        - ACTIVE
        - ENDGAME

    ```
    + enum Phase

    + Event PhaseChanged
    + Phase CurrentPhase
    + float CountDown
    ```
	
	
- GameStats
    - Owns all events in the game mode
        - KILLS
        - FLAG_CAPTURES
        - DEATHS
    - Stats are accumulated to be queried for other purposes
        - displaying players' kill count
        - checking win conditions

    ```
    + enum StatsGroup

    + Dictionary<StatGroup, Dictionary> stats
    ```
	
	
- WinConditions
    - A list of win conditions related to a game mode

    ```
    + List<WinConditionItem> win_conditions
    ```
	

- WinConditionItem
	- A single win condition
		- FLAG_CAPTURES
		- KILLS

        ```
		+ StatEventType	stat_type
		+ int			value
        ```
	

- StatTracker
	- Collection of stat events for a given team or player

	```
	+ int ID
	+ Dictionary<StatEventType, int> stats
	```
	

- StatEvent
	- A single event that occurred
		- KILL
		- FLAG_CAPTURE

		```
		+ enum			StatEventType
		+ StatEventType	StatType
		+ float			Value
		+ int			Source
		+ int			Target
		```