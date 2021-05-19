# api 명세서

1. Home 뷰에서 사용할 api
desc: 요청한 username의 커밋내역, 프로필이미지url 등을 반환
req: username: String // username이 존재하지 않을 수 있음. 
res: 네이밍, 타입, 구조는 바꾸셔도 됩니다. 
```json
{
	validation: String, // username이 실제 존재하는지에 따라 "VALID" , "INVALID" 
	username: String, // username 그대로 반환
	commitsRecord: [ 
		{
			count: Number
			date: String
			level: Number
		}, ...
	],
	profileImageUrl: String,
	commitStreak: Number
}
```

2. Social 뷰에서 사용할 api
desc: 여러 개의 username(나 + 친구들)을 배열로 전달하면 커밋내역을 반환
req: { username: [String...] } 
res:
```json
[
	{
		validation: String
		username: String
		commitsRecord: [
			{
				count: Number
				date: String
				level: Number
			}
		]
	}, ...	
]
```

3. Stats 뷰에서 사용할 api
desc: username 인자로 넘기면 Stats 데이터 반환
req: username: String
res:
```json
{
	validation: String, // username이 실제 존재하는지에 따라 "VALID" , "INVALID" 
	tier: String,  
	totalCommits: Number, 
	average: Number,
	maxCommitStreak: Number,
}
```

#코코아터치