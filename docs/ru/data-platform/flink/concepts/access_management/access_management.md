# {heading(Управление доступом в VK Private Cloud)[id=flink-concepts-iam]}

{ifdef(public)}
{include(/ru/_includes/_dp-unavailable.md)}
{/ifdef}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_intro]}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_roles]}

## {heading(Пример ролевой модели)[id=flink-concepts-iam-example]}

{note:info}
Роли и разрешения могут назначать только участники проекта с ролями `Владелец проекта` и `Совладелец проекта`. Подробнее — в документе Руководство администратора {var(cloud)} в разделе [Предоставление доступа к проекту](https://cloud.vk.ru/docs/on-premises/private-cloud/ru/4_3/admin-guide/users_and_access_control/access_management/project).
{/note}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_observer]}

### {heading(Полный доступ)[id=flink-concepts-iam-example-full-access]}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_full_desc]}

{cut(Полный список разрешений, доступных в Managed Flink)}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_backups_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_install]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_uninstall]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_update]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_install]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_uninstall]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_innerips_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_audit]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_create]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_delete]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_maintenance]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_scaledisk]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_updateinfo]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_versionupdate]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_logs_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_monitoring_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_create]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_delete]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_update]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_viewhistory]}

{/cut}

### {heading(Администрирование инфраструктуры)[id=flink-concepts-iam-example-admin]}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_infra_desc]}

{cut(Список разрешений для администрирования инфраструктуры Managed Flink)}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_backups_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_install]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_uninstall]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_update]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_install]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_uninstall]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_innerips_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_audit]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_maintenance]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_scaledisk]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_updateinfo]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_versionupdate]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_logs_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_monitoring_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_change]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_create]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_delete]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_update]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_viewhistory]}

{/cut}

### {heading(Использование сервиса)[id=flink-concepts-iam-example-usage]}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_usage_desc]}

{cut(Список разрешений для использования сервиса Managed Flink)}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_connections_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_extensions_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_monitoring_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_list]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_settings_viewhistory]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_list]}

{/cut}

### {heading(Аудит безопасности)[id=flink-concepts-iam-example-security-audit]}

{include(../../../_includes/_access_management.md)[tags=dp_private_access_audit_desc]}

{cut(Список разрешений для аудита безопасности Managed Flink)}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_instances_audit]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_logs_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_monitoring_view]}

{include(../../../_includes/_iam_dp_private.md)[tags=dp_flinkatom_users_list]}

{/cut}