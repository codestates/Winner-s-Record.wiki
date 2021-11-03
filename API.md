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
	userId: int, nickname: string, img: string, type: string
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
	profileData {userId: int, nickname: string, img: string},
	userData {userId: int, nickname: string, img: string}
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


