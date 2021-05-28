SMAPP-APIS
==========

#### API 서버 

개발 서버 정보

```
WAS      - DSMOBWAS01 : 10.134.252.115 : jeus 
log 위치 - /logsvc/alps/smapis
         - info 
         - warn
         - error
         - 30일 기준 보관
```

운영 서버 정보

```
WAS      - PSMOBWAS05 : 10.134.248.167 : jeus 
         - PSMOBWAS06 : 10.134.248.168 : jeus
         - PSMOBWAS07 : 10.134.248.169 : jeus  
log 위치 - /logsvc/alps/smapis
         - info 
         - warn
         - error
         - 30일 기준 보관
```

#### 인증 방식

JWT (java web token) 를 이용하여 인증 처리
http/https 요청 시 인증정보를 header 에 추가 하여 요청
```
content-type : applicaton/json || multipart/form-data
authorization : eyJ0eXAiOiJKV1QiLCJyZWdEY4NzExLCJhb.......
````
JWT 생성관리

com.lottegl.alps.smapp.security.JWTManager
```java
public static <T> String createJWT(T claims) {

        HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.getRequestAttributes()).getRequest();
        String requestURI = request.getRequestURI();

        // 2018.12.27 세션시간을 1시간에서 1일로 변경
        // int expirationMillis = 24 * 60 * 60 * 1000; // 24시간
        // int expirationMillis = 60 * 60 * 1000; // 1시간
        // int expirationMillis = 3 * 60 * 60 * 1000; // 3시간
        // 로그아웃인 경우 1초
        // int expirationMillis = ("/auth/logout".equals(requestURI)) ? 1000 : 3 * 60 * 60 * 1000;
        // int expirationMillis = 1000 * 60 * 1;
        // long expirationMillis = 60 * 60 * 1000; // 1시간

        long expirationMillis = 1000;

        if ("/auth/logout".equals(requestURI)) {
            expirationMillis = 1000;
        } else {
            Calendar calendar = Calendar.getInstance();
            calendar.add(Calendar.DATE, 1);
            calendar.set(Calendar.HOUR_OF_DAY, 0);
            calendar.set(Calendar.MINUTE, 10);
            calendar.set(Calendar.MILLISECOND, 0);

            expirationMillis = calendar.getTimeInMillis() - System.currentTimeMillis();
        }

        String jwt = Jwts.builder().setHeaderParam("typ", "JWT").setHeaderParam("regDate", System.currentTimeMillis())
                .setExpiration(new Date(System.currentTimeMillis() + expirationMillis)).claim(CLAIM_KEY, claims)
                .signWith(SignatureAlgorithm.HS256, JWT_SECRET_ENCRYPTION_KEY).compact();
        return jwt;
    }
```

URL 요청시 인증 확인 

com.lottegl.alps.smapp.config.CheckAuthenticationInterceptor 를 com.lottegl.alps.smapp.config.AlpsSmAppConfiguration 에 설정하여

모든 url 호출에 대하여 jwt 유효성 확인

```java
@Configuration
public class AlpsSmAppConfiguration extends WebMvcConfigurerAdapter {

    @Autowired
    private CheckAuthenticationInterceptor checkAuthenticationInterceptor;

    @Autowired
    private AccessUserArgumentResolver accessUserArgumentResolver;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(checkAuthenticationInterceptor).addPathPatterns("/*/**/*").excludePathPatterns("/");
    }

    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> argumentResolvers) {
        argumentResolvers.add(accessUserArgumentResolver);
    }

    @Bean
    public CommonsMultipartResolver multipartResolver() {
        return new CommonsMultipartResolver();
    }
}

```
