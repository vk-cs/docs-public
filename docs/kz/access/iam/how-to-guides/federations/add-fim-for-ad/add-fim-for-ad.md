# Active Directory арқылы куәліктер федерациясын баптау {params[number=1;position=prefix;anchor=iam-ad-fim]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud жүйесіне өзіңіздің куәландыру жеткізушіңізді (Identity Provider) қосуға болады. Бұл қызметкерлеріңізге куәландыру жеткізушісінің корпоративтік аутентификация деректерін пайдаланып, логин мен құпиясөзді енгізбей-ақ VK Cloud жүйесіне кіруге мүмкіндік береді. Мұндай режим куәліктер федерациясы деп аталады.

Федерация режимінде жұмыс істеу үшін куәландыру жеткізушісі SAML 2.0 стандартын қолдауы тиіс.

Әрі қарай VK Cloud жүйесіне кіру үшін куәліктер федерациясын [Active Directory федерация қызметі](https://learn.microsoft.com/ru-ru/windows-server/identity/ad-fs/ad-fs-overview) (AD FS) мысалында баптау көрсетіледі.

<info>


VK Cloud техникалық қолдау порталына куәліктер федерациясы арқылы кіруді баптау үшін [нұсқаулықпен](/kz/access/iam/instructions/support-fim) танысыңыз.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=iam-ad-fim-prepare]}

1. AD FS-ті [баптаңыз](https://learn.microsoft.com/ru-ru/windows-server/identity/ad-fs/ad-fs-deployment), пайдаланушылар мен топтарды [жасаңыз](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember?view=windowsserver2022-ps).
1. AD FS метадеректері бар XML-файлды [экспорттаңыз](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/troubleshooting/ad-fs-tshoot-endpoints#federation-metadata-test).

## 1. VK Cloud жүйесінде куәліктер федерациясын жасаңыз {params[number=1.2;position=prefix;anchor=iam-ad-fim-create]}


VK Cloud куәлік федерацияларын тек [рөлі](/kz/access/iam/concepts/rolesandpermissions) жоба иесі болып табылатын пайдаланушылар ғана жасай алады.

1. [Өтіңіз](https://cloud.vk.kz/account) VK Cloud аккаунтына.
1. **Куәлік федерациясы** бөліміне, **Федерациялар** қойындысына өтіңіз.
1. **Жасау** батырмасын басыңыз.
1. **IdP метадеректерін жүктеу** батырмасын басыңыз.

1. AD FS метадеректері бар XML файлын қосып, **Жүктеу** батырмасын басыңыз.
   


1. Федерация метадеректері бар XML файлын сақтау үшін **Метадеректерді жүктеп алу** батырмасын басыңыз. Кейін бұл файл relying party trust арқылы сенім қатынасын жасау үшін пайдаланылады.

**Федерациялар** қойындысында федерация деректері пайда болады:

- VK Cloud жеке кабинетіне федеративті пайдаланушылардың кіру URL мекенжайы, мысалы: `https://cloud.vk.kz/v1/federation/saml/54f0267b-31f6-XXXX-XXX-2a24c5f436fb/signin`.
- Федерация ID-і, мысалы: `54f0267b-31f6-XXXX-XXX-2a24c5f436fb`.


<info>



Active Directory домені өзгерген кезде бар федерацияны жойып, жаңасын баптаңыз.

</info>

## 2. AD FS-ті баптаңыз {params[number=1.3;position=prefix;anchor=iam-ad-fim-set]}

1. Федерация метадеректерінің көмегімен [сенім қатынасын жасаңыз](https://learn.microsoft.com/ru-ru/windows-server/identity/ad-fs/operations/create-a-relying-party-trust#to-create-a-claims-aware-relying-party-trust-using-federation-metadata). Федерацияны жасау кезінде алынған метадеректері бар XML-файлды пайдаланыңыз.
1. Пайдаланушы атрибуттары мен AD FS шығыс мәлімдемелері түрлерінің (Claims Mapping) арасындағы сәйкестікті баптаңыз, ол үшін келесі ережелерді [қосыңыз](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/checklist--creating-claim-rules-for-a-relying-party-trust):

    - Кіріс мәлімдемесін түрлендіру ([Transform an Incoming Claim](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/create-a-rule-to-transform-an-incoming-claim)):

        - **Type**: `Transform an Incoming Claim`.
        - **Claim rule name**: `Name ID`.
        - **Incomming claim type**: `Windows account name`.
        - **Outgoing claim type**: `Name ID`.
        - **Outgoing name ID format**: `Windows Qualified Domain Name`.
    - Пайдаланушы атрибуттарын жіберу ([Send LDAP Attributes as Claims](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/create-a-rule-to-send-ldap-attributes-as-claims)):

        - **Type**: `Send LDAP Attributes as Claims`.
        - **Claim rule name**: `Attributes`.
        - **Attribute store**: `Active Directory`.
        - **Mapping of LDAP attributes to outgoing claim types**: келесі сәйкестіктерді орнатыңыз:

            - `E-Mail-Adresses` → `E-Mail Address`.
            - `SAM-Account-Name` → `Subject Name`.
            - `Given-Name` → `Name`.
            - `Surname` → `Surname`.
            - `Telephone-Number` → `phone_number`.
    - Топтардағы мүшелікті жіберу ([Send Group Membership as a Claim](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/create-a-rule-to-send-group-membership-as-a-claim)):

        - **Type**: `Send Group Membership as a Claim`.
        - **Claim rule name**: `<НАЗВАНИЕ_ГРУППЫ>` (мысалы, `Domain Users`).
        - **User’s group**: `<ДОМЕН>\<НАЗВАНИЕ_ГРУППЫ>`.
        - **Outgoing claim type**: `Group`.
        - **Outgoing claim value**: `<НАЗВАНИЕ_ГРУППЫ>`.

## 3. VK Cloud жүйесінде топтар мен рөлдер арасындағы байланысты баптаңыз {params[number=1.4;position=prefix;anchor=iam-ad-fim-connect]}

VK Cloud жүйесінде AD FS топтары мен рөлдері арасындағы байланысты баптау операциялары жеке кабинеттің келесі [рөлдеріне](/kz/access/iam/concepts/rolesandpermissions) ғана қолжетімді: иесіне, суперадминистраторға және пайдаланушылар әкімшісіне (IAM). Байланыстарды қарау жоба әкімшісі мен бақылаушыға да қолжетімді.

1. VK Cloud аккаунтына [өтіңіз](https://cloud.vk.kz/account).
1. **Куәліктер федерациясы** бөліміне өтіңіз.
1. **Топтар** қойындысына өтіңіз.
1. Куәліктер федерациясы бапталатын жоба атауын басыңыз.
1. Active Directory-де пайдаланатын топтарды қосыңыз:

    1. **Қосу** түймесін басыңыз. Егер бетте бұрыннан жасалған топтар болса, **Топ қосу** түймесін басыңыз.
    1. Топты баптаңыз:

        - **Топ атауы**: пайдаланушы мүше болып табылатын Active Directory тобының атауын көрсетіңіз. Атауы бұрын бапталған AD FS ережелеріндегі **Outgoing claim value** өрісімен сәйкес келуі тиіс.
        - **Рұқсаттар**:
            - Бір жоба шеңберінде топ пен рөлдерді байланыстыру үшін **Жоба** таңдаңыз. Әртүрлі жобаларда бір топты әртүрлі рөлдермен байланыстыруға болады, бұл федеративті пайдаланушының жобаларға қол жеткізу деңгейін шектеуге мүмкіндік береді.
            - Бір иенің барлық жобаларында топ пен рөлдерді байланыстырып, федеративті пайдаланушыға оларға бірдей қол жеткізу деңгейін беру үшін **Домен** таңдаңыз. **Домен** рұқсаты тек жоба иесіне қолжетімді.
        - **Топ рөлдері**: жасалатын топқа арналған қол жеткізу матрицаңызға сәйкес келетін [рөлдерді VK Cloud](/kz/access/iam/concepts/rolesandpermissions) таңдаңыз.

    1. **Қосу** түймесін басыңыз.

## 4. Федерация арқылы кіру мүмкіндігін тексеріңіз {params[number=1.5;position=prefix;anchor=iam-ad-fim-check]}

1. VK Cloud аккаунтына [өтіңіз](https://cloud.vk.kz/account).
1. **Куәліктер федерациясы** бөліміне өтіп, **Федерациялар** қойындысын ашыңыз.
1. **Федеративті пайдаланушыларға арналған кіру URL** параметрінің мәнін көшіріп алыңыз.
1. Алынған URL мекенжайын браузер жолына қойыңыз. Сіз AD FS аутентификация бетіне қайта бағытталасыз.
1. Өз корпоративтік аутентификация деректеріңізді енгізіңіз. Сәтті авторизациядан кейін VK Cloud жеке кабинетінің басты бетіне қайта бағытталасыз.
1. VK Cloud пайдаланушысына автоматты түрде тағайындалған рөл [топты қосу](#iam-ad-fim-connect) кезінде таңдалған рөлге сәйкес келетінін тексеріңіз.

<warn>



Active Directory VK Cloud жүйесімен автоматты түрде синхрондалмайды. Пайдаланушы Active Directory-де бұғатталғаннан кейін оны VK Cloud жеке кабинетінде жобалардан [жойыңыз](/kz/access/iam/instructions/access-manage#iam-access-manage-delete-user).

</warn>
