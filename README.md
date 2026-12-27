# ERD-and-other
```mermaid
flowchart LR
    Admin([المدير])
    User([المستخدم])

    subgraph النظام [حدود النظام]
        UC1([تسجيل الدخول])
        UC2([استعراض البيانات])
        UC3([إدارة المستخدمين])
    end

    User --- UC1
    User --- UC2
    Admin --- UC1
    Admin --- UC3
```
