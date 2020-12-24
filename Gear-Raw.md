# Raw Equipment

## Melee Weapons
```
==	==	Blade	==	==
Dagger	: Close : 3(♠) : Throw - Quick
Sh.Swd	: Mixed : 3(3) :
St.Swd	: Melee : 4(3) : 2H5|3
Rapier	: Melee : 4(♦) : Pierc - Def+1
Scmtar	: Melee : ♠(3) : Bleed
Katana	: Melee : 3(4) : 2H4|4 - Bleed
Gr.Swd	: Great : 6(♣) : Massv - Sweep

==	==	Axe 	==	==
Hatcht	: Mixed : 3(2) : Throw
WoodAx	: Melee : 3(♣) : 2H4|♣ - Siege
Warpik	: Melee : 2(5) : Pierc - Siege
BatlAx	: Melee : 4(♣) : Bleed - Pierc
Gr.Axe	: Melee : 6(♣) : Massv - Crit:Break

==	==	Blunt	==	==
Tool  	: Close : 2(♣) : Throw - Stagr
Stick 	: Melee : 2(d) : Athle - Crit:Flury
Cudgel	: Melee : 2(♣) : Athle - Stagr
Mace 	: Melee : 4(♣) : Pierc - Crit:Stagr
Sledge	: Melee : 5(♣) : Siege - Crit:Break
Gr.Hmr	: Great : 6(♣) : Massv - Crit:Stun

==	==	Pole	==	==
Staff	: Great : 2(3) : Athle - Brawl
Spear	: Great : 4(3) : Thrw+
Halbrd	: Great : 4(♠) : Pierc - Bleed
Glaive	: Great : 4(♣) : Sweep - Bleed
Pike	: Great : 3(♣) : [Attack Adjacent Area]
```

``` yaml
Athle : Can use 'Athletics' instead of 'Fight'
Bleed : Deals +1 Damage if unmitigated by Shield, Armor, Resistance, etc
Brawl : Can Push or Knockdown (Brawl Attacks) at Melee Range using weapon
Break : Damage or Destroy a Shield, Armor, or held Weapon
Crit  : An additional effect occurs when rolling a '6' on the attack roll
Def+1 : Increases Defense by 1 while held
Flury : Attack an additional time; re-roll the highest die from your previous attack
Massv : Weapon is Huge, requires '4♣' or '4Endure' to hold
Pierc : Armor is less effective (each Armor blocks 1 less damage)
Quick : Draw into an empty hand for free on your turn
Siege : Additional damage to structures; ADV to destroy obstacles
Stagr : Target Staggers on Health loss, losing a ◇Minor Action
Stun  : Target is Stunned on Health loss, losing an ◆Action
Sweep : Hit any number of targets in the area with each attack; DISADV vs Cover
Throw : Weapon can be Thrown as a Ranged Attack using 'Aim' (Short Range)
Thrw+ : Weapon can be Thrown as a Ranged Attack using 'Aim' (Medium Range)
```

## Ranged Weapons
```
==	==	Range	==	==
Shr.Bow	: Short : 3(♠) : 
Hnt.Bow	: Medum : 4(♠) : Plnt1
Lng.Bow	: Long  : 5(♠) : Plnt2
CrosBow	: Medum : 3(3) : Load1 - Pierc
HvyCros	: Medum : 5(3) : Load2 - Pierc
Pistol	: Short : 3(d) : Load1 - Close
Musket	: Long  : 4(D) : Load2 - Plnt1
```
```yaml
Close : Weapon can be fired in Close Quarters; attack roll must beat target Defense
Plnt1 : User must 'Plant' with a ◇Minor Action before firing.
Plnt2 : User must 'Plant' with an ◆Action (or 2 ◇Minor Actions) before firing.
Load1 : User must 'Reload' with a ◇Minor Action between each shot
Load2 : User must 'Reload' with an ◆Action (or 2 ◇Minor Actions) between each shot
(d) : deal 1d6 damage on Crit
(D) : deal 2d6 damage on Crit
```

## Shields
```
==	==	Shield	==	==
Buckler	: Light : Sh 2 : Use:Def+2
SmallSh	: Light : Sh 3 :
RoundSh	: Medum : Sh 3 : Use:Cover
KnghtSh	: Medum : Sh 4 :
IrnWall	: Heavy : Sh 4 : Armr+
Pavise	: Heavy : Sh 6 : Plnt1 - Cover
```
## Armor
```
==	==	Armor	==	==
Enchnt	: Light : Ap 0 : Mana2
Travel	: Light : Ap 1 : 
Expert	: Light : Ap 1 : Exprt
Leathr	: Light : Ap 2 : 
Brigan	: Medum : Ap 2 : Reinf
Chain 	: Medum : Ap 3 : Reinf - Noisy
Scaled	: Medum : Ap 4 : Reinf - Slow
Scrap	: Heavy : Ap 5 : Noisy
Plated	: Heavy : Ap 3 : Brace
Titan 	: Heavy : Ap 5 : Brace - Arm+
```
```yaml
Reinf : 'Reinforced Armor'; regain all ⛊AP after being Injured
Brace : 'Braced Armor'; regain one ⛊AP after losing ✚Health

Arm+  : Each point of Armor blocks 1 additional damage
Mana2 : Gain +2 Mana while wearing, usable with any school
Exprt : ADV when performing tasks related to particular expertise

Noisy : DISADV on Stealth
Slow  : Can only take 1 ◇Move Action each round
```