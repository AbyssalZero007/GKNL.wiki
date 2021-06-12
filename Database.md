# GKNL Databse

## Introdduction
The GKNL database consists of three databases
1. Player
2. FP
3. Map

Responsible for the database is **Anmia**

Primary keys for Factions etc are uniform in all 3 databases
When foreign keys only reference within the database they are within

## Changes
All changes to the database are communicated in advance. The exact time depends on the scope of the change and urgency.

## Player
This database contains player related data. 
### player
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| pid | Primary key | INT | TRUE | TRUE |  |
| name |  | VARCHAR(45) | TRUE | TRUE |  |

### faction
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| facid | Primary key | INT | TRUE | TRUE |  |
| name |  | VARCHAR(45) | TRUE | FALSE |  |

### roles
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| roleid | Primary key | INT | TRUE | TRUE |  |
| name |  | VARCHAR(45) | TRUE | FALSE |  |

### roles_on_player
Values in table are unique in combination
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| pid | Foreign key | INT | TRUE | FALSE | References player table  |
| roleid | Foreign key | INT | TRUE | FALSE | References roles table |

### roster
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| rosterid | Primary key | INT | TRUE | TRUE |  |
| pid | Foreign key | INT | TRUE | FALSE | References player table |
| facid | Foreign key | INT | TRUE | FALSE | References faction table |
| name |  | VARCHAR(45) | TRUE | FALSE |  |
| bp |  | INTVARCHAR(45) | TRUE | FALSE |  |

### login
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| username | | VARCHAR(64) | TRUE | TRUE |  |
| pw |  | VARCHAR(128) | TRUE | FALSE |  |
| pid | Foreign key | INT | TRUE | TRUE | References player table |

### unit
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| unitid | Primary key  | INT | TRUE | TRUE |  |
| rosterid | Foreign key | INT | TRUE | FALSE | References roster table |
| name |  | Varchar(128) | TRUE | FALSE |  |
| datasheet |  | Varchar(128) | TRUE | FALSE |  |
| pl |  | INT | TRUE | FALSE |  |
| type | Foreign key | INT | TRUE | FALSE | Refers to what scars and battle honours the unit takes |


### battle_report
### battle_honours
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| bhid | Primary key  | INT | TRUE | TRUE |  |
| name |  | Varchar(45) | TRUE | FALSE |  |
| type | Foreign key | INT | TRUE | FALSE | References bh_type table |

### scars
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| scarid | Primary key  | INT | TRUE | TRUE |  |
| name |  | Varchar(45) | TRUE | FALSE |  |
| type | Foreign key | INT | TRUE | FALSE | References bh_type table |

### bh_on_unit
Values in table are unique in combination
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| bhid | Foreign key  | INT | TRUE | FALSE | References battle_honours table |
| unitid | Foreign key  | INT | TRUE | FALSE | References unit table  |

### scar_on_unit
Values in table are unique in combination
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| scarid | Foreign key  | INT | TRUE | FALSE | References scars table |
| unitid | Foreign key  | INT | TRUE | FALSE | References unit table |

### bh_type
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| typeid | Primary key  | INT | TRUE | FALSE | References scars table |
| name |  | Varchar(45) | TRUE | FALSE |  |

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
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| atmosphereid | Primary Key | INT | TRUE | TRUE | |
| name |  | VARCHAR(45) | TRUE | FALSE |  |
| desc | | VARCHAR(256) | TRUE | FALSE | | 

### bids
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| tileid | Foreign Key | INT | TRUE | FALSE| References tile table |
| facid | Foreign Key | INT | TRUE | FALSE | References faction table |
| forts | | INT | FALSE | FALSE | |
| reinforce | | BIT(1) | TRUE | FALSE | boolean |
| date | | DATETIME | TRUE | FALSE | Is set autmatically on insert |
| scout | | BITE(1) | FALSE | FALSE | boolean |
| build_1 | Foreign Key | INT | FALSE | FALSE | references building table |
| build_2 | Foreign Key | INT | FALSE | FALSE | references building table |
| build_3 | Foreign Key | INT | FALSE | FALSE | references building table |
| mine | Foreign Key | BIT(1) | FALSE | FALSE | references building table |

### buildings
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| build_id | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | TRUE | FALSE | |
| desc | | VARCHAR(256) | FALSE | FALSE | |
| benefit_40k | | VARCHAR(512) | FALSE | FALSE | |
| benefit_kt | | VARCHAR(512) | FALSE | FALSE | |
| benefit_bfg | | VARCHAR(512) | FALSE | FALSE | |
| benefit_ai | | VARCHAR(512) | FALSE | FALSE | |
| benefit_epic | | VARCHAR(512) | FALSE | FALSE | |
| benefit_apoc | | VARCHAR(512) | FALSE | FALSE | |
| benefit_system | | VARCHAR(512) | FALSE | FALSE | |

### faction
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| facid | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | TRUE | FALSE | |
| home_system | Foreign Key | INT | FALSE | FALSE | References system table |
| desc | | MEDIUMTEXT | FALSE | FALSE | FALSE |

### gravity
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| gravid | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | TRUE | TRUE | |
| desc | | VARCHAR(256) | TRUE | FALSE | |

### habitability
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| habitability | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | TRUE | TRUE | |

### mine_on_tile
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| tileid| Foreign Key | INT | TRUE | FALSE | References tile table |
| facid | Foreign Key | INT | TRUE | FALSE | References faction table |

### moons
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| planet_planetid | Foreign Key | INT | TRUE | FALSE | References planet table |
| moon_planetid | Foreign Key | INT | TRUE | FALSE | References planet table |

### planet
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| planid | Primary Key | INT | TRUE | TRUE | |
| sysid | Foreign Key | INT | TRUE | FALSE | References system table |
| name | | VARCHAR(45) | TRUE | TRUE | |
| sys_index | | INT | TRUE | FALSE | If lower than 0 (>0) number indicates a star |
| gravid | Foreign Key | INT | TRUE | FALSE | Refernces gravity table |
| atmosphereid| Foreign Key | INT | TRUE | FALSE | Refernces atmosphere table |
| habitability | Foreign Key | INT | TRUE | FALSE | Refernces habitability table |
| desc | | VARCHAR(256) | FALSE | FALSE | |
| note_1 | | VARCHAR(64) | FALSE | FALSE | |
| note_2 | | VARCHAR(64) | FALSE | FALSE | |

### planettrait
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| planettraitid | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | TRUE | TRUE | |
| desc | | MEDIUMTEXT | FALSE | FALSE | |
| trait_1 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_2 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_3 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_4 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_5 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_6 | | MEDIUMTEXT | FALSE | FALSE | |
| trait_7 | | MEDIUMTEXT | FALSE | FALSE | |
| kt_trait_1 | | MEDIUMTEXT | FALSE | FALSE | |
| kt_trait_2 | | MEDIUMTEXT | FALSE | FALSE | |


### resource on planet
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| resource_id | Foreign Key | INT | TRUE | FALSE | References resources table |
| planid | Foreign Key | INT | TRUE | FALSE | References planet table |

### resources
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| resource_id | Primary Key | INT | TRUE | FALSE | |
| name | | VARCHAR(45) | FALSE | FALSE | |
| desc | | VARCHAR(256) | FALSE | FALSE | |


### scouted
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| tileid | Foreign Key | INT | TRUE | FALSE | References tile table |
| facid | Foreign Key | INT | TRUE | FALSE | References faction table |

### sysbonus
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| sysbonusid | Primary Key | INT | TRUE | TRUE | |
| name | | VARCHAR(45) | FALSE | FALSE | |
| desc | | VARCHAR(256) | FALSE | FALSE | |

### systems_bonus
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| sysid | Foreign Key | INT | TRUE | FALSE | References system table |
| systembonusid | Foreign Key | INT | TRUE | FALSE | References sysbonus table |

### tiles

| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| tileid | Primary Key | INT | TRUE | TRUE | 
| planid | Foreign Key | INT | TRUE | FALSE | References planets table | 
| facid | Foreign Key | INT | FALSE | FALSE | Refernces faction table |
| tilenr | | INT | TRUE | FALSE | | 
| forts | | INT | TRUE | FALSE | |
| reinforce | | BIT(1) | TRUE | FALSE | boolean |
| build_1 | Foreign Key | INT | FALSE | FALSE | references building table |
| build_2 | Foreign Key | INT | FALSE | FALSE | references building table |
| build_3 | Foreign Key | INT | FALSE | FALSE | references building table |
| exists | | BIT(1) | TRUE | FALSE | boolean |
| resource_id | Foreign Key | INT | FALSE | FALSE | | 

sysid and tilenr are in combination unique!

### trait_on_planet
| Column Name  | Key | Data Type | Not Null | Unique | Comment | 
| --- | --- | --- | --- | --- | --- | 
| planid | Foreign Key | INT | TRUE | FALSE | Refernces planet table  | 
| planettraitid | Foreign Key | INT | TRUE | FALSE | Refernces planettrait table |