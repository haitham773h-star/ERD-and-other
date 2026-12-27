```mermaid
%%{init: ...
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#FFFFFF",
    "primaryColor": "#EDF7F7",
    "primaryTextColor": "#102A33",
    "primaryBorderColor": "#14747E",
    "lineColor": "#14747E",
    "fontFamily": "Cairo, Tajawal, Segoe UI, sans-serif",
    "fontSize": "13px"
  },
  "flowchart": { "curve": "basis", "nodeSpacing": 24, "rankSpacing": 48 }
}}%%
flowchart LR
    classDef actor fill:#0B4F5C,stroke:#073640,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef uc fill:#EDF7F7,stroke:#14747E,stroke-width:1.6px,color:#102A33,font-weight:bold
    classDef cond fill:#FFF7E6,stroke:#C67F1A,stroke-width:1.6px,stroke-dasharray: 4 3,color:#5C3A00,font-weight:bold
    classDef ext fill:#EEF2FF,stroke:#3B5BDB,stroke-width:1.6px,color:#1E3A8A,font-weight:bold

    ADM["مسؤول النظام<br/>ADM"]
    SCH["مسؤول الجداول<br/>SCH"]
    LEC["عضو هيئة التدريس<br/>LEC"]
    STU["الطالب<br/>STU"]
    LAB["مسؤول السلامة<br/>LAB"]
    MNT["مسؤول الصيانة<br/>MNT"]

    subgraph SYS ["منصة الحرم الجامعي الذكي — Smart Campus Platform (RBAC)"]
        direction TB
        UC1(["تسجيل الدخول والتحقق<br/>AUTH-FR"])
        UC2(["إدارة المستخدمين والأدوار<br/>USR-FR / تعطيل دون حذف"])
        UC3(["إدارة بطاقات التعريف<br/>CARD-FR / card_uid"])
        UC4(["عرض الجداول والقاعات<br/>قراءة متزامنة"])
        UC5(["متابعة الحضور والانصراف<br/>حسب النطاق"])
        UC6(["مراقبة الوحدات والأجهزة<br/>CLS-01 / LAB-01 / WTR-01"])
        UC7(["التحكم اليدوي بالأجهزة<br/>بإذن / مشروط*"])
        UC8(["متابعة ومراجعة التنبيهات<br/>دون حذف السجل"])
        UC9(["استعراض التقارير وسجل التدقيق<br/>Audit Log — بإذن"])
    end

    FRAPPE["النظام الأكاديمي الخارجي<br/>Frappe Education"]

    ADM --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9
    SCH --> UC1 & UC4
    SCH -. "تعديل الجداول ونقل القاعات" .-> FRAPPE
    UC4 -. "مزامنة قراءة عبر الخادم" .-> FRAPPE
    LEC --> UC1 & UC4 & UC5 & UC6
    LEC -. "مشروط ومعطّل افتراضيًا" .-> UC7
    STU --> UC1 & UC4 & UC5
    LAB --> UC1 & UC6 & UC8
    MNT --> UC1 & UC6 & UC8

    class ADM,SCH,LEC,STU,LAB,MNT actor
    class UC1,UC2,UC3,UC4,UC5,UC6,UC8,UC9 uc
    class UC7 cond
    class FRAPPE ext
    style SYS fill:#FAFAFA,stroke:#14747E,stroke-width:1.8px,color:#0B4F5C

(باقي الكود هنا)
```
