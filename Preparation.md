# UI & Storyboard
TODO

# CRC cards
| **Player** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Scan codes to save to their account | Account |
| Save photo and location | Map |
| Leave comment on scanned codes | Photo |
| Has an account  | Scannable code |
| | Comment  

***

| **Device** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Scan codes | Photo |
| Send geolocation to map | Map |
| Identify player | Account |

***

| **Geolocation** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent location of scannable codes | Device |
| | Scannable codes |
| | Map |

***

| **Util** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Calculate scannable codes score | Scannable code|
| Assign name to scannable code |

***

| **Comment** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represents a comment | Scannable code |
| | Account |

| **Scannable code** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent a scannable code | Player |
| Get hashed | Map |
| Has a geolocation | Photo |
| | Util |
| | Geolocation |

***

| **Leaderboard** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| List the ranking of players | Account |
| Estimate rank of current account ranking| Scannable Code |
| | Player |
| | Geolocation |

***

| **Account** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent account of player | Player |
| Store collected scannable codes | Scannable Code |
| | Device |

***

| **Photo** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent the picture at which codes are scanned | Player |
| Store collected scannable codes | Scannable Code |

***

| **Map** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent a map in which scannable codes are displayed | Scannable Code |
| Display device location | Device |

***

| **Region** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Area on map | Map |
| Has a localized list of code | Device |

***
