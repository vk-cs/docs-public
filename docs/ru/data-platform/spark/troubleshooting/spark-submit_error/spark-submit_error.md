# {heading(Ошибка при работе со скриптом spark-submit)[id=spark-submit_error]}

{ifdef(public)}
{include(/ru/_includes/_dp-unavailable.md)}
{/ifdef}

## {heading(Проблема)[id=spark-submit_error_problem]}

Не работает запуск Spark-задач с помощью скрипта `spark-submit`. 

Проблема возникает, потому что Managed Spark разворачивается на кластерах Kubernetes с помощью Spark Operator. Такая схема не предполагает наличие master-узла Spark, поэтому к Spark нельзя подключиться с помощью `SparkSession`.

## {heading(Решение)[id=spark-submit_error_solving]}

Используйте для работы с Managed Spark манифест Spark-задач и специальный клиент `mlplatform_client`. Подробнее о работе с клиентом в инструкции {linkto(../../instructions/run_jobs_example#run_jobs_install_client)[text=Пример создания и запуска Spark-задачи]}.