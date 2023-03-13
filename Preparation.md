# UI & Storyboard
## Story Board Screen Descriptions
![CMPUT301 UI Storyboard-STORYBOARD drawio](https://user-images.githubusercontent.com/73728946/224591279-7d59bcbd-45d8-4207-a16c-9cf80f87196b.png)

## User Interface Flow
![CMPUT301 UI Storyboard- Halfway Checkpoint  UI FLOW drawio](https://user-images.githubusercontent.com/73728946/224600018-681683ac-6026-4ca9-9693-94c739eb524a.png)


# CRC cards
| **Player** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Access geolocation | Geolocation |
| Read and write comments | Comment |
| Scan and save codes | Scannable Code |
| Access and be part of leaderboard | Leaderboard |
| Access and modify account | Account |

***

| **Geolocation** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent location of scannable codes and player | Scannable Code, Player |
| Be processed by map | Map |
| Represent boundary of a region | Region |

***

| **Processor** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Calculate scores and translate codes into human readable name | Scannable Code |

***

| **Comment** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Created and read by player | Player |
| Represents a comment that has been made on a code | Scannable code |

*** 

| **Scannable code** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Scanned, saved, read by player | Player |
| Part of account information | Account |
| Has its own geolocation | Geolocation |
| Processed by processor | Processor |
| Has comments on it | Comment |
| Be displayed on the map | Map |

***

| **Leaderboard** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| List the ranking of players | Player |
| Communicate with region | Region |

***

| **Account** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent account of player | Player |
| Store collected scannable codes | Scannable Code |

***

| **Photo** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Taken by player | Player |
| Possibly part of a code | Scannable Code |

***

| **Map** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Display current player position | Player |
| Display nearby codes | Scannable Code |
| Has multiple regions | Region |

***

| **Region** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Has a localized list of scannable codes | Scannable Code |
| Has its own geolocation boundary | Geolocation |
| Used in leaderboard | Leaderboard |
| Displayed on map | Map |

***
