# События компонентов Neutron и Sprut {params[number=1;position=prefix;anchor=event-log-network]}

События, которые [сервис виртуальных сетей](../../../../../networks/vnet#vnet) передает в Cloud Audit:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана подсеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена подсеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена подсеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-firewall-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-firewall-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-firewall-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-firewall-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-firewall-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-firewall-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-firewall-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-firewall-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено правило файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-firewall-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило файервола</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`insert-rule-into-firewall-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В политику файервола добавлено правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-rule-from-firewall-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Из политики файервола удалено правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило группы безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило группы безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-firewall`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан файервол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-firewall`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен файервол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-firewall`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален файервол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vlan-transparent-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана прозрачная VLAN-сеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан пул балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer-vip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан виртуальный IP-адрес балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен виртуальный IP-адрес балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-vip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален виртуальный IP-адрес балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан объект балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен объект балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален объект балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан объект мониторинга балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`associate-health-monitor-with-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект мониторинга подключен к пулу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disassociate-health-monitor-from-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект мониторинга отключен от пула</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quota-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты для проекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-quota-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Перезагружены квоты для проекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-member-to-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В пул добавлен объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-pool-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен объект пула</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-member-from-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Из пула удален объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-trunk`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана магистраль</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-subports-to-trunk`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В магистраль добавлен субпорт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-subports-from-trunk`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Из магистрали удален субпорт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-trunk`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена магистраль</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-trunk`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена магистраль</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-bandwidth-limit-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено правило ограничения пропускной способности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-bandwidth-limit-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило ограничения пропускной способности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-qos-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dscp-marking-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано DSCP-правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dscp-marking-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено DSCP-правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dscp-marking-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено DSCP-правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-bandwidth-limit-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано ограничение пропускной способности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен Floating IP-адрес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален Floating IP-адрес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`associate-flavor-with-service-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шаблон конфигурации ВМ подключен к сервисной учетной записи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disassociate-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шаблон конфигурации ВМ отключен от сервисной учетной записи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-service-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана сервисная учетная запись</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-service-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена сервисная учетная запись</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-service-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена сервисная учетная запись</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-ike-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика IKE</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-ike-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика IKE</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-ike-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика IKE</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-ipsec-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика IPsec</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-ipsec-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика IPsec</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-ipsec-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика IPsec</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-ipsec-connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано IPsec-соединение</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-ipsec-connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено IPsec-соединение</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-ipsec-connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено IPsec-соединение</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vpn-endpoint-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа эндпоинтов VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vpn-endpoint-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа эндпоинтов VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-vpn-endpoint-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа эндпоинтов VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vpn-service`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан сервис VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vpn-service`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен сервис VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-vpn-service`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален сервис VPN</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-segment`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан сегмент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-segment`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен сегмент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-segment`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален сегмент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан маршрутизатор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен маршрутизатор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален маршрутизатор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-interface-to-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавлен интерфейс маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-interface-from-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален интерфейс маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана сеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена сеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена сеть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавлен тег</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тег</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`replace-all-tags`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Заменены все теги</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-all-tags`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены все теги</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-subnet-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан пул подсети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-subnet-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен пул подсети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-subnet-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален пул подсети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан порт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен порт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален порт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-metering-label`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана метка измерения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-metering-label`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена метка измерения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-metering-label-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило для метки измерения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-metering-label-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило для метки измерения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-rbac-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика RBAC (управление доступом на основе ролей)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-rbac-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика RBAC</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-rbac-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика RBAC</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-agent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен сетевой агент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-agent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален сетевой агент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-agent-dhcp-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавлена сеть в DHCP-агент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-agent-dhcp-network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена сеть из DHCP-агента

<!-- direct_connect actions --></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан [продвинутый маршрутизатор](../../../../../networks/vnet/concepts/router#vnet-router-advanced)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен продвинутый маршрутизатор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален продвинутый маршрутизатор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан интерфейс продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен интерфейс продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален интерфейс продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-bgp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан [BGP-ресурс](../../../../../networks/vnet/instructions/advanced-router/manage-bgp#vnet-manage-bgp-add) на продвинутом маршрутизаторе</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-bgp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен BGP-ресурс на продвинутом маршрутизаторе</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-bgp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален BGP-ресурс на продвинутом маршрутизаторе</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-static-route`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан статический маршрут через [сеть Direct Connect](../../../../../networks/directconnect#directconnect)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-static-route`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен статический маршрут через сеть Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-static-route`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален статический маршрут через сеть Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-bgp-neighbor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано BGP-соседство для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-bgp-neighbor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено BGP-соседство для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-bgp-neighbor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено BGP-соседство для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-bgp-static-announce`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан BGP-анонс статического маршрута</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-bgp-static-announce`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен BGP-анонс статического маршрута</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-bgp-static-announce`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален BGP-анонс статического маршрута</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-vrrp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Настроен протокол VRRP для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-vrrp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены настройки протокола VRRP для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-vrrp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены настройки протокола VRRP для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-vrrp-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан интерфейс, через который работает VRRP сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-vrrp-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен интерфейс, через который работает VRRP сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-vrrp-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален интерфейс, через который работает VRRP сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-vrrp-address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан виртуальный IP-адрес VRRP-протокола сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-vrrp-address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен виртуальный IP-адрес VRRP-протокола сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-vrrp-address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален виртуальный IP-адрес VRRP-протокола сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-conntrack-helper`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан модуль отслеживания подключений (Conntrack Helper) для продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-conntrack-helper`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен модуль отслеживания подключений для продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-conntrack-helper`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален модуль отслеживания подключений для продвинутого маршрутизатора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-dc-ip-port-forwarding`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило перенаправления портов для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-dc-ip-port-forwarding`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено правило перенаправления портов для сети Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-dc-ip-port-forwarding`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило перенаправления портов для сети Direct Connect

<!--  anycastips--></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-anycastips`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан [Anycast IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-anycast-ip)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-anycastips`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен Anycast IP-адрес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-anycastips`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален Anycast IP-адрес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`associate-anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана привязка для Anycast IP-адреса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disassociate-anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена привязка для Anycast IP-адреса</p></td>
</tr>
</tbody>
</table>
