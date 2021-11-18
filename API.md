[[Rest API]](https://glen15.notion.site/Final-Project-API-99da21102a2f4099bdcc356298c14eb6)
<br />
## Auth
<details> 
<summary>회원정보조회</summary>

```javascript
METHOD: GET
endpoint/auth/me

 - Headers 
{
	Authorization : token
}
 - RES
status : 200
{
	userId: int,
        nickname: string,
        img: string,
        type: string
}

status : 403
{
	message : "권한이 없습니다"
}
```
</details>

<details> 
<summary>마이페이지 조회</summary>

```javascript
METHOD: GET
endpoint/auth/:userId

 - Headers 
{
	Authorization : token
}
 - RES
status : 200
{
	profileData {
                      userId: int,
                      nickname: string,
                      img: string
                     },
	userData {
                   userId: int,
                   nickname: string,
                   img: string
                  }
}

status : 403
{
	message : "권한이 없습니다"
}
status : 400
{
	message : "잘못된 요청입니다"
}
```
</details>

<details> 
<summary>회원가입 요청</summary>

```javascript
METHOD: POST
endpoint/auth/

 - REQ
{
	email: string,
	nickname: string,
	password: string,
	type: string,
	img: string
}

 - RES
status : 201
{
	userId: int
}

status : 400
{
	message : "회원가입 실패"
}
```
</details>

<details> 
<summary>소셜 회원가입 요청</summary>

```javascript
METHOD: POST
endpoint/auth/social

 - REQ
{
	type: string
	id: int
	nickname: string,
}

 - RES
status : 201
{
	token,
	userdata: {userId: int, nickname: string, img: string, type: string}
}

status : 400
{
	message : "회원가입 실패"
}
```
</details>

<details> 
<summary>이메일 고유성 확인</summary>

```javascript
METHOD: POST
endpoint/auth/email

 - REQ
{
	email: string
}

 - RES
status : 200
{
	message : "사용 가능한 이메일입니다"
}

status : 409
{
	message: "이미 존재하는 이메일입니다"
}
```
</details>

<details>
<summary>닉네임 고유성 확인</summary>

```javascript
METHOD: POST
endpoint/auth/nickname

 - REQ
{
	nickname: string
}

 - RES
status : 200
{
	message : "사용 가능한 닉네임입니다"
}

status : 409
{
	message: "이미 존재하는 닉네임입니다"
}
```
</details>

<details>
<summary>비밀번호 검증</summary>

```javascript
METHOD: POST
endpoint/auth/password

 - Headers 
{
	Authorization : token
}

 - REQ
{
	password: string
}

 - RES
status : 200
{
	userId: int
}

- 토큰X or 비밀번호 불일치
status : 403
{
	message: "권한이 없습니다"
}
status : 400
{
	message: "비밀번호가 일치하지 않습니다"
}
```
</details>

<details>
<summary>웹 로그인</summary>

```javascript
METHOD: POST
endpoint/auth/login

 - REQ
{
	email: string,
	password: string
}

 - RES
status : 200
{
	token,
	userdata: {userId: int, email: string, nickname: string, img: string}
}

status : 400
{
	message: "이메일이나 비밀번호가 틀립니다"
}
```
</details>

<details>
<summary>카카오 로그인</summary>

```javascript
METHOD: GET
endpoint/auth/kakao

 - Headers 
{
	Authorization : token
}

 - RES
status : 200
{
	token,
	userdata: {nickname: string, img: string}
}

status : 400
{
	message: "잘못된 요청입니다"
}
```
</details>

<details>
<summary>회원정보 수정</summary>

```javascript
METHOD: PUT
endpoint/auth/

 - Headers 
{
	Authorization : token
}

 - REQ
{
	nickname: string or null,
	password: string or null
}

 - RES
status : 200
{
	token,
	userdata: {email: string, nickname: string, img: string}
}

status : 400
{
	message: "회원정보 수정 실패"
}
```
</details>

<details>
<summary>프로필 사진 수정</summary>

```javascript
endpoint/auth/img

 - Headers 
{
	Authorization : token
}

 - REQ
{
	img: string
}

 - RES
status : 200
{
	token,
	userdata: {userId: int, email: string, nickname: string, img: string}
}

status : 400
{
	message: "회원정보 수정 실패"
}
status : 403
{
	message: "권한이 없습니다"
}
```
</details>

<details>
<summary>회원탈퇴</summary>

```javascript
METHOD: DELETE
endpoint/auth/

 - Headers 
{
	Authorization : token
}

 - RES
status : 204

status : 403
{
	message: "권한이 없습니다"
}
```
</details>

<br />

## Doc

<details> 
<summary>조건부 포스트 검색</summary>

```javascript
METHOD: GET
endpoint/doc?type=(all/trade/match/tounarment)&event=(all/종목이름)&title=(all/글제목)
endpoint/doc?type=(all/trade/match/tounarment)&event=(all/종목이름)&place=(all/장소이름)

 - RES
status : 200 
{ 
	data: [
			{
				id: int,
				userId: int,
				type: string,
				status: string,
				event: string,
				title: string,
				text: string,
				(price: int),
				place: string,
				createdAt: date,
				updatedAt: date,
				like: int,
				img: [string, ...]
			}
			...
	]
}

status : 404
{
	message: "해당 포스트가 없습니다"
}
```
</details>

<details> 
<summary>작성자로 검색</summary>

```javascript
METHOD: GET
endpoint/doc?hostId=userId

 - RES
status : 200 
{ 
	data: [
			{
				id: int,
				userId: int,
				type: string,
				status: string,
				event: string,
				title: string,
				text: string,
				(price: int),
				place: string,
				createdAt: date,
				updatedAt: date,
				like: int,
				img: [string, ...]
			}
			...
	]
}
status : 404
{
	message: "해당 포스트가 없습니다"
}
```
</details>

<details> 
<summary>참가자로 검색</summary>

```javascript
METHOD: GET
endpoint/doc?guestId=userId

 - RES
status : 200 
{ 
	data: [
			{
				id: int,
				userId: int,
				type: string,
				status: string,
				event: string,
				title: string,
				text: string,
				(price: int),
				place: string,
				createdAt: date,
				updatedAt: date,
				like: int,
				img: [string, ...]
			}
			...
	]
}

status : 404
{
	message: "해당 포스트가 없습니다"
}
```
</details>

<details> 
<summary>포스트 조회</summary>

```javascript
METHOD: GET
endpoint/doc/:docId

 - Headers 
{
	Authorization : token
}

 - RES

[거래 포스트]
status : 200 
{ 
	data: 
			{
			  userData:{userId: int, nickname: string, img: string},
			  type: string,
                          status: string,
		          title: string,
			  event: string,
             		  place: string,
		          price: int,
		          text: string,
			  img: [string, string, string]
			  like: boolean
			},
}

[매치&대회 포스트]
--대기
status : 200 
{ 
	data: 
			{
			  userData:{userId: int, nickname: string, img: string},
			  type: string,
                          status: string,
			  title: string,
		          event: string,
			  place: string,
		          text: string,
			  img: [string, string, string]
			  like: boolean
			},
}
--진행/완료
status : 200 
{ 
	data: 
			{
			  userData:{userId: int, nickname: string, img: string},
			  docId: int
			  type: string,
                          status: string,
			  title: string,
			  event: string,
			  place: string,
			  text: string,
			  img: [string, string, string]
			  like: boolean
			  player: [string, string ...]
                          // 토너먼트의 경우 board 데이터전송
		          board : [
				   {
				     id: int,
				     userId: int,
				     text: string,
				     img: string
			           },
			         ... ]
			},
}

status : 404
{
	message: "해당 포스트가 없습니다"
}
```
</details>

<details> 
<summary>포스트 생성</summary>

```javascript
METHOD: POST
endpoint/doc/

 - Headers 
{
	Authorization : token
}

 - REQ
{
  type: string,
  title: string,
  event: string,
  place: string,
  price: int,
  text: string,
  img: : [string, string, string]
}

 - RES
status : 201
{ 
	data: 
	      {
	        userData:{userId: int, nickname: string, img: string},
		docId: int,
		type: string,
                status: string,
		title: string,
	        event: string,
	        place: string,
		price: int
		text: string,
	        img: [string, string, string]
	        like: false
	     },
}

status : 400
{
	message: "잘못된 접근입니다"
}
```
</details>

<details> 
<summary>포스트 수정</summary>

```javascript
METHOD: PUT
endpoint/doc/:docId

 - Headers 
{
	Authorization : token
}

 - REQ
{
	type: string, //토너먼트,매치 인원확정버튼 시 필수
	stauts: string,
	title: string,
	status : string, //토너먼트,매치 인원확정버튼 시 필수
	event: string, //토너먼트,매치 인원확정버튼 시 필수
        place: string,
        price: int,
	text: string,
	img: : [string, string, string]
}

 - RES
status : 200 
{ 
	data: 
	      {
		userData:{userId: int, nickname: string, img: string},
		docId: int,
		type: string,
                status: string,
		title: string,
		event: string,
		price: int,
	        place: string,
		text: string,
		img: [string, string, string]
	        like: boolean
		//대기에서 진행으로 바뀌는 경우 아래 포함
		player: [string, string ...]
		board : [{id:int, userId: int, text: string}, {id:int, userId: int, text: string} ... ]
	},
}

status : 403
{
	message: "권한이 없습니다"
}
status : 400
{
	message: "잘못된 접근입니다"
}
```
</details>

<details> 
<summary>포스트 삭제</summary>

```javascript
METHOD: DELETE
endpoint/doc/:docId

 - Headers 
{
	Authorization : token
}

 - RES
status : 204 

status : 403
{
	message: "권한이 없습니다"
}
```
</details>

<br />

## Entry
<details> 
<summary>참가 신청</summary>

```javascript
METHOD: POST
endpoint/entry/:docId

 - Headers 
{
	Authorization : token
}

 - RES
status : 200 
{
	data : [
					{
						id: int, 
						status: string // 호스트, 대기, 확정
						docId : int,
						userId: int,
						createdAt: string,
						updatedAt: string,
						nickname: string,
						img: string,
						win: int,
						lose: int,
						point: int,
						rank: int
					}
					...
				 ] 
}

status : 400
{
	message: "이미 신청한 사용자입니다"
}
status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message: "해당 사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>참가자 확인</summary>

```javascript
METHOD: GET
endpoint/entry/:docId

 - Headers 
{
	Authorization : token
}

 - RES
status : 200 
{
	doctype: string // match, tournament
	docevent: string //badminton, tennis, squash, pingpong
	data : [
					{
						id: int, 
						status: string // 호스트, 대기, 확정
						docId : int,
						userId: int,
						createdAt: string,
						updatedAt: string,
						nickname: string,
						img: string,
						win: int,
						lose: int,
						point: int,
						rank: int
					}
					...
				 ] 
}

status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message: "해당 사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>참가자 상태 변경</summary>

```javascript
METHOD: PUT
endpoint/entry/:docId

 - Headers 
{
	Authorization : token
}

 - REQ
{
	userId : int
}

 - RES
status : 200 
{
	data : [
					{
						id: int, 
						status: string // 호스트, 대기, 확정
						docId : int,
						userId: int,
						createdAt: string,
						updatedAt: string,
						nickname: string,
						img: string,
						win: int,
						lose: int,
						point: int,
						rank: int
					}
					...
				 ] 
}

status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message : "해당사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>참가자 삭제</summary>

```javascript
METHOD: DELETE
endpoint/entry/:docId

 - Headers 
{
	Authorization : token
}

 - REQ
{
	userId : int
}

 - RES
status : 200 
{
	data : [
					{
						id: int, 
						status: string // 호스트, 대기, 확정
						docId : int,
						userId: int,
						createdAt: string,
						updatedAt: string,
						nickname: string,
						img: string,
						win: int,
						lose: int,
						point: int,
						rank: int
					}
					...
				 ] 
}
status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message : "해당사항을 찾을 수 없습니다"
}
```
</details>

<br />

## Match
<details> 
<summary>매치 결과 입력</summary>

```javascript
METHOD: POST
endpoint/match/:docId

 - Headers 
{
	Authorization : token
}

 - REQ
{
	winner: nickname,
	loser: nickname,
}

 - RES
status : 201
{
    type: string,
    event: string,
    winner: int,
    loser: int,
    player: string,
    docId: int
}

status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>상대전적 검색</summary>

```javascript
METHOD: GET
endpoint/match/?nickname=nickname&event=event

 - Headers 
{
	Authorization : token
}

 - RES
status : 200
{
		win: int,
		lose: int
}

status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>최근대전기록</summary>

```javascript
METHOD: GET
endpoint/match/history?userId=userId

 - RES
status : 200
{
    myMatch: [
        {
            event: string,
            winner: string,
            loser: string,
            date: string, // "Mon Nov 01 2021 16:15:09 GMT+0900 (대한민국 표준시)"
        },
				...
    ]
}
status : 403
{
	message: "권한이 없습니다"
}
```
</details>

<br />

## Tournament
<details> 
<summary>토너먼트 조회</summary>

```javascript
METHOD: GET
endpoint/tournament/:docId

 - Headers 
{
	Authorization : token
}

 - RES
status : 200
{ 
data: [
				{
					matchId: int,
					type: string, // tournamentR1, tournamentR2, tournamentR3
					event: string,
					winner: string, //진행중이라면 null
					loser: string   //진행중이라면 null
					docId: int,
					player: string
				}
				...
				hostId: int
			]

status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>토너먼트 결과 입력/수정</summary>

```javascript
METHOD: PUT
endpoint/tournament/:docId

 - Headers 
{
	Authorization : token // doc 호스트와 일치 검증
}

- REQ
{
	matchId: int
	winner: string // 승자 닉네임 호스트가 입력
	loser: string // 패자 닉네임 호스트가 입력
}

 - RES
status : 200 //변경 후 전체 토너먼트 페이지 정보
{ 
data: [
				{
					matchId: int,
					type: string, // tournamentR1, tournamentR2, tournamentR3
					event: string,
					winner: string,
					loser: string
					docId: int,
					player: string
				}
				...
				hostId: int
			]

status : 403
{
	message: "권한이 없습니다"
}
status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<br />

## Record
<details> 
<summary>토너먼트 결과 확정 후 승패,승점 기록</summary>

```javascript
METHOD: POST
endpoint/record/:docId

 - Headers 
{
	Authorization : token
}

 - REQ
{
	event: string,
	matchId: [int, int ...] //8강 4개, 4강 2개, 결승전 1개 하나라도 배열안에넣을것
}

//마지막 결승 전 후 결과 확정 (matchId로 하나만 보내는 경우) doc status 완료로변경됨

 - RES
status : 200
data: [
				{
					id: int,
					type: string, // tournamentR1, tournamentR2, tournamentR3
					event: string,
					winner: string,
					loser: string,
					player: string,
					docId: int
				}
				...
				hostId: int
			]


status : 403
{
	message: "권한이 없습니다"
}
status : 404 
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<br />

## Like
<details> 
<summary>포스트 관심(좋아요) 등록</summary>

```javascript
METHOD: POST
endpoint/like

 - Headers 
{
	Authorization : token
}
 - REQ
{
	docId: int
}

 - RES
status : 201
{ 
	likeId : int
}

status : 401
{
	message: "로그인이 필요한 기능입니다"
}
```
</details>

<details> 
<summary>포스트 관심(좋아요) 삭제</summary>

```javascript
METHOD: DELETE
endpoint/like

 - Headers 
{
	Authorization : token
}
 - REQ
{
	docId: int
}

 - RES
status : 204

status : 401
{
	message: "로그인이 필요한 기능입니다"
}
status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<details> 
<summary>관심글 조회</summary>

```javascript
METHOD: GET
endpoint/like/:id

 - RES
status : 200 
{ 
	data: [
			{
				id: int // docId
				userId: int // 호스트 id
				type: string,
				status: string
				event: string
				title: string,
				(price: int),
				place: string,
				createdAt: string,
				updatedAt: string	,
				status: string,
				like: int,
				img: [string, ...],
			},
			...
	]
}

status : 404
{
	message: "해당사항을 찾을 수 없습니다"
}
```
</details>

<br />

## Rank
<details> 
<summary>랭킹조회 종목/닉네임</summary>

```javascript
METHOD: GET
 endpoint/rank?event=종목이름&nickname=닉네임

 - RES
status : 200 // 20개, 닉네임검색 시 5개
{
	data : [
					{
						id: int,
						event: string,
						win: int,
						lose: int,
						point: int,
						userId: int,
						createdAt: string,
						updatedAt
						nickname: string,
						img: string,
						rank: int
					}
					...
				 ]
}

status : 404
{
	message: "해당페이지를 찾을 수 없습니다"
}
```
</details>

<br />

## Board
<details> 
<summary>토너먼트 포스트 내부 댓글 생성</summary>

```javascript
METHOD: POST
endpoint/board

 - Headers 
{
	Authorization : token
}
 - REQ
{
	docId: int
	text: string
}

//docId로 entry 들어가서 token유저랑 일치여부 확인 할 것

 - RES
status : 201
{
	boardId
}

status : 400
{
	message: "잘못된 요청입니다"
}

status : 403
{
	message: "권한이 없습니다"
}
```
</details>

<details> 
<summary>토너먼트 포스트 내부 댓글 삭제</summary>

```javascript
METHOD: DELETE
endpoint/board/:boardId

 - Headers 
{
	Authorization : token
}

 - RES
status : 204

status : 403
{
	message: "권한이 없습니다"
}

```
</details>

<br />

## Room
<details> 
<summary>채팅방 생성</summary>

```javascript
METHOD: POST
endpoint/room

- Headers
{
    Authorization: token (채팅하려고 버튼을 누른 유저의 토큰)
}

- REQ
{    
    docId: int (해당 글의 아이디)
}

- RES
status: 201
{    
	id : int // room.id (채팅방 id),
}

status: 403
{
    message: "권한이 없습니다"
}
```
</details>

<details> 
<summary>채팅방 삭제</summary>

```javascript
METHOD: DELETE
endpoint/room/:roomId

- Headers
{
    Authorization: token //(삭제 버튼을 누르는 유저의 토큰)
}

- RES
status: 204

status: 403
{
    message: "권한이 없습니다"
}
```
</details>

<details> 
<summary>채팅방 목록 보기</summary>

```javascript
METHOD: GET
endpoint/room

- Headers
{
    Authorization: token (채팅방 목록을 보려는 유저의 토큰)
}

- RES
status: 200
{
    data: [
            {
                id: int, //roomId
								hostId: int,
								guestId: int,
								createdAt: string,
								updatedAt: string,
                nickname: string, //users.nickname (상대방 닉네임)
                img: string, //users.img (상대방 이미지)
                content: string, //chattings.content (마지막 채팅 내용)
                date: string, //chattings.updatedAt (마지막 채팅 보낸 시간)
            }
            …
        ]
}
                
status: 403
{ 
    message: "권한이 없습니다"
}
```
</details>

<details> 
<summary>실시간 채팅</summary>

```javascript
METHOD: POST
endpoint/room/:roomId

- Headers
{
    Authorization: token (채팅 들어간 사람의 토큰)
}

- REQ 
{
 docId: int or null
}

- RES
status: 200
{
    data: [
            {
                id: int, //chatting.Id
                userId: int, //Users.id (해당 채팅을 작성한 사람)
								roomId: int,
                content: string, //chatting.content (작성한 내용)
								createdAt: string,
                updatedAt: string //chatting.updatedAt (작성한 시간)
            }
            ...
        ],

		userData: {
			     id: int, //상대방 userId
			     nickname: string, //상대방 닉네임
			     img: string //상대방 이미지
							},

		//docId null 아닌경우 아래 포함

		docData: {
			  id: int,
			  userId: int,
			  type: string,
			  status: string,
			  event: string,
			  title: string,
			  text: string,
			  (price: int),
			  place: string,
			  createdAt: date,
			  updatedAt: date,
			  img: string, // 대표이미지 1개
			}
}

status:403
{
    message: "권한이 없습니다"
}
```
</details>