# UI & Storyboard
TODO

# CRC cards
| **Player** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Use device | Device |
| Access geolocation | Geolocation |
| Read and write comments | Comment |
| Scan and save codes | Scannable Code |
| Access and be part of leaderboard | Leaderboard |
| Access and modify account | Account |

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
| | Scannable code |
| | Map |

***

| **Util** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Calculate scannable codes score | Scannable code|
| Assign human readable name to scannable code |

***

| **Comment** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represents a comment | Scannable code |
| Could be read by players | Account |

| **Scannable code** | |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent a QR code or a barcode | Player |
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
| Has a localized list of scannable codes | Device |
| | Scannable Code |

***
