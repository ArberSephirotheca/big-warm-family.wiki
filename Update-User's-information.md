update user's information:
	update top comments by:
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
	update favorite tags:
                ```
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
	update favorite vup by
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
