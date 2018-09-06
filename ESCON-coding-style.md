# 개요
본 wiki는 ESCON의 coding style을 정의한다. 또한 본 문서는 추가로 git 사용 시 주의 사항, 규칙을 서술한다.

## coding style
### 변수 이름
- global 변수는 함수 이름 앞에 `_`(under bar)를 사용할 것
- 외부에서 접근 가능한 변수는 under bar를 사용하지 않는다.

```
// example
private bool _updated = false;
public bool initialization = false;
```

### 주석
- 주석은 반드시 필요한 경우만 남겨둔다.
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
- console 출력 남용 금지

### class, file
- 1 file, 1 class 원칙을 준수한다.
- 클래스가 밀접하게 연관된 경우 예외적으로 사용할 수는 있으나 권장하지 않는다.

## git hub
### commit의 범위
- 하나의 기능이 완료되면 commit을 한다. 두가지 상반되는 기능, 예를 들어 하드웨어 A 수정, GUI chart view 추가 두가지 작업을 동시에 commit하지 않는다.
- error fix의 경우 예외적으로 동시에 commit이 가능하나, 권장하지 않는다.

### commit message 형식
- commit message 첫 행은 수정 또는 추가된 기능을 간략하게 서술한다.
- 각 파일 별로 수정된 내용을 추가한다.
>Analog out 제어 기능 추가
>
>analog_ctrl.cs
>- 수정 1
>- 수정 2




