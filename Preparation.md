# UI & Storyboard
## Story Board Screen Descriptions
![CMPUT301 UI Storyboard-STORYBOARD drawio](https://user-images.githubusercontent.com/55634251/229603172-7f5e93f1-e775-4645-9a07-2a129a9a0b3f.png)


## User Interface Flow
![CMPUT301 UI Storyboard- FINAL CHECKPOINT  UI FLOW drawio](https://user-images.githubusercontent.com/55634251/229603234-7c6af7cd-8cf7-40ae-aaf2-50094de4f7e8.png)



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
