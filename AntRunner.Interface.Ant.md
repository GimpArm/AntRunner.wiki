## `Ant`

Base class for every ant, inherit from this class to create an ant.
```csharp
public abstract class AntRunner.Interface.Ant

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `AntAction` | Action | Action which will be performed for the end of the current tick cycle. Will be set to Wait after being read. | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Stream` | Flag | Overridable Stream to return binary data for use by BitmapFrame.Create() of the ant's Flag. | 
| `String` | FlagResource | Overridable string to return the name of an embedded resource for use the ant's Flag | 
| `String` | Name | Readonly property for the name of the ant. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Initialize(`Int32` mapWidth, `Int32` mapHeight, `ItemColor` antColor, `Int32` startX, `Int32` startY) | Initialize method called once before the start of each game. | 
| `void` | Tick(`GameState` state) | Method called to begin processing for each turn. | 


## `AntAction`

Enum of available actions an ant can make per tick.
```csharp
public enum AntRunner.Interface.AntAction
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Wait | Ant does nothing. | 
| `1` | MoveRight | Ant attempts to move one space to the right. | 
| `2` | MoveDown | Ant attempts to move one space below. | 
| `3` | MoveLeft | Ant attempts to move one space to the left. | 
| `4` | MoveUp | Ant attempts to move one space above. | 
| `5` | EchoRight | Ant performs an echo to the right. The response will come in the GameState of the next Tick() call.  See `AntRunner.Interface.EchoResponse` | 
| `6` | EchoDown | Ant performs an echo below. The response will come in the GameState of the next Tick() call.  See `AntRunner.Interface.EchoResponse` | 
| `7` | EchoLeft | Ant performs an echo to the left. The response will come in the GameState of the next Tick() call.  See `AntRunner.Interface.EchoResponse` | 
| `8` | EchoUp | Ant performs an echo above. The response will come in the GameState of the next Tick() call.  See `AntRunner.Interface.EchoResponse` | 
| `9` | ShieldOn | Ant turns on its shield if it has any.  For every 4 ticks the shield is on, it will lose 1 point. | 
| `10` | ShieldOff | Ant turns off its shield. | 
| `11` | DropBomb | Ant drops a bomb at the current position if it has any. | 
| `12` | ShootRight | Ant shoot its laser in a straight line to the right. | 
| `13` | ShootDown | Ant shoot its laser in a straight line below. | 
| `14` | ShootLeft | Ant shoot its laser in a straight line to the left. | 
| `15` | ShootUp | Ant shoot its laser in a straight line above. | 


## `DamageValues`

Static class of constant values used when assigning damage to an ant.
```csharp
public static class AntRunner.Interface.DamageValues

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Bomb | Damage applied when an ant steps on a bomb. | 
| `Int32` | Collision | Damage applied when an ant runs into an object. | 
| `Int32` | Impact | Damage applied when an ant is run into or rammed by another ant. | 
| `Int32` | Shot | Damage applied when an ant is shot with a laser. | 


## `EchoResponse`

Response item when an Echo action is made.
```csharp
public class AntRunner.Interface.EchoResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Distance | How many squares away is the item. | 
| `Item` | Item | What item is there. | 


## `GameEvent`

Enum flags of possible events that can occur as a result of all ants' GameAction. Multiple events may occur at once.
```csharp
public enum AntRunner.Interface.GameEvent
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Nothing | Nothing has occurred. | 
| `1` | CollisionDamage | Ant ran into an object when it attempted to move and incurred damage.  The move was unsuccessful and the ant remains at its current location.  See `AntRunner.Interface.DamageValues.Collision` | 
| `2` | ImpactDamageRight | Another ant ran into or rammed the ant from the right and incurred damage.  See `AntRunner.Interface.DamageValues.Impact` | 
| `4` | ImpactDamageDown | Another ant ran into or rammed the ant from below and incurred damage.  See `AntRunner.Interface.DamageValues.Impact` | 
| `8` | ImpactDamageLeft | Another ant ran into or rammed the ant from the left and incurred damage.  See `AntRunner.Interface.DamageValues.Impact` | 
| `16` | ImpactDamageUp | Another ant ran into or rammed the ant from above and incurred damage.  See `AntRunner.Interface.DamageValues.Impact` | 
| `32` | ShotDamageRight | Ant was shot by a laser and incurred damage from the right.  See `AntRunner.Interface.DamageValues.Shot` | 
| `64` | ShotDamageDown | Ant was shot by a laser and incurred damage from below.  See `AntRunner.Interface.DamageValues.Shot` | 
| `128` | ShotDamageLeft | Ant was shot by a laser and incurred damage from the left.  See `AntRunner.Interface.DamageValues.Shot` | 
| `256` | ShotDamageUp | Ant was shot by a laser and incurred damage from above.  See `AntRunner.Interface.DamageValues.Shot` | 
| `512` | BombDamage | Ant walked over a bomb and incurred damage.  See `AntRunner.Interface.DamageValues.Bomb` | 
| `1024` | PickUpBomb | Ant picked up a Bomb Power-up.  See `AntRunner.Interface.ItemBonusValues.Bomb` | 
| `2048` | PickUpShield | Ant picked up a Shield Power-up.  See `AntRunner.Interface.ItemBonusValues.Shield` | 
| `4096` | PickUpHealth | Ant picked up a Health Power-up.  See `AntRunner.Interface.ItemBonusValues.Health` | 
| `8192` | PickUpFlag | Ant picked up the Flag. Run to the correct color home! | 
| `16384` | Dead | Ant has died and will no longer be getting Tick() calls. | 
| `32768` | GameOver | The game is over, either an ant successfully retrieved the flag or all ants have died. | 


## `GameState`

```csharp
public struct AntRunner.Interface.GameState

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ItemColor` | AntWithFlag | If an ant has the flag, this is the color of that ant. If no ants have the flag then this value is ItemColor.None. | 
| `GameEvent` | Event | Flag enum of which events occurred due to the previous Tick() GameAction. | 
| `Int32` | FlagX | If an ant has the flag, this is their current X position on the map. If no ants have the flag then this value is -1. | 
| `Int32` | FlagY | If an ant has the flag, this is their current Y position on the map. If no ants have the flag then this value is -1. | 
| `Boolean` | HasFlag | Boolean value if an ant has the flag. | 
| `EchoResponse` | Response | Echo response of the previous Tick GameAction. If previous Tick was not an echo action then this is null.  See `AntRunner.Interface.AntAction.EchoRight`<seealso cref="F:AntRunner.Interface.AntAction.EchoLeft" /><seealso cref="F:AntRunner.Interface.AntAction.EchoUp" /><seealso cref="F:AntRunner.Interface.AntAction.EchoDown" /> | 
| `Int64` | TickNumber | Long value of the tick turn, starts with 0 and each Tick() call is increased by 1.  See `AntRunner.Interface.Ant.Tick(AntRunner.Interface.GameState)` | 


## `Item`

Enum of possible items on a map position.
```csharp
public enum AntRunner.Interface.Item
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Empty | Nothing at all, aka empty. | 
| `1` | SteelWall | Unbreakable steel wall. | 
| `2` | BrickWall | Brick wall which may be destroyed with a laser shot. | 
| `4` | Bomb | Bomb that will damage the ant if stepped on. Can be shot with the laser to destroy  See `AntRunner.Interface.DamageValues.Bomb` | 
| `8` | PowerUpBomb | Bomb Power-up, adds bombs to the ant's inventory.  See `AntRunner.Interface.ItemBonusValues.Bomb` | 
| `16` | PowerUpHealth | Health Power-up, adds more health level to the ant, maximum 100.  See `AntRunner.Interface.ItemBonusValues.Health` | 
| `32` | PowerUpShield | Shield Power-up, adds more shield level to the ant, maximum 100.  See `AntRunner.Interface.ItemBonusValues.Shield` | 
| `64` | RedAnt | The red ant. | 
| `128` | BlueAnt | The blue ant. | 
| `256` | GreenAnt | The green ant. | 
| `512` | OrangeAnt | The orange ant. | 
| `1024` | PinkAnt | The pink ant. | 
| `2048` | YellowAnt | The yellow ant. | 
| `4096` | GrayAnt | The gray ant. | 
| `8192` | WhiteAnt | The white ant. | 
| `16384` | RedHome | The home for the red ant. | 
| `32768` | BlueHome | The home for the blue ant. | 
| `65536` | GreenHome | The home for the green ant. | 
| `131072` | OrangeHome | The home for the orange ant. | 
| `262144` | PinkHome | The home for the pink ant. | 
| `524288` | YellowHome | The home for the yellow ant. | 
| `1048576` | GrayHome | The home for the gray ant. | 
| `2097152` | WhiteHome | The home for the white ant. | 
| `4194304` | Flag | The flag, pick this up and bring it to the correct color home. | 


## `ItemBonusValues`

Static class of constant values used when assigning power-ups to an ant.
```csharp
public static class AntRunner.Interface.ItemBonusValues

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Bomb | Amount of bombs added to an ant's inventory when a bomb power-up is acquired.  See `AntRunner.Interface.Item.PowerUpBomb` | 
| `Int32` | Health | Amount of health that is restored when a health power-up is acquired.  See `AntRunner.Interface.Item.PowerUpHealth` | 
| `Int32` | Shield | Amount of shield that is restored when a shield power-up is acquired.  See `AntRunner.Interface.Item.PowerUpShield` | 


## `ItemColor`

Enum of the available ant and home colors.
```csharp
public enum AntRunner.Interface.ItemColor
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | No color at all. | 
| `1` | Red | Color for the RedAnt and RedHome | 
| `2` | Blue | Color for the BlueAnt and BlueHome | 
| `3` | Green | Color for the GreenAnt and GreenHome | 
| `4` | Orange | Color for the OrangeAnt and OrangeHome | 
| `5` | Pink | Color for the PinkAnt and PinkHome | 
| `6` | Yellow | Color for the YellowAnt and YellowHome | 
| `7` | Gray | Color for the GrayAnt and GrayHome | 
| `8` | White | Color for the WhiteAnt and WhiteHome | 


