# Ошибка Cannot continue with installation {params[number=1;position=prefix;anchor=iaas-error-cannot-continue-with-installation]}

При попытке создать ВМ появляется сообщение `Cannot continue with installation, no valid storage devices detected`.

Ошибка связана с тем, что в установочном образе нет драйверов для дискового контроллера VirtIO. 

### Решение {params[anchor=iaas-error-cannot-continue-with-installation-decision]}

Добавьте драйверы VirtIO в установочный образ.
