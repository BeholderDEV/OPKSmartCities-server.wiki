# API basica do servidor

## Base
 `http://opksmartbusao.herokuapp.com/api/`

## Rotas
---
### Bus
#### Base : 
```
/buses
```
#### Get

```
/
/count
/{prop}/{value}
/{id}
```

#### Post
```
/
```

#### Put

```
/{id}
/updateWaypoint/{chassi}
/addPassenger/{chassi}
/removePassenger/{chassi}
/addPassenger/{chassi}/{number}
/removePassenger/{chassi}/{number}
```

#### Delete
```
/{id}
```
---
### History

#### base: 
```
/history
```

#### Get

```/
/byTrack
/{id}
/{prop}/{value}
```
#### Post
```
/
```

#### Put

```
/{id}
```

#### Delete

```
/{id}
```
---
### Track

#### base: 
```
/tracks
```

#### Get

```
/
/count
/{prop}/{value}
/{id}
```

#### Post

```
/
```

#### Put

```
/{id}
```

#### Delete

```
/{id}
```
---
### User

#### base: 
```
/users
```

#### Get

```
/
/count
/{prop}/{value}
/{user}
```

#### Post

```
/
```

#### Put

```
/{id}
```

#### Delete

```
/{id}
```

***
