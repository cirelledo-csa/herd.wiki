# Direct Connect

* you need to create a connection

here are the parameters

```
aws directconnect create-connection --generate-cli-skeleton
{
    "location": "",
    "bandwidth": "",
    "connectionName": "",
    "lagId": ""
}
```

* locations can be listed:

```
 aws directconnect describe-locations
{
    "locations": [
        {
            "locationCode": "EqSe2",
            "locationName": "Equinix SE2, Seattle, WA",
            "region": "us-west-2"
        },
        {
            "locationCode": "SNAP",
            "locationName": "Switch SUPERNAP 8, Las Vegas, NV",
            "region": "us-west-2"
        },
        {
            "locationCode": "ECPO1",
            "locationName": "EdgeConnex, Hillsboro, OR",
            "region": "us-west-2"
        },
        {
            "locationCode": "TPS19",
            "locationName": "TierPoint, Seattle, WA",
            "region": "us-west-2"
        },
        {
            "locationCode": "PEH51",
            "locationName": "Pittock Block, Portland, OR",
            "region": "us-west-2"
        },
        {
            "locationCode": "CSDE1",
            "locationName": "CoreSite DE1, Denver, CO",
            "region": "us-west-2"
        }
    ]
}
```

So specify one of these locations:

```
aws directconnect describe-locations | jq -r .locations[].locationCode
EqSe2
SNAP
ECPO1
TPS19
PEH51
CSDE1
```
