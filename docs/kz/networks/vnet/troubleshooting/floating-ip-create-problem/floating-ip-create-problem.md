# Floating IP-мекенжайын жобаға қосу мүмкін емес {params[number=1;position=prefix;anchor=vnet-floating-ip-create-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Floating IP-мекенжайын қосу кезінде қате пайда болады.

Мүмкін себептер:

- жобаның сыртқы IP-мекенжайлар санына арналған [квота](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-subnets-ips) таусылып қалған;
- [сыртқы желіде](../../concepts/net-types#vnet-net-types-external-net), мекенжайлар бөлінетін желіде, бос мекенжайлар жоқ.

## Шешім {params[number=1.1;position=prefix;anchor=vnet-floating-ip-create-problem-resolve]}

1. Жобаның мекенжайлар санына арналған квоталарын тексеріңіз.

   Егер квота таусылған болса, [техникалық қолдау көрсету](/kz/contacts) қызметіне оны ұлғайтуға сұраныс жіберіңіз.

1. Егер квота таусылмаған, бірақ қата сақталса, мекенжайдың сыртқы желі пулынан бөлінетінін тексеріңіз:

   ```console
   openstack floating ip create <СЫРТҚЫ_ЖЕЛІ_АТАУЫ_НЕМЕСЕ_ID>
   ```

   Егер мекенжай бөлінбесе, команда қатемен аяқталады. [Техникалық қолдау көрсету](/kz/contacts) қызметіне хабарласып, сыртқы желінің атауын және қате мәтінін көрсетіңіз.