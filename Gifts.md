# Gifts
Gifts are a crucial feature in the companions datapack, being one of the most incentivizing features to get a companion.

| **Guide**<br><br>[1. Mechanics](#Mechanics)<br><br>[2. Advancements](#Advancements)<br><br>[3. Gift Items](#Gift-Items) |
|:---------------------------------------------------------------------------------------------------------------|


## Mechanics
Every 600 seconds (10 minutes) each online player has a chance to become eligible to receive a gift. The player will be notified with the following chat message if they become eligible for a gift: <br>
`"Your companion has a gift for you! Walk over to them to claim it."`

Chance to receive gift can be calculated by `(friendship_level - (friendship_level % 2)) * 0.025 + 0.1`<br>
Where level 0 has a 10% chance of receiving a gift and level 10 has a 35% chance.

<details>
<summary>Technical Details</summary>
<br>
1. When the first companion is created on the server, a schedule command will schedule the function check_for_gift for 10 minutes<br>
2. Each player with the `cmp.companion` tag will test the predicate check_for_gift which has a 1/10 chance of success.<br>
3. The server will schedule to function to run again in 10 minutes. If the player's predicate test was a success they will get the tag `cmp.ready_for_gift`<br>
4. Each tick all players with the `cmp.ready_for_gift` tag are tested to check if they are within 3 blocks of their companion, if so they call function get_gift<br>
5. The player receives the item from a loot table depending on their dimension and the tag `cmp.ready_for_gift` is removed
</details>


## Advancements
Gifts are currently used in four advancements, including one challenge (An Unusual Gift)

| Advancement Name  | Description                                                | Info                                                                                                                                                                            | Version Added |
|-------------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| What Could It Be? | Receive a gift from your companion                         | Parent: Introductions<br>Advancement is granted as soon as player receives the item from a gift, no matter their dimension                                                      | v1.0.0        |
| The Hottest Gift  | Receive a hot gift from your companion while in the nether | Parent: What Could It Be?<br>Advancement is granted if the player collects the gift item while in the nether dimension, regardless of where they were when notified of the gift | v1.0.0        |
| A Gift From Above | Receive a gift from your companion in the end dimension    | Parent: What Could It Be?<br>Advancement is granted if the player collects the gift item while in the end dimension, regardless of where they where when notified of the gift   | v1.0.0        |
| An Unusual Gift   | Have your companion gift you an ultra-rare dragon head     | Parent: A Gift From Above<br>Advancement is granted if the player receives a dragon head as a gift                                                                              | v1.0.0        |

## Gift Items
Each dimension has unique gift items, item chances and friendship level requirements for receiving certain items. Some items can be gifted in two or more dimensions.
### Overworld

<table>
<tr><th>Friendship Level 0+ </th><th>Friendship Level 3+</th><th>Friendship Level 5+</th><td>Friendship Level 8+</tr>
<tr><td>

| Item                   | Chance |
|------------------------|--------|
| Diamond                | 42%    |
| Golden Apple           | 33%    |
| Ender Pearl            | 25%    |
| Totem of Undying       | 0%     |
| Enchanted Golden Apple | 0%     |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Diamond                | 37%    |
| Golden Apple           | 30%    |
| Ender Pearl            | 22%    |
| Totem of Undying       | 11%    |
| Enchanted Golden Apple | 0%     |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Diamond                | 34%    |
| Golden Apple           | 28%    |
| Ender Pearl            | 21%    |
| Totem of Undying       | 10%    |
| Enchanted Golden Apple | 7%     |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Diamond                | 33%    |
| Golden Apple           | 27%    |
| Ender Pearl            | 20%    |
| Totem of Undying       | 10%    |
| Enchanted Golden Apple | 7%     |
| Nether Star            | 3%     |

</td></tr> </table>

### The Nether
<table>
<tr><th>Friendship Level 0+ </th><th>Friendship Level 2+</th><th>Friendship Level 6+</th><td>Friendship Level 9+</tr>
<tr><td>

| Item                   | Chance |
|------------------------|--------|
| Ender Pearl            | 34%    |
| Golden Apple           | 31%    |
| Netherite Scrap        | 15%    |
| Blaze Rod              | 10%    |
| Ghast Tear             | 10%    |
| Wither Skeleton Skull  | 0%     |
| Enchanted Golden Apple | 0%     |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Ender Pearl            | 31%    |
| Golden Apple           | 28%    |
| Netherite Scrap        | 14%    |
| Blaze Rod              | 9%     |
| Ghast Tear             | 9%     |
| Wither Skeleton Skull  | 9%     |
| Enchanted Golden Apple | 0%     |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Ender Pearl            | 27%    |
| Golden Apple           | 24%    |
| Netherite Scrap        | 12%    |
| Blaze Rod              | 8%     |
| Ghast Tear             | 8%     |
| Wither Skeleton Skull  | 8%     |
| Enchanted Golden Apple | 11%    |
| Nether Star            | 0%     |

</td><td>

| Item                   | Chance |
|------------------------|--------|
| Ender Pearl            | 26%    |
| Golden Apple           | 23%    |
| Netherite Scrap        | 12%    |
| Blaze Rod              | 8%     |
| Ghast Tear             | 8%     |
| Wither Skeleton Skull  | 8%     |
| Enchanted Golden Apple | 10%    |
| Nether Star            | 5%     |

</td></tr></table>

### The End
<table>
<tr><th>Friendship Level 4+ </th><th>Friendship Level 6+</th><th>Friendship Level 6+</th><td>Friendship Level 10+</tr>
<tr><td>

| Item          | Chance |
|---------------|--------|
| Diamond       | 48%    |
| Ender Pearl   | 33%    |
| Chorus Flower | 19%    |
| Shulker Shell | 0%     |
| Dragon Head   | 0%     |
| Elytra        | 0%     |

</td><td>

| Item          | Chance |
|---------------|--------|
| Diamond       | 43%    |
| Ender Pearl   | 30%    |
| Chorus Flower | 17%    |
| Shulker Shell | 11%    |
| Dragon Head   | 0%     |
| Elytra        | 0%     |

</td><td>

| Item          | Chance |
|---------------|--------|
| Diamond       | 41%    |
| Ender Pearl   | 29%    |
| Chorus Flower | 16%    |
| Shulker Shell | 10%    |
| Dragon Head   | 4%     |
| Elytra        | 0%     |

</td><td>

| Item          | Chance |
|---------------|--------|
| Diamond       | 38%    |
| Ender Pearl   | 26%    |
| Chorus Flower | 15%    |
| Shulker Shell | 9%     |
| Dragon Head   | 4%     |
| Elytra        | 8%     |

</td></tr></table>
