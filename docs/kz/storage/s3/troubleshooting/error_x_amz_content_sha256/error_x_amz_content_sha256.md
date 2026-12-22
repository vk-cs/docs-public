# AWS CLI v2 жұмысы кезіндегі x-amz-content-sha256 қатесі {params[number=1;position=prefix;anchor=s3-error-x-amz-content-sha256]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Объектті сақтаумен жұмыс істеу кезінде `x-amz-content-sha256 must be UNSIGNED-PAYLOAD` хабарламасы пайда болады.

Бұл AWS CLI 2-нұсқасы қолданылатындығынан болуы мүмкін.

### Шешу {params[anchor=s3-error-x-amz-content-sha256-resolve]}

Командаңызға `--no-sign-request` жалаушасын қосыңыз немесе AWS CLI профилін SigV2 (2-нұсқа) қолтаңбасын пайдалану үшін баптаңыз.