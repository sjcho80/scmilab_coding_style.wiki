본 문서는 coding style을 정의한다.

# 맞춤법
주석, 변수명 작성 시 맞춤법을 지키자. 특히 영어 출력 시 팀장 또는 전문가에게 검수받고 사용할 것.

# 변수 naming
## global vs local
- global 변수는 함수 이름 앞에 `_`(under bar)를 사용할 것
- 외부에서 접근 가능한 변수는 under bar를 사용하지 않는다.

```
// example
private bool _updated = false;
public bool initialization = false;
```

## 헝가리안 스타일?
헝가리안 명명법 대신 under bar를 활용한다. 변수 타입은 intellisense기능을 이용해서 확인한다.
```
bool bMeasResults = false;   // bad
bool meas_results = false;   // good
```

## Naming length
변수가 사용되는 구간이 짧으면 length를 짧게, 길면 length를 길게 작성한다.
```
CMyDB current_user_db = new CMyDB;
// current_user_db는 전체 구간에서 사용하므로 이름이 길다.

for (int i = 0; i < val.length; i++)
{
    current_user_db.val.enqueue(name_arr[i]);
    : // i는 for 구문 안에서만 사용되므로 이름이 짧다.
}


```

## control 이름
control class + _ + 이름 순으로 작성한다.
```
label_user_name.txt = "kim";
```

# 함수

# 주석
## 함수 설명
- private 함수는 1줄 함수 요약을 첨부한다.
```
// 업데이트 횟수를 반환한다.
private bool update_count()
{
:
```
- public 함수는 intellisense를 이용하여 주석을 생성한다. VS2013의 경우, `\\\`를 입력하면 intellisense 주석을 생성할 수 있다.

## 일반 comment
- 주석은 반드시 필요한 경우만 첨부한다.
```
    // fluxmeter는 두번 reset해야 하드웨어에서 0점이 설정된다 (메뉴얼 참고)
    _fluxmeter1.reset();
    _fluxmeter1.reset();

    // -> good example: 소스코드로만 알수 없는 하드웨어와 연관된 내용을 잘 설명하고 있다

    _adc.set_freq(123);
    //_adc.set_freq(130);

    // -> bad  example: 기기 설정값을 나중에 쓸 것 같아 주석으로 남겨두었다.
    //  버전 관리 시스템의 기능을 망각한 주석 사용이다.
    //  주석을 삭제하고, 필요하다면 git의 log를 이용하여 수정된 내용을 확인할 것
```

## console 출력
- console 출력은 남용하지 말 것

## using
`using` 구문은 dll 별로 구분하여 오름차순으로 정렬한다.
```
using System;
using System.Collections.Generic;
using System.Data;
using System.Diagnostics;

using NationalInstruments.Analysis.Math;
using NationalInstruments.Analysis.Dsp.Filters;
using NationalInstruments.DAQmx;

using C1.Win.Chart;
using C1.Win.C1Chart;
using C1.Win.C1Chart3D;
```

# class, file
- 1 file, 1 class 원칙을 준수한다.
- 클래스가 밀접하게 연관된 경우 예외적으로 사용할 수는 있으나 권장하지 않는다.

# Debugging
- 최대한 Debug.Assert를 활용한다.
- assert 구문에서 code가 실행되면 안된다.
```
Debug.Assert(_adc.init(sampling_freq));
// Bad: 릴리즈 시 Debug.Assert 구문이 제거되기 때문에 ADC가 초기화 되지 않는다.

bool bres = adc.init(sampling_freq);
Debug.Assert(bres);                     
// Batter: ADC는 초기화 되나 release 모드 시 불필요한 bres가 선언된다.

_adc.init(sampling_freq);
Debug.Assert(_adc.is_init_success);     
// Good
```