# Visual studio solution 구조

## 솔루션
솔루션은 다수의 프로젝트를 가진다. 
솔루션이름.sln 파일: 각 프로젝트 정보를 가지고 있음

## 개별 프로젝트

`Properties/AssemblyInfor`

버전 정보, 빌드 번호, 수정 버전 등...

`Properties/license.licx`

라이센스 정보. C1이나 NI measurement studio를 사용할 때 라이센스 정보가 추가된다.

`Properties/Resources.Designer.cs` `Properties/Resources.resx`

리소스 관리. ResX 파일을 빌드할 때 생성된다.

`Settings.Designer.cs` `Settings.Settings`

App의 default 세팅 파일


# 프로그램 관리 팁
공통으로 사용하는 코드는 library로 구현할 것

main program은 다수의 파일로 분리할 것
```
main.cs
event.cs
method.cs
measurement.cs
```