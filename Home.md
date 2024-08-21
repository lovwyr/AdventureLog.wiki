Welcome to the AdventureLog wiki!

### Maps

- https://osm-boundaries.com/map

Set ISOCODE from Tags
```
jq '.features |= map(.properties.ISOCODE = .properties.tags."ISO3166-2")' cz.json > cz_new.json
```