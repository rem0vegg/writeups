# Valsqotch | hard

> "The first and best victory is to conquer self" - Plato
> "Fortune favors the bold" - P. Vergilius Maro
> "Hope is a waking dream." - Aristotle

`neo-2.arqonara.com:25263` (Forge 1.20.1)

**Attachment:** `mods.zip`
**Author:** owl＊tree feat.chi＊tree

**Solution:**

The challenge description gives the server IP and port, and says the server is Forge 1.20.1. So I created a Minecraft Forge client for version 1.20.1 and loaded all the mods from the attachment. When I first joined the server, there was a rat's nest:

![](../assets/regen_e711046dfc.png)

Inside a building there are many slot machines. Then I checked the config of the crypto mod and found the percentages set on the slot machines:

```
#A list of items to allow being gambled with, you can have a max total of 9 different items!
valid_gambling_items = ["minecraft:diamond", "minecraft:emerald", "minecraft:bread", "minecraft:amethyst_shard", "minecraft:quartz", "minecraft:golden_apple", "minecraft:dragon_egg"]
#Percentage that 2 of the same will occur in the slot machine [0.1 = 10%, 1.0 = 100%] (Range: 0.0 - 1.0)
double_win_chance = 0.2
#Percentage that 3 of the same will occur in the slot machine [0.1 = 10%, 1.0 = 100%] (Range: 0.0 - 1.0)
triple_win_chance = 0.1
#Set the amount of items you return when you have 2 of the same in the slots machine. (Valid Range: 1 - 8)
double_payout_amount = 2
#Set the amount of items you return when you have 3 of the same in the slots machine. Note that setting this will prevent spinning the slot machine when the output slot + this value is more then the stack limit! Also keep this value higher than double_payout_amount (Valid Range: 1 - 16)
triple_payout_amount = 3
```

The jackpot chance is tiny, and I did not know how to solve this the crypto way. So I decided to mine diamonds and exchange them for genso balance. The flag is sold for 3,676,767 genso balance, and 1 diamond is worth 670 genso balance. So I needed about 85-86 stacks of diamonds to buy the flag.

I did not mine manually. I used a mod called **Baritone**, a pathfinding bot for automation such as mining. You use it by typing `#mine block1 block2 …` in chat. Since I needed diamonds, I typed `#mine minecraft:diamond_ore minecraft:deepslate_diamond_ore`. The mod then automatically finds and mines those 2 blocks. While waiting for the diamonds to collect, I could work on other challenges 🗿

![](../assets/regen_2af4abdaf9.png)

**Flag:** `PETIR{Audentes-fortuna-iuvat-Aut-magnam-vicimus-aut-domum-redimus}`

**Proof:**

![](../assets/regen_7b4469398f.png)
