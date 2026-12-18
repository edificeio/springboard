# About SpringBoard

Springboard is a boilerplate project to configure and run a education's portal based on Edifice Frameworks (generic springboard, `modname=springboard-edifice`).

* It's extensible with your own applications and widget
* It's customizable by ovverriding the theme, template, i18n file and others assets

# Usage

The build runs Gradle 4.5.1 in Docker (`opendigitaleducation/gradle:4.5.1`) through `build.sh` :

```
./build.sh init generateConf run   # first start
./build.sh stop run                # restart
```

Available commands : `clean`, `init`, `generateConf`, `integrationTest`, `run`, `runJenkins`, `stop`, `down`, `buildFront`, `archive`, `publish`.

# Main Properties

Values below are those of `conf.properties` (used by `generateConf`).

__General__

| Property | Value |
| -------- | ----- |
| mode      | dev |
| host      | http://localhost:8090 |
| httpProxy | true |

__Neo4J__

| Property | Value |
| -------- | ----- |
| neo4jUri | http://neo4j:7474 |

__MongoDB__

| Property | Value |
| -------- | ----- |
| dbName    | one_gridfs |
| mongoHost | mongo |
| mongoPort | 27017 |

__Postgres__ (optionnal. usefull for application that needs relationnal data storage)

| Property | Value |
| -------- | ----- |
| sqlUrl      | jdbc:postgresql://postgres:5432/ong?stringtype=unspecified |
| sqlUsername | web-education |
| sqlPassword | see `conf.properties` |

__Skin__ (to map skin with domain and define skin's theme)
    
| Property   | Value |
| ---------- | ----- |
| skins      | {"localhost:8090":"openent" , "192.168.99.100:8090":"openent"} |
| assetsPath | /srv/springboard |


