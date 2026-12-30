# vGPU бар ВМ-дегі 12 кодымен бейнеадаптер қатесі {params[number=1;position=prefix;anchor=iaas-vgpu-windows-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жеке образдан жиналған [vGPU](../../../../computing/gpu/concepts/vgpu#gpu-vgpu) және Windows ОЖ бар ВМ-де құрылғылар диспетчерінде бейнеадаптер сипаттарында қате көрсетіледі:

```plaintext
Бұл құрылғының жұмыс істеуі үшін бос ресурстар жеткіліксіз (Код 12)
```

Мәселе образда `hw_video_model=none` [метатегі](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata) орнатылмаған жағдайда туындайды. Бұл жағдайда гипервизор ВМ үшін ресурстарды бөлу кезінде vGPU бейнеадаптерімен қақтығысатын кіріктірілген бейнеадаптерді қосымша эмуляциялайды. Қақтығыс салдарынан vGPU драйвері дұрыс инициализациялана алмайды.

### Шешім {params[anchor=iaas-vgpu-windows-problem-decision]}

Жасалған ВМ үшін метатегті өзгерту мүмкін емес. ВМ-ді метатегі орнатылған образдан қайта жасау керек.

1. ВМ жиналған образға метатегті [орнатыңыз](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata-install):

   ```console
   openstack image set --property hw_video_model=none <ОБРАЗ_ID>
   ```

1. ВМ-ді жаңартылған образдан қайта [жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create).
