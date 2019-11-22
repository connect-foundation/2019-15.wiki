## OAuth
![OAuth 2.0](https://oauth.net/images/oauth-2-sm.png)  
### OAuth란?
인증을 위한 산업 표준 프로토콜입니다. OAuth 2.0은 웹 앱을 포함한 여러 기기에서 간단한 인증 절차를 제공합니다. 해당 기술의 스펙과 확장은  [IETF OAuth Working Group](https://www.ietf.org/mailman/listinfo/oauth)에 의해 개발됩니다.

## NCloud를 이용한 배포 환경에서 OAuth
로컬에서 OAuth는 딱히 추가적으로 신경쓰지 않아도 잘 작동합니다. 그 이유는 도메인이 `localhost`로 통일되어 있기 때문입니다. 그런데 실제 배포를 하게 된다면, 클라우드 인스턴스에 프론트용 서버 및 백엔드용 서버를 올리기 때문에 `localhost`도메인을 사용하기 힘들 것입니다. 이러한 상황에서 OAuth를 정상적으로 사용하기 위한 방법을 공유하고자 합니다.

### 가비아
#### 도메인 구매
![구매한 도메인](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fb7VaxS%2FbtqzPwZWGn4%2FIN853LGr4KJpTqSurtpbq0%2Fimg.png)  
저는 가비아에서 도메인을 구매했습니다. 구매한 도메인은 관리 콘솔에서 확인할 수 있습니다.

#### 네임 서버 확인하기
![네임 서버](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbD8P0q%2FbtqzTEn2Pea%2FidLG5Y7bKAO5IAGI9QZboK%2Fimg.png)  
관리 툴에 들어가면, 위와 같이 기본 도메인 네임 서버를 확인할 수 있습니다.

### NCloud
#### NCloud DNS에 구매한 도메인 추가하기
프론트용 서버와 백용 서버 간에 쿠키를 공유하고자 한다면, 둘 다 동일한 도메인에 속해 있어야 합니다. 따라서 저희 프로젝트의 경우 프론트는 `catchmymind.shop`으로, 백은 `back.catchmymind.shop`으로 정했습니다.

#### 프론트용 서버에 도메인 추가하기
![프론트용 서버](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbR3tmC%2FbtqzQVyDXs3%2FY0hBMKmvJlqKv04gTfeuwK%2Fimg.png)  
NCloud의 프론트용 서버의 DNS에 구매한 도메인(`catchmymind.shop`)을 추가합니다. 레코드 추가를 눌러, 다음과 같이 내용을 작성합니다.
- 레코드 명 : catchmymind.shop
- 레코드 타입 : A
- 레코드 값 : (프론트용 서버의 공인 IP)

그리고 다음과 같이 레코드를 하나 더 추가합니다.
- 레코드 명 : back.catchmymind.shop
- 레코드 타입 : A
- 레코드 값 : NCloud 도메인 네임 서버 주소 (밑에서 복붙하시면 됩니다.)

#### 백용 서버에 도메인 추가하기
![백용 서버](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fu637q%2FbtqzUQvvInF%2FdZtKM4j8Vlg8Gp6CF4kgQ1%2Fimg.png)  
백용 서버의 DNS에 도메인(`back.catchmymind.shop`)을 추가한 뒤, 해당 도메인에서 레코드를 추가합니다.
- 레코드 명 : back.catchmymind.shop
- 레코드 타입 : A
- 레코드 값 : (백용 서버의 공인 IP)

### 가비아
#### 구매한 도메인에 DNS 추가하기
![네임 서버 설정](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fdf1z7a%2FbtqzPvteBfm%2FKdb3CSw7oRaFXBC1280Ww0%2Fimg.png)  
NS타입의 레코드 값은 네이버에서 제공하는 DNS들입니다. 저 4개를 가비아의 네임서버에 추가해줍니다.

### 페이스북
#### 페이스북 OAuth 설정하기
![사이트 URL](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FcuBno8%2FbtqzROyqQU6%2Fk0BeyGdWiahRKOc8768sMk%2Fimg.png)  
페이스북 OAuth에서, 사이트 URL에 구매한 도메인 네임을 포함한 URL을 써줍니다.

![앱 도메인](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbreVRE%2FbtqzSPXU15t%2FVRbmIYG0SyXYZcdWv0bnm0%2Fimg.png)  
앱 도메인에는 구매한 도메인 네임만 써줍니다.

![도메인 관리](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fbj8zMI%2FbtqzTEawwNV%2FjxEPzYhWHfh9ztNGCRhSy1%2Fimg.png)  
도메인 관리에서는 위와 같이 도메인을 추가합니다.

### 구글
#### 구글 OAuth 설정하기
![승인된 도메인](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FdYlT4D%2FbtqzRNzvbUv%2F5QhFtt0f1dLulgLAxAAXC1%2Fimg.png)  
구글의 사용자 인증 정보에서 내가 만든 OAuth 2.0 클라이언트에 들어갑니다. 해당 클라이언트 ID의 승인된 도메인에 구매한 도메인 네임을 써줍니다.

![리디렉션 URI](https://k.kakaocdn.net/dn/cMmgVq/btqzU8bBkPL/zIBsKuI9Xthp3rdOFyyvvK/img.png)  
OAuth 동의 화면에서 승인된 리디렉션 URI에는 콜백 URI를 추가합니다.



