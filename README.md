%%{init: {
  "layout": "elk",
  "theme": "base",
  "themeVariables": {
    "background": "#FFFFFF",
    "lineColor": "#14747E",
    "fontFamily": "Cairo, Tajawal, Segoe UI, sans-serif",
    "fontSize": "12px"
  },
  "flowchart": { "nodeSpacing": 20, "rankSpacing": 35 }
}}%%
flowchart TB
    classDef entity fill:#FFFFFF,stroke:#0B4F5C,stroke-width:2.2px,color:#0B4F5C,font-weight:bold
    classDef rel fill:#FFF7E6,stroke:#C67F1A,stroke-width:1.8px,color:#5C3A00,font-weight:bold
    classDef attr fill:#EDF7F7,stroke:#14747E,stroke-width:1.3px,color:#102A33
    classDef pk fill:#E0F2F1,stroke:#0B4F5C,stroke-width:1.8px,color:#0B4F5C,font-weight:bold

    %% --- الكيانات (مستطيلات) ---
    ROLES["ROLES<br/>الأدوار"]
    USERS["USERS<br/>المستخدمون"]
    PERMISSIONS["PERMISSIONS<br/>الأذونات"]
    ROLE_PERMS["ROLE_PERMISSIONS<br/>أذونات الأدوار"]
    USER_PERMS["USER_PERMISSIONS<br/>التفويضات"]
    USER_SESS["USER_SESSIONS<br/>الجلسات"]
    NOTIFS["NOTIFICATIONS<br/>الإشعارات"]
    NOTIF_REC["NOTIFICATION_RECIPIENTS<br/>مستلمو الإشعارات"]
    ALERTS["ALERTS<br/>التنبيهات"]

    %% --- العلاقات (معينات) ---
    R1{"assigns_role"}
    R2{"grants"}
    R3{"included_in"}
    R4{"receives_delegation"}
    R5{"scoped_permission"}
    R6{"opens"}
    R7{"receives"}
    R8{"delivered_to"}
    R9{"triggers_optional"}

    %% --- ربط الكيانات بالعلاقات ---
    ROLES ---|1| R1
    R1 ---|N| USERS

    ROLES ---|1| R2
    R2 ---|N| ROLE_PERMS

    PERMISSIONS ---|1| R3
    R3 ---|N| ROLE_PERMS

    USERS ---|1| R4
    R4 ---|N| USER_PERMS

    PERMISSIONS ---|1| R5
    R5 ---|N| USER_PERMS

    USERS ---|1| R6
    R6 ---|N| USER_SESS

    USERS ---|1| R7
    R7 ---|N| NOTIF_REC

    NOTIFS ---|1| R8
    R8 ---|N| NOTIF_REC

    ALERTS ---|0..1| R9
    R9 ---|N| NOTIFS

    %% --- خصائص ROLES ---
    ROLES --> AR1(["<u>role_code</u>"])
    ROLES --> AR2(["role_name_ar"])
    ROLES --> AR3(["description"])

    %% --- خصائص USERS ---
    USERS --> AU1(["<u>user_id</u>"])
    USERS --> AU2(["username"])
    USERS --> AU3(["password_hash"])
    USERS --> AU4(["display_name"])
    USERS --> AU5(["external_ref_id"])
    USERS --> AU6(["is_active"])
    USERS --> AU7(["created_at"])

    %% --- خصائص PERMISSIONS ---
    PERMISSIONS --> AP1(["<u>permission_code</u>"])
    PERMISSIONS --> AP2(["resource_name"])
    PERMISSIONS --> AP3(["action_type"])
    PERMISSIONS --> AP4(["requires_explicit_grant"])

    %% --- خصائص ROLE_PERMISSIONS ---
    ROLE_PERMS --> ARP1(["scope_type"])

    %% --- خصائص USER_PERMISSIONS ---
    USER_PERMS --> AUP1(["<u>delegation_id</u>"])
    USER_PERMS --> AUP2(["scope_room_id"])
    USER_PERMS --> AUP3(["scope_session_id"])
    USER_PERMS --> AUP4(["is_enabled"])
    USER_PERMS --> AUP5(["expires_at"])

    %% --- خصائص USER_SESSIONS ---
    USER_SESS --> AUS1(["<u>auth_session_id</u>"])
    USER_SESS --> AUS2(["is_revoked"])
    USER_SESS --> AUS3(["expires_at"])
    USER_SESS --> AUS4(["created_at"])

    %% --- خصائص NOTIFICATIONS ---
    NOTIFS --> AN1(["<u>notification_id</u>"])
    NOTIFS --> AN2(["event_type"])
    NOTIFS --> AN3(["severity"])
    NOTIFS --> AN4(["title_ar"])
    NOTIFS --> AN5(["target_route"])
    NOTIFS --> AN6(["occurred_at"])

    %% --- خصائص NOTIFICATION_RECIPIENTS ---
    NOTIF_REC --> ANR1(["<u>recipient_id</u>"])
    NOTIF_REC --> ANR2(["is_read"])
    NOTIF_REC --> ANR3(["read_at"])
    NOTIF_REC --> ANR4(["delivered_at"])

    %% --- خصائص ALERTS ---
    ALERTS --> AAL1(["<u>alert_id</u>"])
    ALERTS --> AAL2(["device_id"])
    ALERTS --> AAL3(["review_status"])

    %% --- تطبيق الأنماط ---
    class ROLES,USERS,PERMISSIONS,ROLE_PERMS,USER_PERMS,USER_SESS,NOTIFS,NOTIF_REC,ALERTS entity
    class R1,R2,R3,R4,R5,R6,R7,R8,R9 rel
    class AR1,AU1,AP1,AUP1,AUS1,AN1,ANR1,AAL1 pk
    class AR2,AR3,AU2,AU3,AU4,AU5,AU6,AU7,AP2,AP3,AP4,ARP1,AUP2,AUP3,AUP4,AUP5,AUS2,AUS3,AUS4,AN2,AN3,AN4,AN5,AN6,ANR2,ANR3,ANR4,AAL2,AAL3 attr
