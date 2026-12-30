# Cannot continue with installation error {params[number=1;position=prefix;anchor=iaas-error-cannot-continue-with-installation]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When attempting to create a VM, the message `Cannot continue with installation, no valid storage devices detected` appears.

This error occurs because the installation image lacks drivers for the VirtIO disk controller.

### Solution {params[anchor=iaas-error-cannot-continue-with-installation-decision]}

Add the VirtIO drivers to the installation image.