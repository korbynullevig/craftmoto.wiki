Here you can determinate the number of seats, their actions, utility, placement, and some cool things. It is a really big part for a fully custom vehicle, so be attentive, patient, and don't hesitate to try some things.

**IT IS ONLY WORKS ON HELMETS.**

* `<int>` Is a number, as 1, 10, 6487 . Don't put negative value if it isn't writed. X.0 isn't a int.
* `<double>` Is a decimal number, as 0.7 or 0.0 . Don't put negative value if it isn't writed. Int can be used too.
* `<char>` Is only one character, but it can be a number, letter or UTF-8 character.
* `<string>` some characters. On this config size, you may **NOT** use UTF-8 character.


This is an example in the Template.yml.
```yaml
seats:
  amount: 3 ## How many (in addition to the driver's seat).
  dummy_fallback: true ## Whether or not sitting in dummy seats will attempt to seat the player in a normal seat.
  offset: ## The offset in blocks from the centre of the drivers seat.
    seat1:
      x: 0
      y: -1.55
      z: -1.15
    seat2:
      x: -1.15
      y: -1.55
      z: 0
    seat3:
      x: -1.15
      y: -1.55
      z: -1.15
  steers: ## Which seats will be able to steer this vehicle.
    seat0: true
    seat1: true
    seat2: false
    seat3: false
  dummy: ## Dummy seats cannot be driven.
    seat3: true
  pickup_mobs: ## What seats will pickup nearby mobs.
    seat0: true
  pickup_players: ## What seats will pickup nearby players.
    seat0: true
    seat1: true
  ## What happens when the spacebar is pressed. Cooldown is in ticks.
  ## If cooldown is negative, player must release spacebar before action can happen again.
  ## If action is data, you must define a list of integers, 'cycle' for data to cycle through.
  ## If action is dock, undock or toggle_dock, you must specify a list of docking ports, 'ports', to affect.
  spacebar: ## Action can be any of fly, horn, shoot, data, inventory, vtol, sink, boost, dock, undock, toggle_dock.
    seat0:
      action: inventory
      cooldown: 5
    seat1:
      action: data
      cooldown: -1
      cycle:
      - 0
      - 1
      - 5
      - 3
    seat2:
      action: shoot
      cooldown: 5
    seat3:
      action: boost
      boost: 1.3 ## The boost multiplier.
      boost_duration: 6 ## The duration of the boost in ticks.
  control: ## What happens when control is pressed (when sprint is enabled). Similar to spacebar. Note that this will happen as long as the player continues to sprint.
    seat1:
      action: dock
      cooldown: 20
      ports:
      - port0
      - port2
  left: ## What happens when A is pressed. Similar to spacebar. Note that this will happen as long as A is held.
    seat1:
      action: data
      cooldown: 20
  right: ## What happens when D is pressed. Similar to spacebar. Note that this will happen as long as D is held.
    seat1:
      action: data
      cooldown: 20
  gun: ## Hooks into CrackShot.
    seat1:
      gun: Deagle ## The name of the CrackShot weapon.
      click: left ## How to shoot this gun. Can be left or right.
      sneak: true ## Whether or not to shoot this gun as if the player is sneaking.
      infinite_ammo: true ## Whether or not this gun has infinite ammo. If false, uses ammo from the player/vehicle inventory.
  clamp: ## Limit the ability of a passenger to turn in their seat. Only works if the passenger cannot steer the vehicle from this seat. Must be > 0 if you wish to use this.
    seat1:
      yaw:
        left: 0
        right: 0
      pitch:
        up: 0
        down: 0
  inventory: ## Per-seat inventories. Size must be a multiple of 9. Delete to remove the inventory. Only accessible if the spacebar action for the given seat is inventory.
    seat0:
      size: 9
      title: Craftmoto Inventory
  underwater:
    allowed:
      seat0: false ## Whether or not this seat can be ridden while submerged.
    breathing:
      seat0: false ## Whether or not players will be able to breathe while underwater in this seat.
    night_vision:
      seat0: false ## Whether or not players will get night vision as long as they're underwater in this seat.
```

**BASIC CONFIGS**

```yaml
  amount: <int>
  dummy_fallback: <true/false>
  offset:
    seat<int>:
      x: <double>
      y: <double>
      z: <double>
    seat<int+1>:
      etc...
```
* `amount: <int>` The number of seats (not including the seat0).
* `dummy_fallback: <true/false>` Permise to players who try to sit in a dummy seat will be automatically sit on the first seat avaiable.
Repeat all of this for each seat, each time you see seat<int>. If the module is optional, you can ignore it.
* `seat<int>:` Must be replaced by the number of the seat. Reference is the center, alias seat0 (you can't modify seat0 coords, so don't put it here)
* `x: <double>` Coordinate of the X axis (in front of if positive, behind if negative) in blocks. 
* `y: <double>` Coordinate of the Y axis (in higher if positive, under if negative). 
* `z: <double>` Coordinate of the Z axis (at right if positive, left if negative). 

**SET UP STEERING SEATS**

```yaml
  steers:
    seat<int>: <true/false>
    seat<int+1>: <true/false>
    etc...
```
* `seat<int>: <true/false>` whether or not if this seat can drive or not. seats which not steerable can be ignored here.

**SET UP DUMMY SEATS (Optional)**

```yaml
  dummy:
    seat<int>: <true/false>
    seat<int+1>: <true/false>
    etc...
```

* `seat<int>: <true/false>` whether or not if player can sit here. seats which not dummy can be ignored here. Dummy Seats with `dummy_fallback: true` can be useful to permise a player to enter a vehicle easier.


**SET UP PICKUP-MOBS (Optional)**

```yaml
  pickup_mobs:
    seat<int>: <true/false>
    seat<int+1>: <true/false>
```

* `seat<int>: <true/false>` whether or not if mobs will be sit on the seat if they are near of one seat. seats which not pickup_mobs can be ignored here. Can transport any mob.

**SET UP PICKUP-PLAYERS (Optional)**

```yaml
  pickup_players:
    seat<int>: <true/false>
    seat<int+1>: <true/false>
```

* `seat<int>: <true/false>` whether or not if a player will be sit on the seat if they are near of one seat. seats which not pickup_players can be ignored here.


**You have finished the basic seat config. BUT ! You can continue this page for special things for seats.**

**SET UP ACTIONS**

* You can use 
* If you want to put spacebar and control on the vehicle, just do what you want with spacebar, and do the same with control (with other actions and seats, obviously).

```yaml
  <string>:
    seat<int>:
      action: <string>
      cooldown: <int>
    seat<int+1>:
      etc...
```

* `<string>:` Put the keyboard you want with `spacebar` , `control` , `left` or `right`. If your vehicle needs one of these keyboard to be drive (as WASD), you may not put the used keyboard as Action on the drivers seats. No problem for passengers. If a player have custom controls, no worries.
* `seat<int>:` As usual, put only seats you want to be used for this keyboard and action. Dummy seats and not writen seats are ignored.
*  `action: <string>` Put the action the seat may do with the control.  You can put `horn`, `fly`, `shoot`, `data`, `vtol`, `sink`, `boost`, `dock`, `undock`and `toggle_dock`.
* `cooldown: <int>` Put the delay in ticks (20 ticks x second). Put 0 for no delay, put -1 to make the action only once per pressing the keyboard.





