**WARNING: This is still a work in progress. The program is not yet fully complete**

# Trading Posts & Banks
- **This file is related to use of the `tradingPost.lua` program and some of the data contained within `data/banking`**
- **Only Operators can use and setup this program**

## How to setup a Trading Post
- Place a 2x1 Monitor, player detector (Ducky Peripherals) and chest directly next to a command computer
- Copy this line `wget https://raw.githubusercontent.com/sleepy-evelyn/SnR-Computer-Guild/refs/heads/main/programs/tradingPost.lua tradingPost.lua` and paste into the computer to download the program
- Run the program by typing `tradingPost`
- Provide it with a URL to a JSON file that includes all the information for the trading post. You can find an example [here](https://github.com/sleepy-evelyn/SnR-Computer-Guild/blob/main/data/banking/tradingPosts/_example.json)
- **(optional)** You can link trading posts to Nation Banks by id, for example `centralia`. Banks must be defined in [this file](https://github.com/sleepy-evelyn/SnR-Computer-Guild/blob/main/data/banking/banks.json) and must at the very least have the location of the banks Blaze Banker which stores all the currency for that Nations Bank.

## Trading Post - JSON Format
An example has been provided below of how to create a trading file. 

> Don't include any of the `// comments` in your actual file. They're only included to explain what each key represents.

```json5
{
  // The number of days it takes before a new set of random trades are provided
  "tradeCycle": 3,
  // (optional) The maximum amount of total trades that can happen before this trading post is disabled. 
  "maxTradesPerCycle": 1000,
  // (optional) The unique ID of the bank this trading post could connect to. 
  // Banks are defined within: github.com/sleepy-evelyn/SnR-Computer-Guild/blob/main/data/banking/banks.json
  "bank": "centralia",
  
  // List of all available trades
  "trades": [
    {
        "item": "minecraft:copper_ingot",
        "name": "Copper Ingot",
        // The amount required for this trade. In this example 12 copper ingots.
        "amount": 12,
        // The value in spurs that should be given for this trade
        "value": 8,
        // How many trades a single player can do before the next trade cycle
        "limit": 100,
        // (optional) How much random variation this trade can have above or below the base value. 
        // In this example the computer can therefore set the price between 5 and 11 spurs
        "variation": 3,
        // (optional) The chance this trade will be selected. (0 > 1)
        "chance": 0.1,
    },
    // Another example. Trades are included in an array
    {
        "item": "minecraft:iron_ingot",
        "name": "Iron Ingot",
        "amount": 1,
        "value": 12,
        "variation": 12,
        "chance": 0.15
    }
  ]
}
```
## Nation Banks
- Nation Banks are physical buildings that a nation builds that include a Blaze Banker with a minimum number of suns in at all times. (this may is subject to change).
- To register a bank it must be added to the [data/banking/banks.json](https://github.com/sleepy-evelyn/SnR-Computer-Guild/blob/main/data/banking/banks.json) file. This file includes the position of the blaze banker which cannot change.
- When trading posts are linked to banks by id they will provide better trade offers as long as a minimum number of suns are in it's Blaze Banker.
- **(optional)** Players can also opt to setup private banks. These will only be available to the Bank Owners Nation. For example if the owner of the Nations Bank is `Sleepy_Evelyn` only members of `GWPs` nation which is the `Woodland Racoon Federation` will be allowed to trade. Private banks aren't free and they till take funds out of the blaze banker on every new trade cycle.

> Don't include any of the `// comments` in your actual file. They're only included to explain what each key represents.

```json5
{
    // The unique id of the bank. Use this when linking to Trading Posts
    "centralia": {
        // The position of the blaze banker within the world
        "blazeBanker": [2582, 74, 2310],
        // Whether this bank is allowed to trade or not. If disabled all trades will be disabled on the next trade cycle
        "enabled": true,
        // (optional) The banks name & colour. Used for customizing what's displayed on Trading Post Monitors.
        "name": "Centralia Bank",
        "colour": "purple"
        // (optional) The owner of this nations bank. If a uuid is provided this is treated as a private bank and
        // only the members of this users nation are allowed to trade with this bank
        "ownerUuid": "c31a8cfa-ecd7-4ec2-8976-cb86c8c651e2"
    }
}
```

## Accessing log & warning files
- Each Trading Post Computer has a `transactions.log` file which includes all the trades that have occurred in the past week.
- To view this file simply type `edit transactions.log`. You can also type `transactions upload` which will provide a pastebin link for easier viewing which u can share
- Old backups of the transaction files will also be included with the timestamped date. For e.g. `transactions-2025-01-23.log`
- Warnings may be flagged on certain events such as a player reaching a trade limit on an item. These will be located in the `warnings.log` file. You can upload this file by typing `warnings upload`
