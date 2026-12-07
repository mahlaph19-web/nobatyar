@startuml
left to right direction
actor "بیمار" as P
actor "پزشک" as D
actor "منشی" as R
actor "مدیر سامانه" as A
actor "درگاه پرداخت" as PG

rectangle "سامانه نوبت دهی پزشکی" {
  usecase "ثبت نام / ورود" as UC1
  usecase "جستجوی پزشک" as UC2
  usecase "رزرو نوبت" as UC3
  usecase "پرداخت آنلاین" as UC4
  usecase "لغو / جابجایی نوبت" as UC5
  usecase "ثبت نظر" as UC6
  usecase "مدیریت تقویم کاری" as UC7
  usecase "ثبت نسخه" as UC8
  usecase "مدیریت صف و چک این" as UC9
  usecase "مدیریت کاربران" as UC10
  usecase "گزارش گیری" as UC11
}

P --> UC1
P --> UC2
P --> UC3
P --> UC5
P --> UC6
D --> UC7
D --> UC8
R --> UC9
A --> UC10
A --> UC11

UC3 ..> UC1 : <<include>>
UC3 ..> UC4 : <<extend>>
UC4 --> PG
UC5 ..> UC1 : <<include>>
@enduml
