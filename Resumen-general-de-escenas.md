# Entity
Cualquier objeto con el que se pueda interactuar en el juego.

## Nodos
* Sprite
* Hitbox

# Hittable
Hereda de Entity. Representa cualquier objeto que puede ser dañado.

## Funciones miembro
* give_invincibility_time(seconds)
* hit(damage_points)

## Variables
* invincibility 
* damage_resistance

# Shoot 
Hereda de entity. Base de los disparos: balas y laseres. 

## Variables
* damage 