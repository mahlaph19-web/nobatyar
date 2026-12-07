flowchart LR
    Patient["Patient"]
    Doctor["Doctor"]
    Admin["System Administrator"]

    UC1(["Sign Up"])
    UC2(["Login"])
    UC3(["View Doctors"])
    UC4(["Search Doctor"])
    UC5(["View Specialties"])
    UC6(["Book Appointment"])
    UC7(["Cancel Appointment"])
    UC8(["View Appointment History"])

    UC9(["Manage Work Schedule"])
    UC10(["View Appointments"])
    UC11(["Approve or Reject Appointment"])

    UC12(["Manage Users"])
    UC13(["Manage Doctors"])
    UC14(["Manage Specialties"])
    UC15(["Generate Reports"])

    Patient --> UC1
    Patient --> UC2
    Patient --> UC3
    Patient --> UC4
    Patient --> UC5
    Patient --> UC6
    Patient --> UC7
    Patient --> UC8

    Doctor --> UC2
    Doctor --> UC9
    Doctor --> UC10
    Doctor --> UC11

    Admin --> UC2
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    Admin --> UC15
