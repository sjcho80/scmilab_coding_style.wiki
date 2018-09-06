본 문서는 coding style을 정의한다.
# 변수
## 이름 스타일
- global 변수는 함수 이름 앞에 `_`(under bar)를 사용할 것
- 외부에서 접근 가능한 변수는 under bar를 사용하지 않는다.

```
// example
private bool _updated = false;
public bool initialization = false;
```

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
- console 출력은 남용하지 않는다.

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