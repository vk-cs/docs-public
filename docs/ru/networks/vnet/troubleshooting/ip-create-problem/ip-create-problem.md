# Ограничена выдача Floating IP-адресов в конкретной подсети {params[number=1;position=prefix;anchor=vnet-ip-create-problem]}

Выдача публичных IP-адресов производится из общих пулов платформы. Проблема возникает, если в конкретной подсети закончились свободные адреса.

### Решение {params[anchor=vnet-ip-create-problem-resolve]}

Попробуйте создать Floating IP-адрес в другой [зоне доступности](../../../../start/concepts/architecture#architecture-az) или обратитесь в [техническую поддержку](/ru/contacts) для расширения квоты или пула адресов.

