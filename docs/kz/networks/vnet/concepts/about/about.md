# {heading(Сервис туралы)[id=vnet-about]}

{include(/kz/_includes/_translated_by_ai.md)}

Cloud Networks сервисі таңдалған {linkto(../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects)[text=жоба]} және {linkto(../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=аймақ]} {var(cloud)} шеңберінде желілік өзара әрекеттесуді қамтамасыз етеді:

- Желілер мен ішкі желілерді құру. Ішкі желілер интернетте бағдарланбайтын жеке IP-адрестерді пайдаланады.

- {var(cloud)} сервистерін желілер мен ішкі желілерге қосу.

  Желіге жеке сервистің бөліктері де (мысалы, дерекқор кластерінің түйіндері), тұтас сервистер де қосылады (мысалы, дерекқор кластеры виртуалды машинамен өзара әрекеттесе алады).

  Мысалы, құрылған желілер мен ішкі желілердің үстінде [DNS сервисі](../../../dns) жұмыс істейді.

- Желілер мен ішкі желілердің үстінде мыналарды баптау мүмкіндігі:

  - {linkto(../../../../networks/vnet/concepts/router#vnet-router)[text=Маршрутизаторлар]} ішкі желілерді бір-бірімен байланыстыру үшін.

    Олардың көмегімен тек {var(cloud)} ішкі желілерін ғана емес, {var(cloud)} ішкі желілерін қашықтағы алаңдағы ішкі желілермен де байланыстыруға болады.

  - {linkto(../../../../networks/balancing/concepts/load-balancer#balancing-load-balancer)[text=Жүктеме теңгергіштері]} {var(cloud)} сервистерінің бірнеше данасына кіріс трафигін тарату үшін.
  - {linkto(../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups)[text=Қауіпсіздік топтары]} {var(cloud)} белгілі бір сервистеріне трафикті шектеу ережелерімен.
  - {linkto(../../../../networks/vnet/concepts/vpn#vnet-vpn)[text=VPN]} {var(cloud)} ішкі желілерін клиенттік ішкі желілермен байланыстыру үшін.

## {heading(Әрі қарай не істеу керек)[id=vnet-about-next]}

- {linkto(../../../../networks/vnet/concepts/sdn#vnet-sdn)[text=Сервистің SDN-імен танысыңыз]}.
- {linkto(../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet)[text=Желілік адрестеу және интернетке қол жеткізуді ұйымдастыру қағидаларымен танысыңыз]}.
