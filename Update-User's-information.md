## update user's information
### top comments
```sql
SELECT
        comment.content,
	comment.like,
	video.title,
	video.url
FROM
	comment,
	video
WHERE
	comment.uid = user.uid,
	comment.avid = video.uid
ORDER BY
	comment.like,
	DESC,
	Limit X;
```
### favorite tags
```sql
SELECT
	video.keywords,
	count(video.keywords)
FROM
	video,
	comment
WHERE
	comment.uid = user.uid,
	comment.avid = video.avid
GROUP BY
	video.keywords;
```
### favorite_vup
```sql
SELECT
	video.author,
	count(video.author)
FROM
	video,
	comment
WHERE
	comment.avid = video.avid
	comment.uid = input
GROUP BY
	video.author;
```
