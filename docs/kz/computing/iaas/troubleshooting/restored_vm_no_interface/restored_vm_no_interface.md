# ВМ интерфейсі бапталмаған {params[number=1;position=prefix;anchor=iaas-restored-vm-no-interface]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Резервтік көшірмеден қалпына келтірілген ВМ-де интерфейстер бапталмаған.

### Шешім {params[anchor=iaas-restored-vm-no-interface-decision]}

Резервтік көшірмеден қалпына келтіргеннен кейін ВМ операциялық жүйесіндегі интерфейс баптауларын [тексеріп, қажет болса түзетіңіз](/kz/computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-settings-check). ВМ-нің ішкі және сыртқы мекенжайларының баптаулары [жеке кабинеттегі](https://kz.cloud.vk.kz/app/) баптауларға сәйкес келуі керек.

<info>


Сыртқы IP болуы тиіс барлық ВМ-ді қосу үшін [Floating IP мекенжайларын](/kz/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) пайдаланыңыз. Егер ВМ жойылса немесе оны қайта құру қажет болса, Floating IP мекенжайы жобада қалады және оны қалпына келтірілген ВМ-ге тағайындауға болады.

</info>
