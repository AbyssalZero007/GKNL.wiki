# GKNL Databse

## Introdduction
The GKNL database consists of three databases
1. Player
2. FP
3. Map

Responsible for the database is **Anmia**

## Changes
All changes to the database are communicated in advance. The exact time depends on the scope of the change and urgency.

## Player
This database contains player related data. 
### player
### faction
### roles
### roster
### login
### unit
### battle_report
### battle_honours
### scars
### bh_on_unit
### scar_on_unit

## FP
Used to keep track of fp earned in systems for factions

### faction
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| facid | Primary key | INT | TRUE | TRUE |  |
| name |  | VARCHAR(45) | TRUE | TRUE |  |

### system
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| sysid | Primary Key | INT | TRUE | TRUE | |
| name |  | VARCHAR(45) | TRUE | TRUE |  |

### faction_fp_in_system
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| facid | Foreign Key | INT | TRUE | FALSE | References faction table |
| sysid | Foreign Key | INT | TRUE | FALSE | References system table |
| fp | Foreign Key | INT | TRUE | FALSE |  |
| facid | Foreign Key | DATETIME | TRUE | FALSE | Auto generates timestamp on insert! |

## Map
Contains data for planets, systems, tiles etc. Largest database of the three.

### atmosphere
### bids
### buildings
### faction
### gravity
### habitability
### mine_on_tile
### moons
### planet
### planettrait
### resource on planet
### resources
### scouted
### sysbonus
### systems_bonus
### tiles