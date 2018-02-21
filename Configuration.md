You can configure Hazelcast Node.js Client declaratively (Json) or programmatically (API).
* Programmatic configuration
* Declarative configuration (JSon file)

# Programmatic Configuration
Refer to Hazelcast documentation and Node.js Client API Docs for programmatic configuration.

# Declarative Configuration (JSON)
For declarative configuration, the Hazelcast client looks at the following places for the client configuration file.

1. Environment variable: The client first looks for environment variable `HAZELCAST_CLIENT_CONFIG`. If it exists, 
the client looks for configuration file in specified location.
2. Current working directory: If there is no environment variable set, client tries to load `hazelcast-client.json`
from current working directory.
3. Default configuration: If above methods fail, the client starts with default configuration.

A sample JSon config file is below:
```json
{
    "group": {
        "name": "hazel",
        "password": "cast"
    },
    "properties": {
        "hazelcast.client.heartbeat.timeout": 10000,
        "hazelcast.client.invocation.retry.pause.millis": 4000,
        "hazelcast.client.invocation.timeout.millis": 180000,
        "hazelcast.invalidation.reconciliation.interval.seconds": 50,
        "hazelcast.invalidation.max.tolerated.miss.count": 15,
        "hazelcast.invalidation.min.reconciliation.interval.seconds": 60
    },
    "network": {
        "clusterMembers": [
            "127.0.0.1:5701"
        ],
        "smartRouting": true,
        "connectionTimeout": 6000,
        "connectionAttemptPeriod": 4000,
        "connectionAttemptLimit": 3
    }
}

```

## Client Network
All network related configuration of Hazelcast Java Client is performed via the network element in the declarative
configuration file. Let's first give the an example for these `network` configuration. Then we will look at its properties.
```json
{
    "network": {
        "clusterMembers": [
            "127.0.0.9",
            "127.0.0.2:5702"
        ],
        "smartRouting": false,
        "connectionTimeout": 6000,
        "connectionAttemptPeriod": 4000,
        "connectionAttemptLimit": 3,
        "ssl": {
            "enabled": true,
            "factory": {
                "path": "path/to/file",
                "exportedName": "exportedName",
                "properties": {
                    "userDefinedProperty1": "userDefinedValue"
                }
            }
        }
    }
}
```

### Configuring address list
Address list is the initial list of cluster addresses to which the client will connect. The client uses this
list to find an alive member. Although it may be enough to give only one address of a member in the cluster
(since all members communicate with each other), it is recommended that you give the addresses for all the members.
```json
{
    "network": {
        "clusterMembers": [
            "127.0.0.9",
            "127.0.0.2:5702"
        ]
    }
}
```
If the port part is omitted, then 5701, 5702, and 5703 will be tried in random order.

Default address is 127.0.0.1.

### Setting smart routing
Smart routing defines whether the client mode is smart or unisocket. The following is an example configuration.
```json
{
    "network": {
        "smartRouting": true
    }
}
```
Default is smart routing mode.