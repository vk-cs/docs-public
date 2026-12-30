# Ошибка при привязке порта {params[number=1;position=prefix;anchor=vnet-port-still-in-use]}

Ошибка `Port is still in use` означает, что порт все еще привязан к удаленной ВМ или другому ресурсу.  

### Решение {params[anchor=vnet-port-still-in-use-resolve]}

1. [Удалите](../../../../networks/vnet/instructions/ports#vnet-ports-delete) порт вручную.
1. Если порт не удаляется, возможно, он используется Floating IP-адресом. [Отвяжите](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) его перед удалением порта.

Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts).

