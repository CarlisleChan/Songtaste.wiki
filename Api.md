Welcome to the Songtaste wiki!

- 最新：
`http://songtaste.com/api/android/rec_list.php?p=1&n=20&tmp=0&callback=dm.st.fmNew`
```
dm.st.fmNew({
	"code": 1,
	"n": 20,
	"data": [{
		"ID": "2080636",
		"Name": "",
		"Singer": "DJ John",
		"UserID": "3121845",
		"Click": "591416",
		"UpUName": "453825262",
		"UpUIcon": "http:\/\/image.songtaste.com\/images\/usericon\/s\/45\/3121845.jpg",
		"GradeNum": "2778",
		"FavNum": "201",
		"RateDT": "16\u79d2\u524d",
		"RateUID": "8352987",
		"RateUName": "\u7ea2\u989c\u9999\u513f \u3001",
		"DevType": "0"
	}]
});
```

- 热门：
`http://songtaste.com/api/android/hot_song.php?p=1&n=20&tmp=0&callback=dm.st.fmHot`
```
dm.st.fmHot({
	"total": 100,
	"n": 20,
	"code": 1,
	"data": [{
		"ID": "2994811",
		"UserID": "36692",
		"UserName": "Tomi_Enn",
		"UserIcon": "http:\/\/image.songtaste.com\/images\/usericon\/s\/92\/36692.jpg",
		"FavNum": "0",
		"GradeNum": "68",
		"Name": "\u9633\u5149\u4e0b\u8df3\u821e\u7684\u5b69\u5b50",
		"Singer": "Kent\u3000",
		"UpDT": "03-05"
	}]
});
```

- 标签：
`http://www.songtaste.com/api/android/tag_list.php?tmp=0&callback=dm.st.fmTag`
```
dm.st.fmTag({
	"code": 1,
	"total": 80,
	"data": [{
		"key": "\u041f\u0435\u0441\u043d\u044f",
		"istag": "1"
	}]
});
```

- 专辑：
`http://www.songtaste.com/api/android/hot_albums.php?tmp=0&callback=dm.st.fmAlbum`
```
dm.st.fmAlbum({
	"code": 1,
	"data": [{
		"album_id": "24887",
		"album_name": "\u300e\u6211\u4eec\u5531\u7740 \u5e74\u590d\u4e00\u5e74\u300f(\u6700\u7231\u7684\u82f1\u4f26)",
		"album_icon": "http:\/\/image.songtaste.com\/images\/abu\/album.gif"
	}]
});
```

- 个人收藏：
`http://www.songtaste.com/api/android/collection_song.php?uid=6973651&p=1&n=20&tmp=0.5308938110247254&callback=dm.st.getDetailBackUser&code=utf8`
```
dm.st.getDetailBackUser({
	"code": 1,
	"nextpage": 0,
	"collection_total": "0",
	"support_total": "0",
	"num": 0,
	"page": 1,
	"userinfo": {
		"code": 1,
		"data": {
			"uid": 6973651,
			"name": "\u72ec\u81ea\u5fc6\u76f8\u601d",
			"Duomiid": "10720576",
			"avatar_small": "http:\/\/image.songtaste.com\/images\/usericon\/s\/51\/6973651.jpg",
			"avatar_big": "http:\/\/image.songtaste.com\/images\/usericon\/l\/51\/6973651.jpg"
		}
	},
	"data": ""
});
```

- 歌曲：
`http://www.songtaste.com/api/android/songurl.php?songid=3131751&version=ST0.1.4.00_A1.6`
```
<req>
	<code>1</code>
	<singer_name>未知</singer_name>
	<song_name>2014中文精品女声连版</song_name>
	<url>http://m4.songtaste.com/201412200229/8ca14a074c3ed98a79f923d716419342/g/20141206/4/48/48f68b32a9395e14b9057721ab02e477.mp3?version=ST0.1.4.00_A1.6</url>
	<Mlength />
	<Msize />
	<Mbitrate />
	<iscollection>0</iscollection>
</req>
```

- 登陆：
`http://user.fe.duomi.com/userfe/`
```
<c>
	<r>5b5f6b7f</r>
	<t>1419014087</t>
	<srsh>
		<sc>OK</sc>
	</srsh>
</c>
```

- 注销：


- 个人信息：
`http://www.songtaste.com/api/android/isdmbind.php?id=10720576&format=xml`
```
<req>
	<code>1</code>
	<data>
		<uid>6973651</uid>
		<name>独自忆相思</name>
		<avatar_small>http://image.songtaste.com/images/usericon/s/default.gif</avatar_small>
		<avatar_big>http://image.songtaste.com/images/usericon/l/default.gif</avatar_big>
	</data>
</req>
```

- 收藏：
`http://www.songtaste.com/api/android/collection.php?uid=6973651&songid=3465278&format=xml`
```
<req>
	<code>1</code>
	<msg>收藏成功!</msg>
</req>
```

- 点赞：
`http://www.songtaste.com/api/android/support.php?uid=6973651&songid=3465278&format=xml`
```
<req>
	<code>1</code>
	<msg>操作成功!</msg>
</req>
```

