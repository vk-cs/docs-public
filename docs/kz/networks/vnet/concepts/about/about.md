# Сервис туралы {params[number=1;position=prefix;anchor=vnet-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Networks сервисі таңдалған [жоба](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) және [аймақ](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) VK Cloud шеңберінде желілік өзара әрекеттесуді қамтамасыз етеді:

- Желілер мен ішкі желілерді құру. Ішкі желілер интернетте бағдарланбайтын жеке IP-адрестерді пайдаланады.

- VK Cloud сервистерін желілер мен ішкі желілерге қосу.

  Желіге жеке сервистің бөліктері де (мысалы, дерекқор кластерінің түйіндері), тұтас сервистер де қосылады (мысалы, дерекқор кластеры виртуалды машинамен өзара әрекеттесе алады).

  Мысалы, құрылған желілер мен ішкі желілердің үстінде [DNS сервисі](../../../dns) жұмыс істейді.

- Желілер мен ішкі желілердің үстінде мыналарды баптау мүмкіндігі:

  - [Маршрутизаторлар](../../../../networks/vnet/concepts/router#vnet-router) ішкі желілерді бір-бірімен байланыстыру үшін.

    Олардың көмегімен тек VK Cloud ішкі желілерін ғана емес, VK Cloud ішкі желілерін қашықтағы алаңдағы ішкі желілермен де байланыстыруға болады.

  - [Жүктеме теңгергіштері](../../../../networks/balancing/concepts/about#balancing-load-balancer) VK Cloud сервистерінің бірнеше данасына кіріс трафигін тарату үшін.
  - [Қауіпсіздік топтары](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) VK Cloud белгілі бір сервистеріне трафикті шектеу ережелерімен.
  - [VPN](../../../../networks/vnet/concepts/vpn#vnet-vpn) VK Cloud ішкі желілерін клиенттік ішкі желілермен байланыстыру үшін.

## Әрі қарай не істеу керек {params[number=1.1;position=prefix;anchor=vnet-about-next]}

- [Сервистің SDN-імен танысыңыз](../../../../networks/vnet/concepts/sdn#vnet-sdn).
- [Желілік адрестеу және интернетке қол жеткізуді ұйымдастыру қағидаларымен танысыңыз](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet).
