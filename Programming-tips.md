프로그래밍 팁과 관련된 문서

Visual studio, dot net, SQLite, NI Measurement studio 등과 관련된 topic을 다룬다. 

# 1. Dot net
## winform - DPI scaling problem

4k UHD 모니터를 사용할 경우, 일반적으로 150% dpi scaling을 사용한다. 하지만 VS2013은 dpi scaling을 지원하지 않기 때문에, form designer에서 form이 깨지는 문제가 발생한다. 따라서 dpi를 적용/또는 해제하기위해서는 registry를 수정해야 한다. 아래 파일을 다운로드하여 vs2013이 DPI를 인식 또는 인식하지 못하게 할 수 있다.

[DPI regedit](https://code4ward.net/2016/11/29/visual-studio-winforms-designer-on-highdpi/)
