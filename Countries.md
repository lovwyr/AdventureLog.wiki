### CZ

```
area["boundary"="administrative"][admin_level=2]["name:en"=Czechia] ->.boundaryarea;
rel(area.boundaryarea)[boundary=administrative][admin_level~"6"];
out geom;
```

### SK

```
area["boundary"="administrative"][admin_level=2]["name:en"=Slovakia] ->.boundaryarea;
rel(area.boundaryarea)[boundary=administrative][admin_level~"6"];
out geom;
```