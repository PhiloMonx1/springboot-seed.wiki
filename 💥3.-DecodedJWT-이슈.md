DecodedJWT 이슈 ([출처](https://github.com/auth0/java-jwt/issues/644))

- 23.08.03 발생, 23.08.03 해결
- - -
##### 😓 분석

토큰을 가지고 처리하는 API에 문제가 생겼다. 토큰을 넘겨주면
<br>”The input is not a valid base 64 encoded string.”
<br>유효한 base64 문자열이 아니라고 나온다. ([DecodedJWT](https://javadoc.io/doc/com.auth0/java-jwt/latest/com/auth0/jwt/interfaces/DecodedJWT.html))
- - -

