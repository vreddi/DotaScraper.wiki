`ItemAbilityType` describes the type of the ability the item possesses. It is an enum.

| Property | Value | Description                                                                                                                                                          |
|----------|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Active   | 0     | Active items must be used in order to apply their effects. Active items can consume mana, have cooldowns, and usually have some method of targeting related to them. |
| Passive  | 1     | Passive items apply their effects either permanently as soon as they are bought or activated.                                                                        |
| Use      | 2     | Usage based items are referred as consumption based items. These items may be only used a limited number of times.                                                   |