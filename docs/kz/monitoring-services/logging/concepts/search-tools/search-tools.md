# Іздеу сұрауларының тілі {params[number=1;position=prefix;anchor=logging-search-tools]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Іздеу сұрауларының тілі мыналарға мүмкіндік береді:

- бір немесе бірнеше сүзгілеу өрнегі бойынша іздеу жасауға;
- логикалық операциялар мен салыстыру операцияларын қолдануға.

Логтарды сүзгілеу үшін іздеу жолағындағы сүзгі параметрлерін пайдаланыңыз.


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 28.5715%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Пішім</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Мысал</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "значение"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарламаларында берілген мәндер бар жазбаларды іздеу. Әдепкі параметр болып табылады, сұрауда оны көрсетпеуге болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "Hello world!"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <ОПЕРАТОР_СРАВНЕНИЯ> "<ЗНАЧЕНИЕ>"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Берілген уақыт аралығында жіберілген жазбаларды іздеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2022-04-10T00:00:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level <ОПЕРАТОР_СРАВНЕНИЯ> <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Берілген логтау деңгейлері бар жазбаларды іздеу. Қолжетімді логтау деңгейлері — `DEBUG`, `INFO`, `WARN`, `ERROR`, `CRITICAL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level = INFO`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload` ішінде берілген мәндер бар жазбалар мәтіні бойынша іздеу. `json_payload` орнына `payload` қысқартуын пайдалануға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: warning`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.field.search`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.<ӨРІС>: <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload` элементтері бойынша жазбаларды лексикографиялық іздеу. Егер түбірлік ағаш элементі параметрлердің ешқайсысымен сәйкес келмесе, `json_payload` префиксін көрсетпеуге болады. `json_payload` орнына `payload` қысқартуын пайдалануға болады.

`json_payload` ішінде элементтің бар-жоғын `EXISTS: json_payload.result EXISTS` операторы арқылы тексеруге болады. Мұндай сүзгі `json_payload` ішінде `result` элементі бар жазбаларды көрсетеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.status: created`</p></td>
</tr>
</tbody>
</table>

Журналдағы жазбалар тізімін сүзгілеу үшін іздеу жолағында `<ИМЯ_ПАРАМЕТРА>`/`<ЗНАЧЕНИЕ_ПАРАМЕТРА>` жұптарын пайдаланыңыз. 

<info>


Егер іздеу жолағына параметр атауынсыз тек параметр мәні енгізілсе, жазбалар осы мәннің `message` параметріне енуі бойынша сүзіледі.

</info>


## Іздеу ерекшеліктері {params[number=1.1;position=prefix;anchor=logging-search-tools-prop]}

1. Іздеу жолындағы `"`, `'` және `＼` таңбалары `＼` көмегімен экрандалады.
1. Мәнді тырнақшаға алмауға болады, егер ол:

    - латын әліпбиінің әрпінен басталып, тек латын әліпбиінің әріптерін, цифрларды және астын сызу таңбаларын қамтыса;
    - таңбасыз бүтін сан болса.

1. Уақыт мәндерінің пішімі: [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).


## Салыстыру операторлары {params[number=1.2;position=prefix;anchor=logging-search-tools-operators]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Мысал</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message="ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тең емес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message<>"ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Артық</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level > DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Аз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level < DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Артық немесе тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аз немесе тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`:`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
</tbody>
</table>

## Логикалық операторлар {params[number=1.3;position=prefix;anchor=logging-search-tools-filters]}

Бір сүзгіде бірнеше шартты логикалық операторлардың көмегімен біріктіруге болады.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Мысал</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AND`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Барлық шарттарды қанағаттандырады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`service_id=databases AND severity=ERROR`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кемінде бір шартты қанағаттандырады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=ERROR OR status.code=500`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы шартты қанағаттандырмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT message: hello`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`EXIST`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жазба осы параметрді қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata.email EXIST`</p></td>
</tr>
</tbody>
</table>

## Есептеу тәртібі {params[number=1.4;position=prefix;anchor=logging-search-tools-order]}

Белгілі бір есептеу тәртібін беру үшін жақшаларды пайдаланыңыз, мысалы:

```sql
ПАРАМЕТР_1: "ЗНАЧЕНИЕ_1" AND (ПАРАМЕТР_2 = "ЗНАЧЕНИЕ_2" OR ПАРАМЕТР_3 "ЗНАЧЕНИЕ_3")
```
Бұл мысалда `ПАРАМЕТР_1` параметрі `"ЗНАЧЕНИЕ_1"` ішкіжолын қамтитын және екі шарттың кемінде бірі орындалатын жазбалар табылады:

- `ПАРАМЕТР_2` параметрінің мәні `"ЗНАЧЕНИЕ_2"` мәніне тең.
- `ПАРАМЕТР_3` параметрінің мәні лексикографиялық мағынада `"ЗНАЧЕНИЕ_3"` мәнінен кіші.


