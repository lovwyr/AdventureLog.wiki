### CZ

```
area["boundary"="administrative"][admin_level=2]["name:en"=Czechia] ->.boundaryarea;
rel(area.boundaryarea)[boundary=administrative][admin_level~"6"];
out geom;
```

### SK
- https://osm-boundaries.com/l/08f9b397d3ede043e55aa44d92dbf7ab8a9751b9

```
area["boundary"="administrative"][admin_level=2]["name:en"=Slovakia] ->.boundaryarea;
rel(area.boundaryarea)[boundary=administrative][admin_level~"6"];
out geom;
```