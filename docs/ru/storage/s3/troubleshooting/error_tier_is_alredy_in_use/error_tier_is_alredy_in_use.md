# Ошибка при интеграции с VK Object Storage {params[number=1;position=prefix;anchor=s3-error-tier-is-alredy-in-use]}

При интеграции с хранилищем VK Object Storage в MinIO появляется сообщение `Tier is already in use`.

Это означает, что конфигурация для удаленного хранилища S3 (remote tier) уже существует.

### Решение {params[anchor=s3-error-tier-is-alredy-in-use-resolve]}

Удалите существующую конфигурацию в MinIO перед созданием новой.