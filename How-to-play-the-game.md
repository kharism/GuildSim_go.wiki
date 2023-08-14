## How to play
### Objective
Objective of the game is to defeat the boss monster of each act. The player will play and draft hero cards, explore area, defeat monster to get into boss monster. Hero played will generate resource for player, or do something advantageous to the player. Exploring area will unlock stronger heroes, monsters, and more difficult area. And monsters will hurt player each turn if you have it on center row.

The player will have HP and each turn some monsters on center field will inflict damage to player, dealing damage. If HP goes to 0, it is game over.

### UI and Flow of the game
![](https://github.com/kharism/GuildSim_go/blob/main/img/ui.jpg
- at start draw 5 cards from center deck and put them on top of row. Also draw 5 cards from main deck to their hand
- player then can do these things
  - play hero cards. just left click on card on the hand to play it and move it to cards played zone. Playing hero card will generate you resource to pay cost for either recruit/defeat/explore cards in center row.
  - explore area card. You'll need to have enough resource to explore card
  - defeat monster card. You'll need to have enought resource to defeat monster. Some monster are recruitable if you can pay it's cost.
  - recruit hero card. You'll need to have enought resource to defeat monster.
  - use item. left click on item icon on top left screen to show what items you have. You can use item by left click on the item and click ok. Some item are not usable and only provide bonus eff in passive manner
  - look at what cards on deck and discard/cooldown pile. TO do this right click on the main deck or cooldown box. Note that cards on main deck are shuffled.
- once player feels enough move has been made, player click on the end turn button. This will 
  - send all card on hand and played list to discard/cooldown pile
  - remove all exploration and combat point
  - execute on punish event on monster on center row or player's hand/played list. If player have block point each damage will reduce the block point instead. If no block point exists, then the player takes damage to their HP instead.
  - remove the remaining block point if there are some remains
- starts a new turn

If by the player does not recruit or defeat or explore or disarm any card from center row in a turn, then all cards on center row will be shuffled into center deck then draw 5 new cards. This happened after removing all exploration/combat point and before execute punish. So the new cards will be the one that do punishing. Use it as a way to escape from unfavorable scenario (this is gambling you can get into even less favorable scenario)

#### Card
![](https://github.com/kharism/GuildSim_go/blob/main/img/card.jpg)

#### How to read cards
cards from hand will do as many thing as it can. Like for example Pyro Knight will mention
``` Gain 2 combat point and discard 1 card```
this means gaining combat will happened first then player will discard 1 card. If you don't have any card on your hand, then you just gain 2 combat without discarding any card.

now for other example rookie mage
```Discard 1 card then draw 2 cards```
this means in order to draw 2 cards, you need to discard 1 card first. If you can't discard 1 card then you don't get to draw.

#### Item
Since version v0.1.0alpha I add Item mechanic. Relic that is non-consumable and gives permanent buff, and potion, consumable 1 time use item. Left click on item icon to see what you have at the moment.
#### overlay
Some card in center row will have overlay mechanic on them. This mechanic will stack 1 or more cards on top of base card. In order to interact (defeat/recruit/disarm) with the base card you need to pay cost of the top card first. If the stack has punishment, then the base cards will do it's punishment and followed by the top card of the stack.
