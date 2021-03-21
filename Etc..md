## class, file
- 1 file, 1 class 원칙을 준수한다.
- 클래스가 밀접하게 연관된 경우 예외적으로 사용할 수는 있으나 권장하지 않음

## Debugging
- 최대한 Debug.Assert를 활용한다.
- assert 구문에서 code가 실행되면 안된다.
```
Debug.Assert(_adc.init(sampling_freq));
// Bad: 릴리즈 시 Debug.Assert 구문이 제거되기 때문에 ADC가 초기화 되지 않는다.

bool res = adc.init(sampling_freq);
Debug.Assert(res);                     
// Batter: ADC는 초기화 되나 release 모드 시 불필요한 res가 선언된다.

_adc.init(sampling_freq);
Debug.Assert(_adc.is_init_success);     
// Good
```