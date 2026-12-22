# VK Object Storage интеграциясындағы қате {params[number=1;position=prefix;anchor=s3-error-tier-is-alredy-in-use]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage қоймасымен интеграция кезінде MinIO-да `Tier is already in use` хабарламасы пайда болады.

Бұл S3 қашықтан қоймасына (remote tier) арналған конфигурацияның бұрыннан бар екенін білдіреді.

### Шешім {params[anchor=s3-error-tier-is-alredy-in-use-resolve]}

Жаңа конфигурацияны құрмас бұрын MinIO-дағы бар конфигурацияны жойыңыз.