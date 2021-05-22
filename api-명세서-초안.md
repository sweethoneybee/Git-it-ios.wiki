# api 명세서

1. Home 뷰에서 사용할 api  
desc: 요청한 username의 커밋내역, 프로필이미지url 등을 반환   
req: username: String // username이 존재하지 않을 수 있음.   
res: 네이밍, 타입, 구조는 바꾸셔도 됩니다.   
```json
{
	"validation": "VALID", // "VALID" or "INVALID" 
	"username": "sweethoneybee", // return requested username
	"commitsRecord": [ 
		{
			"count": 2,
			"date": "2021-02-12",
			"level": 1
		},
	],
	"profileImageUrl": "https://avatars.githubusercontent.com/u/25628769?v=4",
	"commitStreak": 213
}
```

2. Social 뷰에서 사용할 api  
desc: 여러 개의 username(나 + 친구들)을 배열로 전달하면 커밋내역을 반환  
req: { username: [String...] }   
res:  
```json
[
	{
		"validation": "VALID",
		"username": "sweethoneybee",
		"commitsRecord": [
			{
				"count": 3,
				"date": "2021-03-12",
				"level": 1
			},
		]
	},	
	{
		"validation": "VALID",
		"username": "parkyounbae",
		"commitsRecord": [
			{
				"count": 0,
				"date": "2021-03-12",
				"level": 0
			},
		]
	},
]
```

3. Stats 뷰에서 사용할 api  
desc: username 인자로 넘기면 Stats 데이터 반환  
req: username: String  
res:  
```json
{
	"validation": "VALID",
	"tier": "Sliver",  
	"totalCommits": 1023, 
	"average": 3,
	"maxCommitStreak": 256
}
```