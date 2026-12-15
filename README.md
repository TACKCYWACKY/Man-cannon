/scoreboard objectives add PullRod minecraft.used:minecraft.fishing_rod

/give @s minecraft:fishing_rod[minecraft:custom_name='"Pearl Cannon"']

/execute as @a[scores={PullRod=1..}] if items entity @s weapon.* minecraft:fishing_rod[minecraft:custom_name='"Pearl Cannon"'] run tag @s add RodCast

/execute as @a[tag=RodCast,scores={PullRod=1..}] at @s if entity @e[type=minecraft:fishing_bobber,distance=..32] run scoreboard players set @s PullRod 0

/execute as @a[tag=RodCast,scores={PullRod=1..}] unless entity @e[type=minecraft:fishing_bobber,distance=..32] at @s run summon minecraft:mannequin ~ ~ ~ {equipment:{head:{id:"minecraft:netherite_helmet",count:1,components:{"minecraft:enchantments":{"minecraft:protection":4,"minecraft:unbreaking":3,"minecraft:mending":1,"minecraft:respiration":3,"minecraft:aqua_affinity":1}}},chest:{id:"minecraft:netherite_chestplate",count:1,components:{"minecraft:enchantments":{"minecraft:protection":4,"minecraft:unbreaking":3,"minecraft:mending":1}}},legs:{id:"minecraft:netherite_leggings",count:1,components:{"minecraft:enchantments":{"minecraft:protection":4,"minecraft:unbreaking":3,"minecraft:mending":1,"minecraft:swift_sneak":3}}},feet:{id:"minecraft:netherite_boots",count:1,components:{"minecraft:enchantments":{"minecraft:protection":4,"minecraft:unbreaking":3,"minecraft:mending":1,"minecraft:feather_falling":4,"minecraft:depth_strider":3,"minecraft:soul_speed":3}}},mainhand:{id:"minecraft:totem_of_undying",count:1},offhand:{id:"minecraft:totem_of_undying",count:1}}}

/execute as @a[tag=RodCast,scores={PullRod=1..}] run scoreboard players set @s PullRod 0
