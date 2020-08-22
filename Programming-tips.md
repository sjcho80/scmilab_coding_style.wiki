프로그래밍 팁과 관련된 문서

Visual studio, dot net, SQLite, NI Measurement studio 등과 관련된 topic을 다룬다. 

# 1. Dot net
## winform - DPI scaling problem

4k UHD 모니터를 사용할 경우, 일반적으로 150% dpi scaling을 사용한다. 하지만 VS2013은 dpi scaling을 지원하지 않기 때문에, form designer에서 form이 깨지는 문제가 발생한다. 따라서 dpi를 적용/또는 해제하기위해서는 registry를 수정해야 한다. 아래 파일을 다운로드하여 vs2013이 DPI를 인식 또는 인식하지 못하게 할 수 있다.

[DPI regedit](https://code4ward.net/2016/11/29/visual-studio-winforms-designer-on-highdpi/)

# 2. 프로그램 배포

## Measurement studio
NI DAQ를 사용하는 application을 배포 할 경우, library dll 참조와 관련하여 복잡한 문제가 발생한다. 이 문제는 32bit/64bit dll 참조와 관련하여 복잡하게 얽혀 있으므로 단순히 dll을 복사 (nianalys.dll 등)해서는 해결할 수 없다.

https://forums.ni.com/t5/Measurement-Studio-for-NET/nianlys-dll-unable-to-be-found-on-Windows-7/td-p/2715053?profile.language=ko

https://stackoverflow.com/questions/21384067/unable-to-load-dll-file-exception-0x8007007e

이 문제는 NI Measurement studio installer builder를 사용하여 해결할 수 있다. VS2013의 measurement studio menu에서 NI Measurement studio installer builder를 실행하고, 배포할 툴킷 (DAQ, enterprise library 등)을 선택하면 된다.

NI installer는 일반 installer에 비해 기능이 많이 부족한데, 이 경우 프로그램은 다른 install 프로그램으로 작성하고, NI installer 파일만 따로 배포할 수도 있다.

# 3. 문법 체크
문법은 visual studio spell checker를 이용하여 점검할 것
* 도구 -> Spell checker에서 global spell checker configuration에서 설정
  * General settings에서 Ignored Character Class에서 Ignore words containing non-ASCII character 체크
  * Ignored Words에 검사하지 않을 문법 (e.g. sma-3000 등) 추가할 것

[Visual studio spell checker](https://marketplace.visualstudio.com/items?itemName=EWoodruff.VisualStudioSpellChecker)