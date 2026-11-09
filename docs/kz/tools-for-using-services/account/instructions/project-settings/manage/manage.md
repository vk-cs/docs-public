# {heading(Жобаны басқару)[id=tools-account-project-manage]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

{ifdef(public,private,private-pg,private-pdf,private-pg-pdf)}
## {heading(Жобаны таңдау)[id=tools-account-project-select]}

1. {ifndef(public)}{linkto(../../lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifndef} {ifndef(private,private-pg,private-pdf,private-pg-pdf)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifndef} {var(cloud)} жеке кабинетіне.
1. Жеке кабинеттің жоғарғы жағындағы {linkto(../../../concepts/projects#tools-account-concepts-projects)[text=жоба]} атауын басыңыз.

   Сіз қатысушы болып табылатын жобалардың тізімі ашылады.

1. Жобаны таңдаңыз. Егер {var(cloud)} ішінде бесден көп жоба болса, мыналарды пайдаланыңыз:

   * жоба идентификаторы немесе атауы бойынша іздеу;
   * пайдаланушы рөлдері бойынша сүзгі.
{/ifdef}

## {heading(Жоба идентификаторын алу)[id=project-pid-view]}

{include(../../../../../_includes/_project_pid_common.md)}

Жоба идентификаторын алу үшін:

{ifdef(public)}
{tabs}

{tab(Жеке кабинет)}
{/ifdef}

{include(../../../../../_includes/_project_pid_tab_lk.md)}

{ifdef(public)}
{/tab}

{tab({var(cloud)} Аккаунт)}

{include(../../../../../_includes/_project_pid_tab_account.md)}

{/tab}

{/tabs}
{/ifdef}

## {heading(Жоба атауын өзгерту)[id=project-name-edit]}

Жоба атауын жобаның өмірлік циклінің кез келген кезеңінде өзгертуге болады.

{ifdef(public)}
{tabs}

{tab(Жеке кабинет)}
{/ifdef}

{include(../../../../../_includes/_project_rename_tab_lk.md)}

{ifdef(public)}
{/tab}

{tab({var(cloud)} Аккаунт)}

{include(../../../../../_includes/_project_rename_tab_account.md)}

{/tab}

{/tabs}
{/ifdef}

{include(../../../../../_includes/_project_rename_common.md)}

{ifdef(public)}

## {heading(Жоба иесін ауыстыру)[id=project-owner-edit]}

Жобаның тек бір ғана иесі болуы мүмкін. Басқа пайдаланушыны ие етіп тағайындағаннан кейін сіз онымен {linkto(../../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions)[text=рөлдермен ауысасыз]}.

Жеңілдікті ауыстырмас бұң алдын, жаңа ие {linkto(../../../../../access/iam/instructions/access-manage#iam-access-manage)[text=қатысушылар тізіміне қосылғанын]} және шақыруды қабылдағанын тексеріңіз: тізімде оның белсендіру күйі **Иә** болуы керек.

Қажет болса, жобадан төлем картасын [техникалық қолдауға](/kz/contacts) жүгініп ажыратыңыз.

{note:info}
Иені ауыстыру жобаның балансының кез келген күйінде мүмкін.
{/note}

Жоба иесін ауыстыру үшін:

{tabs}

{tab(Жеке кабинет)}

1. {var(cloud)} жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).

1. Ағымдағы жоба иесі атынан [техникалық қолдауға](/kz/contacts) жүгініп, мыналарды көрсетіңіз:

   - жобаның {linkto(#project-pid-view)[text=идентификаторын]} (PID);
   - жаңа иенің поштасын.

1. Жоба иесі өзгергенін тексеріңіз. Ол үшін {linkto(../../../../../access/iam/instructions/access-manage#iam-access-manage-view-user)[text=қатысушылар тізімін ашып]}, **Жоба иесі** рөлі жаңа иеге тағайындалғанын тексеріңіз. Егер жаңа иенің суперәкімші, жоба әкімшісі немесе пайдаланушылар әкімшісі (IAM) рөлі болса, ол өз рөлін және сіздің рөліңізді осы тәсілмен тексере алады.

{/tab}

{/tabs}

Жаңа иеге, егер жобада байланыстырылған карта болмаса, {linkto(../../../../../intro/billing/instructions/add-card#billing-add-card-bind)[text=төлем картасын байланыстыру}] және {linkto(../../../../../intro/onboarding/account/create-account#onboarding-create-account-confirm-phone)[text=телефон нөмірін растау]} қажет болуы мүмкін.

{/ifdef}

## {heading(Жобаны консервациялау)[id=project-freeze]}

Егер жобадағы жұмысты тоқтатқыңыз келсе, қаражат есептен шығаруды тоқтату үшін жобаны консервациялаңыз.{ifdef(public)} Егер жоба минусқа кетсе, ол нысандар мен деректерді кейіннен жоюмен {linkto(../../../concepts/projects#projects-auto-freeze)[text=мұздатылады]}.{/ifdef}

Жобаны консервациялау үшін:

{ifdef(public)}
{tabs}

{tab(Жеке кабинет)}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) {var(cloud)} жеке кабинетына.
{/ifdef}

1. Жобадан қандай деректерді сақтағыңыз келетінін анықтаңыз:

   1. Жеке кабинет бетінің жоғарғы жағындағы пайдаланушы атауын басып, **Баланс және төлемдер** тармағын таңдаңыз.
   1. Деректер сақталатын нысандарды және олардың құнын көру үшін әр сервистің мазмұнын ашыңыз.

1. Деректерін сақтағыңыз келетін барлық виртуалды машиналарды тоқтатыңыз.
1. Барлық қажетті деректерді тасымалдаңыз немесе көшіріңіз.

   Мысалы, алдыңғы қадамда тоқтатылған виртуалды машиналардың дискілерінің бейнелерін {linkto(../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-create)[text=жасаңыз]} және {linkto(../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-export)[text=экспорттаңыз]}.

1. Тарифтенетін немесе диск кеңістігін алатын барлық нысандарды жойыңыз — Floating IP-адрестер, дискілер, {ifdef(public)}бакеттер, {/ifdef}жүктеме балансирлеушілер және басқалары.

   Мұндай нысандардың толық тізімі — сонымен қатар **Баланс және төлемдер** бетінде.

   Виртуалды машиналардың жүктеме дискілерін бөлек жоюға болмайтындықтан, виртуалды машиналарды {linkto(../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete)[text=жойыңыз]}.

   Ресурстарды тұтынмайтын нысандарды — мысалы, желілер мен подсеттерді — жобада қалдыруға болады.

{ifdef(public)}
{/tab}
{/tabs} 
{/ifdef}

Сақталған деректерді жүктеп, инфрақұрылымды қалпына келтіру арқылы жобаны кез келген уақыт өткен соң қайта іске қоса аласыз.

{ifdef(public)}

## {heading(Жоба қызметтерінің бағаларын көру)[id=project-prices-view]}

{include(/kz/_includes/_project_prices.md)[tags=prices]}

## {heading(Жобаның SDN көрінісі)[id=project-sdn-view]}

{tabs}

{tab(Жеке кабинет)}

1. {var(cloud)} жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Жоба параметрлерін келесі тәсілдердің бірімен ашыңыз:

   - Жеке кабинеттің жоғарғы жағындағы жоба атауын басыңыз. Қажетті жоба үшін ![more-icon](../../../../../assets/more-icon.svg "inline") басып, **Жоба параметрлері** тармағын таңдаңыз.
   - Жеке кабинеттің жоғарғы жағындағы пайдаланушы атауын басып, **Жоба параметрлері** тармағын таңдаңыз.

1. **Виртуалды желілер** қойыншасына өтіңіз.

Қойыншада әдепкі SDN және қосылған болса, жобаның қосымша {linkto(../../../../../networks/vnet/concepts/sdn#vnet-sdn)[text=SDN]} көрсетіледі. Жобада тек SDN Neutron қолданылса, SDN Sprut қосу үшін [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.

{/tab}

{/tabs}

{/ifdef}

## {heading(Жобаны жою)[id=project-delete]}

{ifdef(public)}
Жобаны жою теріс баланс кезінде де мүмкін.

Жобаны жою үшін:

{tabs}

{tab(Жеке кабинет)}

1. {var(cloud)} жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Жобадан барлық қажетті деректерді ауыстырғаныңызға көз жеткізіңіз.
1. Жоба иесі атынан [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініп, көрсетіңіз:

   - {linkto(#project-pid-view)[text=идентификатор]} (PID);
   - жойылатын жобаның {linkto(../../../concepts/regions#tools-account-concepts-regions)[text=өңірі]}.
1. (Заңды тұлғалар үшін) Қандай кезеңге {linkto(../../../../../intro/billing/concepts/report#billing-report-legal-entities)[text=есептік құжаттар]} қажет екенін көрсетіңіз.

    Жоюды растау үшін сізбен байланысқа шығады.

{/tab}

{/tabs}

{/ifdef}

{ifndef(public)}
1. Байланған автоматты төлем тәсілдерінің жоқтығына көз жеткізіңіз.
1. Барлық қажетті деректер жобадан экспортталғанын тексеріңіз.
1. Жобаны жою туралы өтінішпен жоба иесі атынан {var(cloud)} әкімшісіне жүгініңіз.
{/ifndef}

{note:err}
Расталғаннан кейін жоба және оның деректері қалпына келтіру мүмкіндігі жоқ күйде жойылады.
{/note}