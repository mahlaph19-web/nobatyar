mermaid
flowchart LR

Patient["بیمار"]
Doctor["پزشک"]
Admin["مدیر سیستم"]

UC1["ثبت نام"]
UC2["ورود"]
UC3["مشاهده پزشکان"]
UC4["جستجوی پزشک"]
UC5["رزرو نوبت"]
UC6["لغو نوبت"]
UC7["مشاهده سوابق"]

UC8["مدیریت برنامه کاری"]
UC9["مشاهده نوبت‌ها"]
UC10["تایید یا رد نوبت"]

UC11["مدیریت کاربران"]
UC12["مدیریت پزشکان"]
UC13["گزارش گیری"]

Patient --> UC1
Patient --> UC2
Patient --> UC3
Patient --> UC4
Patient --> UC5
Patient --> UC6
Patient --> UC7

Doctor --> UC2
Doctor --> UC8
Doctor --> UC9
Doctor --> UC10

Admin --> UC2
Admin --> UC11
Admin --> UC12
Admin --> UC13
