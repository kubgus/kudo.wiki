Welcome to the KudoEngine wiki!

# Documentation
Everything you need to know to make games with KudoEngine!

## Object Separation
Objects in KudoEngine are divided into three categories:
* `Objects`
* `Extenders`
* `Miscellaneous`

These object types represent a hierarchy of items.
  
<img src="https://i.imgur.com/MZdTDyj.png" alt="Object Hierarchy Tree" width="750" />
<br/><br/>

`Miscellaneous` objects enable functions within the game. They do not directly affect things that happen on screen.  
`Objects` on the other hand directly affect what happens on screen. `Extenders` expand the behavior of `Objects` and other `Extenders`.  
<br/>

`Miscellaneous` **Examples:**
* Vector
* Log

`Object` **Examples:**
* Shape2D
* Sprite2D
* Camera

`Extender` **Examples:**
* BoxCollider2D
* Physics2D

## Objects

### Shape2D
`Shape2D` is a *rendered colored textureless* `Object`.  
It is the most basic building block of any game made in Kudo.  
