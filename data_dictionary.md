# Data Dictionary

## 1. Dataset Overview

This project analyzes competitive Counter-Strike: Global Offensive (CS:GO) matchmaking data to identify gameplay patterns associated with winning rounds on Dust2.

The original dataset, `mm_master_demos.csv`, contains 955,466 damage-event records across multiple maps and 33 columns. After filtering for Dust2, the project dataset contains 217,505 damage events from 304 matches. These events were aggregated into 7,811 match-round records for round-level analysis.

The project uses three primary datasets:

| Dataset | Unit of observation | Description |
|---|---|---|
| `dust2` | Damage event | Original damage-event records filtered to Dust2. |
| `round_data` | Match-round | Aggregated round-level information used for association mining and classification. |
| `killing_blows` | Estimated killing-blow event | Events estimated to have caused a player's cumulative health damage to reach at least 100 within a match-round. |

**Important:** A row in the original dataset represents a damage event, not an entire round or match. A row in `round_data` represents one match-round.

## 2. Original Damage-Event Attributes

The following attributes originate from the source dataset. Some fields may be missing for particular events or rounds.

| Attribute | Meaning | Type / notes |
|---|---|---|
| `Unnamed: 0` | Original row/index field from the source CSV. | Integer; identifier/index, generally not used as a model feature. |
| `file` | Identifier or filename associated with the recorded match/demo. | String; used to distinguish matches. |
| `map` | Map on which the event occurred. | Categorical string; filtered to Dust2 for this project. |
| `date` | Date associated with the match/demo. | Date or string. |
| `round` | Round number within the match. | Integer. |
| `round_type` | Round classification supplied by the dataset. | Categorical string. |
| `winner_team` | Team recorded as the round winner. | Categorical string. |
| `winner_side` | Side that won the round: Terrorist (`T`) or Counter-Terrorist (`CT`). | Categorical string; used as the classification target after aggregation. |
| `att_id` | Identifier of the attacking player. | Integer or string identifier. |
| `vic_id` | Identifier of the player receiving damage. | Integer or string identifier. |
| `att_rank` | Competitive rank of the attacker, when available. | Numeric/categorical; may be missing. |
| `vic_rank` | Competitive rank of the victim, when available. | Numeric/categorical; may be missing. |
| `avg_match_rank` | Average rank associated with the match. | Numeric; may be missing. |
| `att_team` | Team identifier/name for the attacker. | Categorical string. |
| `vic_team` | Team identifier/name for the victim. | Categorical string. |
| `att_side` | Side of the attacking player (`T` or `CT`). | Categorical string; can be missing for world/environment damage. |
| `vic_side` | Side of the player receiving damage (`T` or `CT`). | Categorical string. |
| `tick` | Demo tick at which the event was recorded. | Integer. |
| `seconds` | Time value associated with the event. | Numeric. |
| `hp_dmg` | Health damage dealt by the event. | Numeric. |
| `arm_dmg` | Armor damage dealt by the event. | Numeric. |
| `hitbox` | Hitbox/body region struck. | Categorical string. |
| `wp` | Weapon or damage source recorded for the event. | Categorical string. |
| `wp_type` | General weapon category. | Categorical string; source values include weapon categories and may include unknown/world values. |
| `award` | Award or event-related value recorded in the source data. | Categorical or numeric, depending on source encoding. |
| `att_pos_x` | Attacker's original X coordinate on the map. | Numeric. |
| `att_pos_y` | Attacker's original Y coordinate on the map. | Numeric. |
| `vic_pos_x` | Victim's original X coordinate on the map. | Numeric. |
| `vic_pos_y` | Victim's original Y coordinate on the map. | Numeric. |
| `ct_eq_val` | Counter-Terrorist team's equipment value. | Numeric. |
| `t_eq_val` | Terrorist team's equipment value. | Numeric. |
| `is_bomb_planted` | Indicates whether the bomb had been planted at the time represented by the record. | Boolean or binary. |
| `bomb_site` | Bomb site associated with the planted bomb (`A` or `B`), when applicable. | Categorical string; commonly missing when no bomb has been planted. |

## 3. Round-Level Attributes (`round_data`)

The `round_data` DataFrame aggregates damage events into one record per match-round. It contains 7,811 rows and 52 columns. The attributes below describe the main fields and feature groups used in the analysis; they are not intended to be an exhaustive listing of every intermediate or engineered column in the DataFrame.

| Attribute / feature group | Meaning | Type / notes |
|---|---|---|
| `file` | Match/demo identifier. | String; combined with `round` to identify a match-round. |
| `round` | Round number within the match. | Integer. |
| `winner_side` | Side that won the round (`T` or `CT`). | Categorical; target variable for the Random Forest model. |
| `winner_team` | Team identifier/name recorded as the round winner. | Categorical string. |
| `round_type` | Round classification. | Categorical string. |
| `ct_eq_val` | Counter-Terrorist equipment value associated with the round. | Numeric. |
| `t_eq_val` | Terrorist equipment value associated with the round. | Numeric. |
| `is_bomb_planted` | Indicates whether the bomb was planted during the round. | Boolean or binary. |
| `bomb_site` | Site where the bomb was planted (`A` or `B`), when applicable. | Categorical; missing when no site is applicable. |
| `hp_dmg_ct` / `hp_dmg_t` | Total health damage attributed to each side in the round. | Numeric. |
| `arm_dmg_ct` / `arm_dmg_t` | Total armor damage attributed to each side in the round. | Numeric. |
| `damage_events_ct` / `damage_events_t` | Number of recorded damage events attributed to each side. | Integer counts. |
| `unique_attackers_ct` / `unique_attackers_t` | Number of distinct attackers represented in the damage events for each side. | Integer counts. |
| Weapon-category event counts | Recorded damage-event counts grouped by side and weapon category, including Rifle, Pistol, SMG, Grenade, Sniper, Heavy, and Equipment. | Integer counts; these count recorded damage events, not every weapon use or shot. |

## 4. Estimated Killing-Blow Attributes (`killing_blows`)

The `killing_blows` DataFrame contains estimated killing-blow events used in the DBSCAN positioning analysis. A killing blow is estimated as the first damage event at which cumulative health damage to a victim reaches or exceeds 100 within the same match-round.

| Attribute | Meaning | Type / notes |
|---|---|---|
| `file` | Match/demo identifier. | String. |
| `round` | Round number. | Integer. |
| `tick` | Tick associated with the estimated killing blow. | Integer. |
| `att_id` | Attacker/player identifier. | Identifier. |
| `vic_id` | Victim/player identifier. | Identifier. |
| `att_side` | Attacker's side (`T` or `CT`). | Categorical string. |
| `vic_side` | Victim's side (`T` or `CT`). | Categorical string. |
| `wp` | Weapon or damage source associated with the event. | Categorical string. |
| `wp_type` | General weapon category. | Categorical string. |
| `attacker_mapX` | Attacker's transformed X map coordinate. | Numeric; used for spatial analysis. |
| `attacker_mapY` | Attacker's transformed Y map coordinate. | Numeric; used for spatial analysis. |
| `bomb_site` | Bomb site associated with the round, when applicable. | Categorical string (`A` or `B`). |

**Caveat:** The dataset records damage events rather than an authoritative kill-event log for this analysis. Therefore, the cumulative-damage method produces an estimate of the killing blow and should be interpreted as such.

## 5. Engineered Attributes for Apriori Association Mining

The Apriori analysis uses a transaction-style matrix of binary indicators. Each indicator represents whether a condition or event was present in a round.

### Round and economy conditions

| Attribute | Meaning | Type |
|---|---|---|
| `ROUND_ECO` | Indicates an economy round. | Boolean / binary. |
| `ROUND_FORCE_BUY` | Indicates a force-buy round. | Boolean / binary. |
| `ROUND_NORMAL` | Indicates a normal/full-buy round. | Boolean / binary. |
| `ROUND_PISTOL_ROUND` | Indicates a pistol round. | Boolean / binary. |
| `ROUND_SEMI_ECO` | Indicates a semi-eco round. | Boolean / binary. |
| `CT_ECON_ADVANTAGE` | Indicates the Counter-Terrorists had an equipment-value advantage greater than $5,000. | Boolean / binary. |
| `T_ECON_ADVANTAGE` | Indicates the Terrorists had an equipment-value advantage greater than $5,000. | Boolean / binary. |
| `BALANCED_ECONOMY` | Indicates neither side exceeded the defined $5,000 equipment-value advantage threshold. | Boolean / binary. |
| `BOMB_PLANTED` | Indicates that the bomb was planted during the round. | Boolean / binary. |

### First-elimination conditions

| Attribute | Meaning | Type |
|---|---|---|
| `CT_FIRST_LOST` | Indicates the Counter-Terrorists lost the first player in the round. | Boolean / binary. |
| `T_FIRST_LOST` | Indicates the Terrorists lost the first player in the round. | Boolean / binary. |
| `FIRST_ELIMINATION_IDENTIFIED` | Indicates that a first elimination could be identified from the available event data. | Boolean / binary. |

### Weapon and prior-round conditions

| Attribute / feature group | Meaning | Type |
|---|---|---|
| CT/T weapon-category indicators | Indicate whether a side had recorded damage events in a weapon category, such as Rifle, Pistol, SMG, Grenade, Sniper, Heavy, or Equipment. | Boolean / binary. |
| `CT_AWP_EVENT` | Indicates a recorded CT AWP event. | Boolean / binary. |
| `T_AWP_EVENT` | Indicates a recorded T AWP event. | Boolean / binary. |
| `PRIOR_PISTOL_CT_WIN` | Indicates the Counter-Terrorists won the relevant prior pistol round. | Boolean / binary. |
| `PRIOR_PISTOL_T_WIN` | Indicates the Terrorists won the relevant prior pistol round. | Boolean / binary. |
| `HAS_PRIOR_PISTOL_RESULT` | Indicates a prior pistol-round result was available. | Boolean / binary. |

### Outcome indicators

The transaction matrix also includes round-outcome indicators such as `CT_WIN` and `T_WIN`. These identify the winning side and are used as consequents in association rules.

## 6. Random Forest Model Attributes

The Random Forest model uses 29 input features to predict `winner_side`. The train/test split is performed by match, so rounds from the same match do not appear in both sets.

The model's input features include round/economy conditions, bomb-plant information, first-elimination information, and side-specific weapon-category event counts. The target is:

| Attribute | Meaning | Type |
|---|---|---|
| `winner_side` | Winning side of the round (`T` or `CT`). | Categorical target variable. |

The following features were among the most important in the fitted model:

| Feature | Meaning |
|---|---|
| `BOMB_PLANTED` | Whether the bomb was planted during the round. |
| `CT_RIFLE_EVENTS` | Number of recorded Counter-Terrorist rifle damage events. |
| `T_RIFLE_EVENTS` | Number of recorded Terrorist rifle damage events. |
| `CT_SMG_EVENTS` | Number of recorded Counter-Terrorist SMG damage events. |
| `CT_SNIPER_EVENTS` | Number of recorded Counter-Terrorist sniper damage events. |

Feature importance describes how useful a feature was to the fitted model's predictions. It does not, by itself, establish that the feature causes a round win.

## 7. Data Processing and Interpretation Notes

- **Dust2 filtering:** The original multi-map dataset was filtered to records where the map was Dust2.
- **Match-round identification:** `file` and `round` are used together to identify a match-round.
- **Missing `bomb_site`:** This field is often missing because a bomb site is not applicable before the bomb is planted or in rounds where no bomb is planted.
- **Missing `att_side`:** Some events are attributed to world/environment damage rather than a player, so an attacker side may not be available.
- **Economy advantage:** An equipment-value difference greater than $5,000 was used as the threshold for an economy advantage.
- **Map coordinates:** Player coordinates were transformed using the Dust2 map image and calibration parameters before spatial clustering.
- **Killing-blow estimation:** Estimated killing blows are derived from cumulative health damage reaching at least 100 for a victim within a match-round.
- **Event counts:** Weapon-category counts are counts of recorded damage events, not a complete count of shots fired, weapon purchases, or all weapon interactions.
- **Timing and prediction:** Some engineered features, including bomb-plant and in-round event features, occur during the round. They can help classify the completed round but would not necessarily be available before the round begins. The model should therefore be interpreted as round-outcome classification using recorded round information, not as a purely pre-round prediction system.
- **Data types:** The types listed in this document describe the intended meaning of each field.

## 8. Dataset Source

The original dataset is available on Kaggle:

[CS:GO Matchmaking Damage Dataset](https://www.kaggle.com/datasets/skihikingkevin/csgo-matchmaking-damage/data)

