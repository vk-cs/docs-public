# AWS CLI орнату {params[number=1;position=prefix;anchor=tools-cli-aws]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

AWS пәрмен жолы интерфейсі (AWS CLI) VK Cloud сервистерімен консоль арқылы жұмыс істеуге мүмкіндік береді.

AWS CLI екі нұсқада қолжетімді:

- 2.X нұсқасы — ағымдағы жалпыға қолжетімді нұсқа, осы нұсқаны пайдалану ұсынылады.
- 1.X нұсқасы — кері үйлесімдікті қамтамасыз ету үшін қолжетімді алдыңғы нұсқа.

<info>


VK Object Storage сервисі келесі AWS CLI нұсқаларын қолдайды: 1.36.40 және одан төмен, 2.22.35 және одан төмен.

</info>

AWS CLI пәрмендер жиыны мен қосымша баптаулар туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/index.html) қолжетімді.

## 1. AWS клиентін орнатыңыз {params[number=1.1;position=prefix;anchor=aws-install]}

<tabs>
<tablist>
<tab>Linux</tab>
<tab>macOS</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>


Талаптар:

- CentOS, Fedora, Ubuntu, Amazon Linux 1, Amazon Linux 2 and Linux ARM дистрибутивтерінің 64-разрядты нұсқалары;
- жүктелген пакетті тарқату мүмкіндігі: `unzip` пәрмені немесе ұқсас;
- `glibc`, `groff` және `less` пакеттері орнатылып, қолжетімді болуы тиіс.

Linux x86 (64-бит) үшін орындаңыз:

```console
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Linux ARM үшін орындаңыз:

```console
curl "https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

</tabpanel>
<tabpanel>



Талаптар:

- macOS жүйесінің 64-разрядты нұсқасы.

Орнату:

1. [AWS CLI MSI орнатқышын](https://awscli.amazonaws.com/AWSCLIV2.pkg) жүктеп алып, ашыңыз немесе консольде пәрменді орындаңыз:

   ```console
   curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o   "AWSCLIV2.pkg"
   sudo installer -pkg AWSCLIV2.pkg -target /
   ```

1. Орнату шеберінің нұсқауларын орындаңыз.

</tabpanel>
<tabpanel>



Талаптар:

- Windows жүйесінің 64-разрядты нұсқасы;
- әкімші құқықтары.

Орнату:

1. [AWS CLI MSI орнатқышын](https://awscli.amazonaws.com/AWSCLIV2.msi) жүктеп алып, ашыңыз немесе консольде пәрменді орындаңыз:

   ```console
   msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
   ```

1. Орнату шеберінің нұсқауларын орындаңыз. Әдепкі бойынша AWS CLI `C:\\Program Files\\Amazon\\AWSCLIV2` каталогына орнатылады.

</tabpanel>
</tabs>

## 2. AWS орнатылуын тексеріңіз {params[number=1.2;position=prefix;anchor=aws-check]}

Консольде пәрменді орындаңыз:

```console
aws --version
```

AWS клиенті орнатылған болса, консоль шығысында оның нұсқасы көрсетіледі.