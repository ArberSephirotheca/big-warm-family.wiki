## Document Structure

### video
```javascript
{
"avid" : num,
"title" : "",
"author" : "",
"url" : "",
"keywords" : [],
"time" : $now(),
"replies" : []
}
```

### reply
```javascript
{
"name" : "",
"uid" : -1,
"comment" : comment,
}
```

### user
```javascript
{
"name" : "",
"uid" : -1,
"avatar" : "",
"space" : "",
"top_comments" : [],
"favorite_tags" : [],
"favorite_vup" : [],

}
```

### comment
```
"content" : "",
"time" : $now(),
"like" : 0,
```
