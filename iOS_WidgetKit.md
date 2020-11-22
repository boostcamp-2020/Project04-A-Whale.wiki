# WidgetKit

## Widget의 3가지 구성 요소

**1. Configuration** 

- **위젯을 식별하며, 위젯의 Content를 표시하면 SwiftUI View를 정의.**

**2. Timeline provider** 

- **시간이 지남에 따라 위젯 View를 업데이트하는 프로세스를 주도.**

**3. SwiftUI View** 

- **WidgetKit에서 위젯을 표시하는데 사용하는 View.**

## Widget에서 사용 할 수 있는 Configuration

- StaticConfiguration
    - 사용자가 구성 할 수 있는 프로퍼티(ser-configurable properties)가 없는 위젯
- IntentConfiguration
    - 사용자가 구성 할 수 있는 프로퍼티(user-configurable properties)가 있는 위젯

### SupportedFamilies

- 3가지 사이즈
- .supportedFamilies([.systemSmall, .systemMedium, systemLarge])

### EntryView

- Widget의 content를 보여주는 SwiftUI View
