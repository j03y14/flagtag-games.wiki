![](https://i.imgur.com/BOentMN.png)
axios가 url을 못 찾으면 자동으로 localhost로 리다이렉트를 해서 127.0.0.1에서 거절했다는 오류가 떴다. `kauth.kakao.com` 앞에 `http://`를 붙여주었다.

![](https://i.imgur.com/yt3DTV9.png)

그 뒤 `https://`로 바꿔주었더니 client_secret이 맞지 않다는 에러가 발생했다. 알고보니 params들을 모두 query string 형식으로 넣어주어야했다.


```javascript=
const { access_token: accessToken } = await axios.post(
        `${kakaoSocialLoginHost}/oauth/token?grant_type=authorization_code&client_id=${kakaoClientId}&redirect_uri=${kakaoRedirectUrl}&code=${code}&client_secret=${kakaoClientSecret}`,
        {
          headers: {
            'content-type': 'application/x-www-form-urlencoded;charset=utf-8',
          },
        },
      );
```


query string을 넣는 것이 굉장히 길어 보기가 불편했다. 이것을 axios로 처리하는 방법이 있을 것 같은데 나중에 찾아봐야겠다.

![](https://i.imgur.com/VDhKSAU.png)

이 에러는 `code`로 access_token을 한 번 가져오면 code를 다시 사용할 수 없어서 생기는 문제였다. `code`를 그 때 그 때 가져오게 했더니 문제가 해결됐다.