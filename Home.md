# DNS (Drone Navigation Service)
DNS helps drones to locate databank to upload data gathered from a sector of a galaxy.

## Requirements for DNS
- each observed sector of the galaxy has unique numeric SectorID assigned to it
- each sector will have at least one DNS deployed
- each sector has different number of drones deployed at any given moment
- it’s future, but not that far, so drones will still use JSON REST API

### DNS constraints 
- SectorID is constant (it won’t change during runtime)
- DNS request example:

```bash
{
// x, y, z are coords, vel is velocity
// (values sent as strings, but must be treated as floating point number)
"x": "123.12",
"y": "456.56",
"z": "789.89",
"vel": "20.0",
}
```
### Complex math needed to serve a response:
```bash
loc = x*SectorID + y*SectorID + z*SectorID + vel
```
### DNS response example:
```bash
{
"loc": 1389.57,
}
```

# Install
### Run in a docker container 
```bash
docker build -t dns-ep .
docker run -it --publish 6080:8080 --name dnsApp --rm dns-ep
```
### Run in local
```bash 
. install.sh
```

# Usage
```bash
URL: http://localhost:8080/getLoc

POST Method 
Input JSON
Example: {"x":"123.12","y":"456.56","z":"789.89","vel":"20.0"}
```

# North Star 
- Add monitoring using Prometheus and Grafana
- DNS serving multiple sectors at once
- Identification of HTTP client and serve as per their requirements
- Provide backword compatibility when upgrading logic

# License
MIT License



