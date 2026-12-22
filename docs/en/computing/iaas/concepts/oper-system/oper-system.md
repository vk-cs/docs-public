# Operating systems {params[number=1;position=prefix;anchor=iaas-oper-system]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In VK Cloud, when creating a virtual machine, you can choose an operating system from the Microsoft Windows or Linux family. To create a VM with an operating system that is not in the VK Cloud list, use a [image](../../../../computing/iaas/concepts/image-vm#iaas-image-vm) file of the virtual machine with the desired OS.

VK Cloud supports migration of server versions of the Windows OS:

- Windows Server 2008 / 2008 R2;
- Windows Server 2012 / 2012 R2;
- Windows Server 2016;
- Windows Server 2019;
- Windows Server 2022.

<warn>


In VK Cloud, the Windows 7 / 8 / 8.1 / 10 / 11 operating systems cannot be used. This restriction applies to all projects and cannot be lifted.

</warn>

## Default account {params[number=1.1;position=prefix;anchor=iaas-oper-system-default-account]}

In the operating systems of VK Cloud images (except for the Bitrix OS), the `root` account is blocked for security reasons, and a default account has been added for use.

You can view the default account name in the list below or in the [password setting](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-password) window in the VK Cloud management console.

<details>
<summary>List of default accounts for different OS</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Operating system</th>
<th class="tableblock halign-left valign-top">Username</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AlmaLinux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">almalinux</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ALT Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">altlinux</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">astra</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bitrix</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">root</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CentOS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">centos</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Fedora</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">fedora</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">freebsd</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">openSUSE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">opensuse</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ubuntu</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ubuntu</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">РЕД ОС</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">redos</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Admin</p></td>
</tr>
</tbody>
</table>
</details>


## Licenses {params[number=1.2;position=prefix;anchor=iaas-oper-system-licenses]}

VK Cloud has the right to license software on the basis of agreements with the following companies:

- Microsoft (Microsoft Services Provider License Agreement — SPLA);
- RED SOFT;
- BaseALT;
- Astra Linux.

For more information, see the section [VM licenses](../../../../computing/vm-licenses#vm-licenses).