## Buff Api (Browser) URL Collection

Base url: `https://buff.163.com/api/market`

#### /market


#### /sell_order
Purpose: Gets sell listings for the specified item <br>
Query parameters: [_=](#_) [game=](#game) [goods_id=](#goods_id) [page_num=](#page_num) [sort_by=](#sort_by) [mode=](#mode) [allow_tradable_cooldown=](#allow_tradable_cooldown)

#### /buy_order
Purpose: Gets buy listings for the specified item <br>
Query parameters: [_=](#_) [game=](#game) [goods_id=](#goods_id) [page_num=](#page_num)

#### /bill_order
Purpose: Recent buy history
Query parameters: [_=](#_) [game=](#game) [goods_id=](#goods_id)

#### /steam_trade
Purpose: No clue. <br>
Query parameters: [_=](#_)

#### /steam_inventory
Purpose: Loads the steam inventory for the specified game. <br>
Query parameters: [_=](#_) [game=](#game) [force=](#force) [page_num=](#page_num) [page_size=](#page_size) [search=](#search) [state=](#state) [sort_by=](#sort_by)

#### /backpack
Purpose: Gets the backpack inventory for the specified game. <br>
Query parmeters: [_=](#_) [game=](#game) [page_num=](#page_num)

#### /goods
Purpose: Loads the specified goods. <br>
Query parameters: [_=](#_) [game=](#game) [page_num=](#page_num) [page_size=](#page_size) [search=](#search) 

## Buff Api (App) URL Collection

Base url: `https://buff.163.com/api/market`

#### /sell_order/gold_sticker
Purpose: Gets all weapons with golden stickers <br>
Query parameters: [_=](#_) [game=](#game) [page_num=](#page_num) [page_size=](#page_size) [tournament_name](#tournament_name) [min_gold_sticker_count](#min_gold_sticker_count)

#### /sell_order/katowice_14
Purpose: Get all weapons with Katowice 2014 stickers <br>
Query parameters:

#### /sell_order/low_paintwear
Purpose: Get all weapons with low float <br>
Query parameters:

#### /sell_order/sticker_combos
Purpose: Get all weapons with sticker combinations <br>
Query parameters:

#### /sell_order/doppler_gems
Purpose: Get all doppler gems <br>
Query parameters:

#### /sell_order/special_float
Purpose: Get all weapons with special float <br>
Query parameters:

#### /sell_order/price_drops
Purpose: Get price drops <br>
Query parameters:

***

## Buff Api URL Query parameters

##### _=
Type: number <br>
Optional: Yes <br>
Meaning: Probably the timestamp.

##### game=
Type: string <br>
Optional: No <br>
Allowed values: **csgo** or **dota2** or **rust** or **h1z1** or **tf2** or **pubg** or **pubg_recycle**

##### goods_id=
Type: number <br>
Optional: No
Meaning: The item id

##### force=
Type: number <br>
Optional: Yes <br>
Allowed values: **0** or **1**

##### page_num=
Type: number <br>
Optional: Yes <br>
Allowed values: 1 to x

##### page_size=
Type: number <br>
Optional: Yes <br>
Allowed values: 1 to x

##### search=
Type: string <br>
Optional: Yes <br>
Allowed values: any valid string

##### state=
Type: string <br>
Optional: Yes <br>
Allowed values: **all** or **tradeable** or **cansell**

##### sort_by=
Type: string <br>
Optional: Yes <br>
Allowed values: **time.desc** or **time.asc** or **price.desc** or **price.asc** or **paintwear.desc** or **paintwear.asc**

##### mode=
Type: ? <br>
Optional: ? <br>
Meaning: ? <br>

##### allow_tradable_cooldown=
Type: number <br>
Optional: No <br>
Meaning: Allows untradeable in results? <br>
