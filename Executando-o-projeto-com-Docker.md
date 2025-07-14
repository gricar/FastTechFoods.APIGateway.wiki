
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