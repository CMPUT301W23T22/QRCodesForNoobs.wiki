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
| Has its own geolocation | Geolocation |
| Processed by processor | Processor |
| Has comments on it | Comment |
| Be displayed on the map | Map |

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
