Edit file: mobData.yml

[Entity list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)\
[Attribute list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html)

Sample:
```
entity_name:
  type: attribute_name
  max-value: double
```

entity_name - entity spigot name\
type - spigot attribute that it assigns after assumption\
max-value - maximum attribute value

Example:
```
chicken:
  type: GENERIC_MAX_HEALTH
  max-value: 100
```
When kill chicken, he drop soul with attribute max health with max value 100.