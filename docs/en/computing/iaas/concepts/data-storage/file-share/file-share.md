# File storage {params[number=1;position=prefix;anchor=iaas-file-share]}



<info>


This article was translated with the help of artificial intelligence.

</info>

File storage is a virtual file system that can be connected to multiple virtual machines and used for shared data access. When [creating file storage](../../../../../computing/iaas/instructions/fs-manage/fs-create#iaas-fs-create), a network access protocol is specified (NFS or CIFS).

<info>


File storage can only be accessed from virtual machines within the VK Cloud project.

</info>

The file storage size is set at creation time. If necessary, the file storage size can be increased; it cannot be reduced.

File storage supports snapshot creation and restore from snapshot operations.