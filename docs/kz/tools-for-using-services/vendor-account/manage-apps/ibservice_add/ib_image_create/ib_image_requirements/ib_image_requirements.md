# Сервис образына қойылатын талаптар {params[number=1;position=prefix;anchor=ib_image_requirements]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сервис образында келесі бағдарламалық пакеттер болуы керек:

* [Cloud-init](https://cloudinit.readthedocs.io/en/latest/) — бұлтты платформада ВМ баптауға мүмкіндік береді.
* Егер агент пайдаланылса (толығырақ — [Агент](../../../ibservice_add/ib_image_create/ib_image_agent#ib_image_agent) бөлімінде):

   * Curl — агентті жүктеуді инициализациялауға мүмкіндік береді.
   * Systemd — агентті іске қосуға және оның жұмысқа қабілеттілігін бақылауға мүмкіндік береді.

* Qemu-guest-agent — бұлтты платформаның ЖК арқылы ВМ үшін пароль орнатуға мүмкіндік береді (толығырақ — [ВМ басқару](/kz/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-password) бөлімінде).
