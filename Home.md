# SpecStore

**SpecStore** is the part of the **SpecBoard** application. It is capable to store [Cucumber](https://cucumber.io) the test run reports and makes easier to follow the results of the status of the scenarios.

## Architecture
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
