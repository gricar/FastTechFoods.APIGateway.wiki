### Observabilidade
```
docker run --name fasttechfoods-prometheus `
           --network fasttechfoods-network `
           -p 9090:9090 `
           -d `
           prom/prometheus:latest
```


### Build

```
docker build -t gricardo10/fasttechfoods/api-gateway .
```

### Run
```
docker run --name fasttechfoods-api-gateway `
           --network fasttechfoods-network `
           -p 6000:8080 `
           -d `
           gricardo10/fasttechfoods/api-gateway
```