# UI & Storyboard
TODO

# CRC cards
| _Class_ | **Player** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Scan codes to save to their account | Account |
| Save photo and location | Map |
| Leave comment on QR codes | Photo |
| Has an account  | Scannable code |
| | Comment  

***

| _Class_ | **Device** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Scan codes | Photo |
| Send geolocation to map | Map |
| Identify player | Account |

***

| _Class_ | **Geolocation** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent location of scannable codes | Device |
| | Scannable codes |
| | Map |

***

| _Class_ | **Util** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Calculate scannable codes score | Scannable code|
| Assign name to scannable code |

***

| _Class_ | **Comment** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represents a comment | Scannable code |
| | Account |

| _Class_ | **Scannable code** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent a scannable code | Player |
| Get hashed | Map |
| Has a geolocation | Photo |
| | Util |
| | Geolocation |

***

| _Class_ | **Leaderboard** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| List the ranking of players | Account |
| Estimate rank of current account ranking| Scannable Code |
| | Player |
| | Geolocation |

***

| _Class_ | **Account** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent account of player | Player |
| Store collected scannable codes | Scannable Code |
| | Device |

***

| _Class_ | **Photo** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent the picture at which codes are scanned | Player |
| Store collected scannable codes | Scannable Code |

***

| _Class_ | **Map** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Represent a map in which scannable codes are displayed | Scannable Code |
| Display device location | Device |

***

| _Class_ | **Region** |
| :--- | :--- |
| _Responsibilities_ | _Collaborators_ |
| Area on map | Map |
| Has a localized list of code | Device |

***



<table>
    <tr>
        <td colspan="2">
            Class
        </td>
    </tr>
    </tr>
        <td colspan="1">
            Responsibility
        </td>
        <td colspan="1">
            Collaboration
        </td>
</table>