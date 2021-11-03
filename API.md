[API](https://glen15.notion.site/Final-Project-API-99da21102a2f4099bdcc356298c14eb6)
<br />
# auth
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
