본 문서는 coding style을 정의한다.

## 변수 이름
  - Global 변수는 대문자로, local 변수는 소문자로 변수이름을 시작한다.
  - 단 private의 경우, 변수 이름 앞에 `_`(under bar)를 사용한다.
   ```
   // example
   private bool _updated = false;
   public bool initialization = false;
   ```
  - local 첫 단어는 대문자, global 첫 단어는 대문자
  - 헝가리안 명명법 (bool 타입의 경우 변수명 처음에 `b`를 붙임)은 사용하지 않는다.
   ```
   bool bMeasResults = false;   // bad
   bool measResults = false;    // good
   ```
  - 변수가 사용되는 구간이 짧으면 length를 짧게, 길면 length를 길게 작성한다.
   ```
   MyDB current_user_db = new MyDB;
   // current_user_db는 전체 구간에서 사용하므로 이름이 길다.
  
   for (int i = 0; i < val.length; i++)
   {
       current_user_db.val.enqueue(name_arr[i]);
       : // i는 for 구문 안에서만 사용되므로 이름이 짧다.
   }
   ```
   - control 이름: 처음 3단어 abbreviation + 이름 형태로 작성한다.
   ```
   LblUserName.txt = "kim";
   ```
   - 함수/변수 이름은 다른 함수/변수와 혼동이 있어서는 안된다.
   - 이름으로 부터 함수/변수의 기능을 쉽게 예측할 수 있어야 한다.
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

## 함수 이름
   - Windows event의 경우 뒤에 `_MouseDown`을 붙인다.
   ```
   private void Charts_MouseDoubleClick(object sender, MouseEventArgs e)
   ```
   - Event 받는 경우 처음에 `C_`를 붙인다
   ```
   C_CtrlLogUpdated
   ```
   - delegate 함수의 경우, `_delegate를 붙인다`
   ```
   delegate void LogUpdate_delegate(string log, LogEventArg.LogKinds kinds);
   private void LogUpdate(string log, LogEventArg.LogKinds kinds)
   ```

## 주석
   - 모든 함수/변수는 intellisense를 이용하여 (`\\\` 입력) XML 주석을 생성한다.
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

## 기타
   - 주석, 변수명 작성 시 맞춤법을 지키자. 특히 영어 출력 시 팀장 또는 전문가에게 검수받고 사용할 것.
   - using 구문의 이름은 내림차순으로 정렬한다.
   ```
   using System;
   using System.Collections.Generic;
   using System.Data;

   using NationalInstruments.Analysis.Math;
   using NationalInstruments.Analysis.Dsp.Filters;
   using NationalInstruments.DAQmx;

   using C1.Win.Chart;
   using C1.Win.C1Chart;
   using C1.Win.C1Chart3D;
   ```