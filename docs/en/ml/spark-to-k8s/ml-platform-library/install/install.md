# Library installation {params[number=1;position=prefix;anchor=mlspark-library-install]}



<info>


This article was translated with the help of artificial intelligence.

</info>


To install the Cloud ML Platform library for Python:

1. Prepare an environment for working with Python in any convenient way:

   <tabs>
   <tablist>
   <tab>Using VK Cloud</tab>
   <tab>On your own</tab>
   </tablist>
   <tabpanel>
   
   

   [Create a JupyterHub instance](/en/ml/mlplatform/jupyterhub/instructions/create) in a VK Cloud project. It already contains configured Python 3.x and pip, which you can use from the JupyterHub notebook.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Install Python 3.9 or higher and pip.
   1. If necessary, set up a virtual environment for Python.

   For example, you can use [conda](https://conda.io/projects/conda/en/latest/index.html) or perform these steps manually.

   
   
   </tabpanel>
   </tabs>

1. Install the library:

   <tabs>
   <tablist>
   <tab>JupyterHub</tab>
   <tab>pip</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Connect to the JupyterHub instance](/en/ml/mlplatform/jupyterhub/instructions/connect).
   1. In the JupyterHub notebook, create and run a cell with the following content:

      ```console
      %pip install https://mlplatform.hb.ru-msk.vkcloud-storage.ru/mlplatform_client.tar.gz
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Run the command:

   ```console
   pip install https://mlplatform.hb.ru-msk.vkcloud-storage.ru/mlplatform_client.tar.gz
   ```

   
   
   </tabpanel>
   </tabs>

   The link above provides the current version of the library.
