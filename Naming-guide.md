본 문서는 함수/변수의 이름을 짓는 방법에 대한 가이드이다.
 - 함수/변수 이름은 다른 함수/변수와 혼동이 있어서는 안된다.
 - 이름으로 부터 함수/변수의 기능을 쉽게 예측할 수 있어야 한다.
 - 가능한 소문자를 이용하여 변수를 선언한다. 대문자는 제한적으로 강조를 위해 사용할 수 있다.

# For 구문용 변수
`i, j, k, l`순으로 선언하여 사용한다. 특별한 경우, `channel_num`과 같은 이름도 사용 가능하다.

# Dot net control 이름
편의를 위해 자주 사용되는 컨트롤의 종류를 다음과 같이 3단어로 축약하여 사용한다.
```
 btn - Button            chk - CheckBox                ckl - CheckedListBox 
 cmb - ComboBox          dtp - DateTimePicker          lbl - Label 
 llb - LinkLabel         lst - ListBox                 lvw - ListView 
 mtx - MaskedTextBox     cdr - MonthCalendar           icn - NotifyIcon 
 nud - NumeircUpDown     pic - PictureBox              prg - ProgressBar 
 rdo - RadioButton       rtx - RichTextBox             txt - TextBox 
 tip - ToolTip           tvw - TreeView                wbs - WebBrowser 
 pnl - Panel             dgv - DataGridView     
```
데이터 리스트 뷰의 이름은 `lvw_data_static` 처럼 정의한다. 자주 사용되지 않는 컨트롤의 경우, 원래 이름을 온전히 사용한다.

