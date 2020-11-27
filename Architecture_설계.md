## Clean Architecture + MVVM
### Clean Architecture의 원칙
1. **Independent of Frameworks** : 아키텍쳐는 소프트웨어 라이브러리의 존재에 의존하지 않음.
2. **Testable** : 비즈니스 로직은 UI, DB, 웹 서버 또는 기타 외부 요소 없이 테스트 할 수 있음.
3. **Independent of UI** : UI는 시스템을 변경하지 않고도 쉽게 변경 가능. (ex. 비즈니스 로직을 바꾸지 않고 웹 UI를 콘솔 UI로 변경가능.)
4. **Independent of Database** : 비즈니스 로직이 DB에 바인딩 되지 않음. 
5. **Independent of any external agency** : 비즈니스 로직은 외부 세계;;(outside world에 대해 전혀 알지 못함)

출처: https://zeddios.tistory.com/1065 [ZeddiOS]

### Clean Architecture의 장점
- 테스트의 용이함
- 계층이 분리되어 있고, 구체 타입을 참조하지 않기 때문에 유지보수 면에서 기능 확장이나 수정의 효율성 증가

![](https://i.imgur.com/FOua40S.png)
- 계층
    - Data Layer(DB, API)
        - 데이터를 저장하거나 가져오는 역할
        - 관리의 편의성을 위해 Repository 패턴 사용
    - Domain Layer(Entities, UseCases)
        - Entities : 구조체, 클래스. 즉 데이터 타입
        - UseCases : 비지니스 로직
    - Presentator Layer(View, ViewModel)
        - View: UIKit, ViewController
        - ViewModel
![](https://i.imgur.com/GGp56gL.png)

## Repository 패턴
### 적용 이유
- 데이터의 출처와 관계 없이 동일 인터페이스로 데이터에 접속하기 위해 적용하게 되었다.
    - 오프라인에서도 동작하게 하기 위해서 내부 DB가 필요해졌고, 데이터 출처가 여러개가 되기 때문에 적용
![](https://i.imgur.com/MyD1KuQ.png)