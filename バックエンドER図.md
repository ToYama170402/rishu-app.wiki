```mermaid
erDiagram
  syllabus {
    AutoField id PK "ID"
    CharField course_title "科目名"
    CharField timetable_number "時間割番号"
    CharField numbering "科目ナンバー"
    PositiveSmallIntegerField numver_of_proper "適正人数"
    PositiveSmallIntegerField period "時限"
    PositiveSmallIntegerField weekday "曜日"
    BooleanField is_intensive "is集中講義"
    PositiveSmallIntegerField number_of_credit "単位数"
    CharField class_format "授業形態"
    CharField lectures_form "講義形態"
    Any class_to_a_maximum_of_60_credit "60単位上限"
    Any open_acount "開放科目"
    CharField note "備考"
    TextField explanation "説明"
    URLField url "シラバスのURL"
    PositiveSmallIntegerField year "開講年度"
  }

  subject_distinguished{
    AutoField id PK "ID"
    CharField subject_distinguished "科目区分"
  }
  syllabus ||--|| subject_distinguished : ""

  instructors{
    AutoField id PK "ID"
    CharField name "名前"
  }
  syllabus ||--|{ instructors : ""

  target_students{
    AutoField id PK "ID"
    CharField target_student "対象学生"
  }
  syllabus ||--|| target_students : ""

  faculties{
    AutoField id PK "ID"
    CharField faculty "開講学域"
  }
  syllabus ||--|| faculties : ""

  lecture_room_information{
    AutoField id PK "ID"
    CharField lecture_room_infomation "講義室情報"
  }
  syllabus ||--|| lecture_room_information : ""

  semester{
    AutoField id PK "ID"
    PositiveSmallIntegerField semester "開講学期"
  }
  syllabus ||--|{ semester : ""

  course_registration_statuses{
    AutoField id PK "ID"
    PositiveSmallIntegerField primary "優先指定"
    PositiveSmallIntegerField first_choice "第1希望"
    PositiveSmallIntegerField second_choice "第2希望"
    PositiveSmallIntegerField third_choice "第3希望"
    PositiveSmallIntegerField forth_choice "第4希望"
    PositiveSmallIntegerField fifth_choice "第5希望"
    DateTimeField add_date_time "追加時刻"
  }
  syllabus ||--|| course_registration_statuses : ""

  course_registration_adjustment_statuses{
    AutoFField id PK "ID"
    PositiveSmallIntegerField registered "登録者数"
    DateTimeField add_date_time "追加時刻"
  }
  syllabus ||--|| course_registration_adjustment_statuses : ""
```

データ型はDjangoのモデルのフィールドの型の名前を使用。
