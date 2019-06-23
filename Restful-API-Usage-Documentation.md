
POST /timeslot  

create timeslot for volunteer and dog

---

**parameters**:


```
time=2019-06-22-SAT-M			

// M->morning ; A->afternoon; E->evening
        
dogid=?

volunteerid=?
```

**sample**

http://localhost:8080/timeslot?time=2019-06-23-SAT-M&volunteerid=voln10

**return**:

    {
        “status”: 200
    }


GET		/timeslot	

search timeslot for dog and volinteer

---


**parameters**:


```
time=?

volunteerid=? (optional)

dogid=? (optional)

//volunteerid and dogid cannot be empty at the same time
```

**sample**

http://localhost:8080/timeslot?time=2019-06-23-SAT-M&volunteerid=voln10

**return**:

```
{
    "status": "200",
    "data": [
        {
            "id": "dog1",
            "name": "dogname1",
            "rating": "10",
            "img": "img1"
        }
    ]
}

```

**sample**

http://localhost:8080/timeslot?time=2019-06-23-SAT-M&dogid=dog2

**return**:

```
{
    "status": "200",
    "data": [
        {
            "id": "voln1",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        },
        {
            "id": "voln4",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        },
        {
            "id": "voln1",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        }
    ]
}
```


POST 	/likeDog    

create mapping from volunteer to dog

---

**Parameters**:

```
dogid=?
volunteerid=?
```

**sample**

http://localhost:8080/timeslot?dogid=dog2&volunteerid=voln1

**return**:

```
{
“status”: 200
}
```

POST 	/likeVoln    

create mapping from dog to volunteer

---

**Parameters**:

```
dogid=?
volunteerid=?
```

**sample**

http://localhost:8080/timeslot?dogid=dog2&volunteerid=voln1

**return**:

```
{
“status”: 200
}
```

GET /like   

get mapping of dog or volunteer in like

**Parameters**:

```
dogid=?
volunteerid=?
```

**sample**

http://localhost:8080/like?dogid=dog2

**return**

```
{
    "status": "200",
    "data": [
        {
            "id": "voln1",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        },
        {
            "id": "voln4",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        }
    ]
}

```

http://localhost:8080/like?volunteerid=voln2

**return**

```
{
    "status": "200",
    "data": [
        {
            "id": "voln2",
            "name": "volnname1",
            "rating": "8",
            "img": "img"
        }
    ]
}
```


POST	/dog	

create profile for dog


---

**body**:

```

	{
		"id"="dog2",
		"name”="dododo",
		"rating"=9,
		"img"="img"
	}

```

**return**:

```
{
    "status":200
}
```

POST	/volunteer	 

create profile for volunteer

---

**body**:

```

	{
		"id"="voln2",
		"name"="vovovo",
		"rating"=9,
		"img"="img"
	}

```

**return**:

```
{
    "status":200
}
```
		