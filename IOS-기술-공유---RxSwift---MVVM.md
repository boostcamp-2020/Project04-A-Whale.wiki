# RxSwift를 사용하는 이유?

RxSwift의 용도는 비동기로 생기는 결과값을 completion(closure)으로 전달하는게 아니라 return 값으로 전달하기 위해 만들어진 유틸리티

## 비동기로 생기는 데이터를 Observable로 감싸서 리턴하는 방법

```swift
func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.create { emitter in
            emitter.onNext("hello")
            emitter.onNext("world")
            return Disposables.create()
        }
    }

// sugar API
func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.just("hello")
    }
func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.from(["hello", "world"])
    }
```

## subscribe로 호출해서 비동기로 처리된 데이터를 처리

```swift
@IBAction func onLoad() {
        editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        downloadJson(MEMBER_LIST_URL).subscribe { event in
                switch event {
                case let .next(json):
                    self.editView.text = json
                    self.setVisibleWithAnimation(self.activityIndicator, false)
                case .completed: break
                case .error(_): break
                }
            }
    }

// 원하는 경우만 처리 가능
@IBAction func onLoad() {
        editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        downloadJson(MEMBER_LIST_URL).subscribe(onNext: { print($0) }
    }

// 메인큐에서 처리를 원하는 경우 , operator 추가 가능
@IBAction func onLoad() {
        editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        downloadJson(MEMBER_LIST_URL)
				.observeOn(MainScheduler.instance) // 메인스레드
        .subscribe(onNext: { json in
					  self.editView.text = json
					  self.setVisibleWithAnimation(self.activityIndicator, false)
				})
    }
```

즉, Observable<Any> 는 나중에 생기는 데이터(비동기)

나중에 생기는 데이터를 호출할려고 할 때에는 subscribe

despose() 동작을 취소 시킨다.

subscribe 할 때, 순환참조가 발생할 수 있는데, completed가 호출되면 참조가 해제된다.

Observable.create 안에서 onCompleted()를 호출해주면 끝 ([weak self]처리 해줘도 됨)

## Observable의 생명주기

1. create
2. subscribe
3. onNext
4. onCompleted / onError
5. disposed

dispose를 시킨 observable을 재사용이 불가능

## publishSubject

값이 변동이 있을 때에는 publishSubject<Any> 로 생성

Observable은 값이 정해져 있을 때!

rxCocoa ← UIKit의 확장

```swift
.subscribe(onNext: { [weak self] _ in
	self.totalPrice.text = $0
}

// 위와 같은 동작, 따로 [weak self]를 해주지 않아도 참조 해제
.bind(to: totalPrice.rx.text)
```

UI 처리

```swift
.catchErrorJustReturn("") //에러나면 어떤 값 리턴
.observeOn(MainScheduler.instance) //메인스레드에서 처리
.bind(to: totalPrice.rx.text)

||

.asDriver(onErrorJustReturn: "")
.drive(totalPrice.rx.text)
```
