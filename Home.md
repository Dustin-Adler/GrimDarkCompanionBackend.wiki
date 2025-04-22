## ``users``
| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | primary key               |
| ``username``        | string    | not null, indexed, unique |
| ``email``           | string    | not null, indexed, unique |
| ``password_digest`` | string    | not null                  |
| ``session_token``   | string    | not null, indexed, unique |
| ``time_zone``       | string    | not null                  |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* index and uniqueness on ``email`` and ``username``, to quickly find the account, and make sure that each user has one clearly defined account for login as well as creating friends list.
* index and uniqueness on ``session_token``, quickly validate the user and make sure that we don't have two or more accounts sharing info accidentally.
* _A user has_many friends_ this relationship will need to be repeated for both foreign keys of the friends table
* _A user has_many lists_
* _A user has_many models_
* _A user has_many games_


## ``armies``
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | primary key                    |
| ``name``       | string    | not null                       |
| ``description``| string    | not null                       |

* _an army has_many models_
* _an army has_many detachments_


## ``detatchment``
| Column Name          | Data Type | Details                        |
|----------------------|-----------|--------------------------------|
| ``id``               | integer   | primary key                    |
| ``name``             | string    | not null                       |
| ``description``      | string    | not null                       |
| ``army_id``          | integer   | not null                       |

* _a detachment has_one army_
* _a detachment has_many strategems_
* _a detachment has_many enhancements_


## ``unit``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``id``            | integer   | primary key                    |
| ``name``          | string    | not null                       |
| ``note``          | string    | not null                       |
| ``list_id``       | integer   |                                |
| ``leader_one_id`` | integer   |                                |
| ``leader_two_id`` | integer   |                                |
| ``sqaud_id``      | integer   | not null                       |
| ``sqaud_quantity``| integer   | not null                       |
| ``enhancement_id``| integer   |                                |

* _a unit has_many leaders_
* _a unit has_one squad_
* _a unit has_one enhancement_


## ``model``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``id``            | integer   | primary key                    |
| ``name``          | string    | not null                       |
| ``description``   | string    | not null                       |
| ``movement``      | integer   | not null                       |
| ``cost``          | integer   | not null                       |
| ``min_quantity``  | integer   | not null                       |
| ``max_quantity``  | integer   | not null                       |
| ``unit_limit``    | integer   | not null                       |
| ``toughness``     | integer   | not null                       |
| ``armour_save``   | integer   | not null                       |
| ``invuln_save``   | integer   | not null                       |
| ``wounds``        | integer   | not null                       |
| ``leadership``    | integer   | not null                       |
| ``obj_control``   | integer   | not null                       |
| ``abilities``     | array     |                                |
| ``leaders``       | array     |                                | 
| ``enhancements``  | array     | not null                       |

* _a model has_one army_
* _a model has_many detachments_
* _a model has_many leaders_
* _a model has_many abilities_
* _a model has_many strategems_
* _a model has_many keywords_
* _a model has_many weapons_
* _a model has_one enhancement_


## ``model_weapons``
| Column Name          | Data Type | Details                        |
|----------------------|-----------|--------------------------------|
| ``model_id``         | integer   | not null                       |
| ``weapon_id``        | integer   | not null                       |

* _a model_weapon has_one model_
* _a model_weapon has_one weapon_

## ``weapons``
| Column Name          | Data Type | Details                        |
|----------------------|-----------|--------------------------------|
| ``id``               | integer   | primary key                    |
| ``name``             | string    | not null                       |
| ``meelee``           | bool      | not null                       |
| ``range``            | integer   | not null                       |
| ``attacks``          | integer   | not null                       |
| ``proficiency``      | integer   | not null                       |
| ``strength``         | integer   | not null                       |
| ``damage``           | string    | not null                       |

* _a weapon has_many models_
* _a weapon has_many abilities_


## ``weapon_abilities``
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| ``weapon_id``   | integer   | primary key                    |
| ``ability_id``  | string    | not null                       |

* _a weapon_ability has_one weapon_
* _a weapon_ability has_one ability_


## ``available_strategems``
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| ``model_id``    | integer   | primary key                    |
| ``strategem_id``| integer   | not null                       |

* _available_strategems has_one model_
* _available_strategems has_one strategem_


## ``strategems``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``id``            | integer   | primary key                    |
| ``name``          | string    | not null                       |
| ``when``          | string    | not null                       |
| ``target``        | string    | not null                       |
| ``effect``        | string    | not null                       |
| ``restrictions``  | string    | not null                       |
| ``detachment_id`` | integer   | not null                       |

* _strategems has_one detachment_
* _strategems have_many keywords_


## ``strategem_keywords``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``strategem_id``  | integer   | not null                           |
| ``keyword_id``    | string    | not null                       |

* _strategems_keywords has_one strategem_
* _strategems_keywords has_one keyword_

## ``model_keywords``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``model_id``  | integer   | not null                           |
| ``keyword_id``    | string    | not null                       |

* _model_keywords has_one model_
* _model_keywords has_one keyword_


## ``abilities``
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| ``id``          | integer   | primary key                    |
| ``name``        | string    | not null                       |
| ``description`` | string    | not null                       |
| ``rule``        | string    | not null                       |
| ``example``     | string    | not null                       |
| ``tldr``        | string    | not null                       |

* _an ability has_many models_
* _an ability has_many weapons_

## ``enhancements``
| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| ``id``             | integer   | primary key                    |
| ``name``           | string    | not null                       |
| ``description``    | string    | not null                       |
| ``detachment_id``  | integer   | not null                       |
| ``cost``           | integer   | not null                       |
| ``rule``           | string    | not null                       |

* _a enhancement has_one detachment_
* _a enhancement has_many models_


## ``enhancement_keywords``
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| ``enhancement_id``  | integer   | not null                           |
| ``keyword_id``    | string    | not null                       |

* _enhancement_keywords has_one enhancement_
* _enhancement_keywords has_one keyword_


## ``keywords``
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| ``id``       | integer   | primary key                    |
| ``name``     | string    | not null                       |

* _a keyword has_many models_


## ``lists``
| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| ``id``         | integer   | primary key                    |
| ``army_id``    | integer   | primary key                    |
| ``name``       | string    | not null                       |
| ``note``       | string    | not null                       |
| ``user_id``    | integer   | not null                       |
| ``value``      | integer    | not null                      |

* _a list belongs_to an owner_
* _a list has_one army_
* _a list has_many units_


## ``games``
| Column Name         | Data Type | Details     |
|---------------------|-----------|-------------|
| ``id``              | integer   | primary key |
| ``player_1_id``     | integer   | not null, indexed |
| ``player_2_id``     | integer   | not null, indexed |
| ``game_name``       | string    | not null    |
| ``description``     | text      | not null    |
| ``list_value_limit``| integer   | not null    |
| ``mission_rule_id`` | integer   | not null    |
| ``deployment_id``   | integer   | not null    |
| ``terrain_layout_id``| integer  | not null    |
| ``battle_round``    | integer   | not null    |
| ``player_1_list_id``| integer   | not null    |
| ``player_2_list_id``| integer   | not null    |
| ``player_1_vp``     | integer   | not null    |
| ``player_2_vp``     | integer   | not null    |

* _a game has_many participants_
* _a game has_many lists_
* _a game has_many secondary_objs_
* _a game has_many secondary_objs_

## ``deployments``
| Column Name          | Data Type | Details     |
|----------------------|-----------|-------------|
| ``id``               | integer   | primary key |
| ``name``             | string    | not null    |
| ``deployment_layout``| image     | not null    |


## ``terrain_layouts``
| Column Name         | Data Type | Details     |
|---------------------|-----------|-------------|
| ``id``              | integer   | primary key |
| ``name``            | string    | not null    |
| ``terrain_layout``  | image     | not null    |


## ``mission_rules``
| Column Name         | Data Type | Details     |
|---------------------|-----------|-------------|
| ``id``              | integer   | primary key |
| ``name``            | string    | not null    |
| ``description``     | string    | not null    |


## ``secondary_objectives``
| Column Name         | Data Type | Details     |
|---------------------|-----------|-------------|
| ``id``              | integer   | primary key |
| ``name``            | integer   | not null    |
| ``description``     | integer   | not null    |


## ``games_secondary_objectives``
| Column Name               | Data Type | Details     |
|---------------------------|-----------|-------------|
| ``id``                    | integer   | primary key |
| ``game_id``               | integer   | foreign key, indexed ,not null |
| ``player_id``             | integer   | foreign key, not null    |
| ``secondary_objective_id``| integer   | foreign key, not null    |

* _a games_secondary_objective has_one game_
* _a games_secondary_objective has_one player_
* _a games_secondary_objective has_one secondary_objective_

## ``friends``
| Column Name     | Data Type | Details              |
|-----------------|-----------|----------------------|
| ``id``          | integer   | primary key          |
| ``friend_1_id`` | integer   | foreign key, indexed, not null |
| ``friend_2_id`` | integer   | foreign key, indexed, not null |
| ``pending``     | boolean   | not null |

* index on both ``friend_1_id`` and ``friend_2_id`` in order to speed up friends list queries
* _A friend belongs_to a User_
