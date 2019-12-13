## Fabric.js 소개

### Fabric.js를 도입하게 된 계기

사용자들 간에 데이터를 주고 받아야 합니다. 이때 기존의 canvas데이터는 너무 크다는 단점이 있었습니다. 많은 canvas라이브러리 중 Fabric.js가 data parsing기능을 제공하는 패키지였기에 선택하게 되었습니다.

### Fabric.js의 철학

1. 기존의 canvas를 간단하게 사용하여 보자.
2. canvas의 복잡한 API를 모두 잊고 자주 사용하는 도형을 쉽게 만들자.
3. canvas의 도형을 객체화하여 생성, 수정, 조작하자.

### Fabric.js에서 제공하는 특별한 기능

1. object caching
    - 객체의 픽셀이 크다면, 수정되는 동안 실제로 그려지는 것이 아닌 조그만 offscreen캔버스에 미리 그려지고 render메소드가 불릴 때 해당 캔버스가 메인 캔버스에 복사가 됩니다.

2. Serialization&Deserializtion
    - 데이터 파싱 기능 API들을 제공합니다.
    - toJson, loadFromJson과 같은 함수들을 사용하면 거대한 canvas데이터를 100자 내로도 줄일 수 있습니다.

3. node.js fabric
    - 서버에서도 fabric을 사용할 수 있습니다.
    - node에서 fabric 캔버스를 그려 client에 데이터를 전송할 수 도 있습니다.


### 직접 느낀 Fabric.js의 장단점
1. 데이터 parsing기능이 굉장히 강력하며, canvas데이터를 통신해야하는 일이 있다면 사용하면 좋습니다.
2. 데이터 parsing에 집중한 나머지, 다양한 animation과 같은 canvas의 기본 기능에는 부족한 면이 있다. 좀더 canvas의 그리는 다양한 기능을 사용하고 싶다면, paper.js와 같은 좀더 섬세한 패키지를 사용하는 것을 추천합니다.