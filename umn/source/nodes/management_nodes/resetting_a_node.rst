:original_name: cce_10_0003.html

.. _cce_10_0003:

Resetting a Node
================

Scenario
--------

You can reset a node to modify the node configuration, such as the node OS and login mode.

Resetting a node will reinstall the node OS and the Kubernetes software on the node. If a node is unavailable because you modify the node configuration, you can reset the node to rectify the fault.

Constraints
-----------

-  Node reset is supported in CCE standard clusters or Turbo clusters v1.13 or later.

Precautions
-----------

-  Only worker nodes can be reset. If the node is still unavailable after the resetting, delete the node and create a new one.

-  After a node is reset, its OS will be reinstalled. Before resetting a node, :ref:`drain <cce_10_0605>` it to gracefully evict the pods running on the node to other available nodes. Perform this operation during off-peak hours. If pods remain when the node is reset, CCE will evict them. If a `Pod Disruption Budget <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>`__ (PDB) policy is configured for your pods, they may fail to be evicted. In this case, the node will be forcibly reset after a period of time.

-  **After a node is reset, its system disk and data disks will be cleared. Back up important data before resetting a node.**

   If data disks are mounted to a specified directory or used as persistent storage volumes, enable **Retain Data Disks** to preserve their data during the reset. **The system disk and default data disk are always cleared regardless of this setting.** This function is available only in clusters v1.29.15-r90, v1.30.14-r90, v1.31.14-r50, v1.32.13-r20, v1.33.12-r0, v1.34.8-r0, v1.35.5-r0, v1.36.1-r10, or later.

   The table below lists the mounting types and data retention policies for node disks.

   .. _cce_10_0003__table13974925134315:

   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   | Disk Type                                         | Mount Setting                    | Retain Data Disks Enabled                    |
   +===================================================+==================================+==============================================+
   | System disk                                       | N/A                              | Not retained                                 |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   | Default data disk (container runtime and kubelet) | N/A                              | Not retained                                 |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   | Non-default data disk                             | Default                          | Mount information is lost; data is preserved |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   |                                                   | Mounted to a specified directory | Retained                                     |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   |                                                   | Used as PV                       | Retained                                     |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+
   |                                                   | Used as EV                       | Not retained                                 |
   +---------------------------------------------------+----------------------------------+----------------------------------------------+

-  **If an ECS node has a raw data disk attached (not using LVM), detach it before resetting the node. After resetting, the original attachment information will be cleared. Re-attach the disk to the ECS node to retain the data.**

-  The IP addresses of the workload pods on the node will change, but the container network access is not affected.

-  When a node is reset, the backend will make it unschedulable.

-  Resetting a node will clear the Kubernetes labels and taints you added (those added by editing a node pool will not be lost). As a result, node-specific resources (such as local storage and workloads scheduled to this node) may be unavailable. For nodes in the default node pool, the advanced settings on the reset nodes' configuration page automatically detect and populate any custom labels and taints you've previously applied. Review these auto-filled values carefully. If they do not match your requirements, modify them manually before proceeding.

-  Resetting a node will cause PVC/PV data loss for the :ref:`local PV <cce_10_0391>` associated with the node. These PVCs and PVs cannot be restored or used again. In this scenario, the pod that uses the local PV is evicted from the node. A new pod is created and stays in the pending state. This is because the PVC used by the pod has a node label, due to which the pod cannot be scheduled. After the node is reset, the pod may be scheduled to the reset node. In this case, the pod remains in the creating state because the underlying logical volume corresponding to the PVC does not exist.

Resetting Nodes in the Default Pool
-----------------------------------

#. Log in to the CCE console and click the cluster name to access the cluster console.

#. In the navigation pane, choose **Nodes**. On the displayed page, click the **Nodes** tab.

#. In the node list of the default pool, select one or more nodes to be reset and choose **More** > **Reset Node** in the **Operation** column.

#. Specify node parameters.

   **Compute Settings**

   .. table:: **Table 1** Configuration parameters

      +----------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                                    | Description                                                                                                                                                                                                                                                                    |
      +==============================================+================================================================================================================================================================================================================================================================================+
      | Specifications                               | Specifications cannot be modified when you reset a node.                                                                                                                                                                                                                       |
      +----------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Container Runtime (Original Container Engine | CCE supports Docker or containerd as the container runtime. Available runtimes vary by cluster type, version, and OS. Select the runtime shown on the CCE console. For details, see :ref:`Mapping Between Node OSs and Container Runtimes <cce_10_0462__section159298451879>`. |
      +----------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | OS                                           | Select an OS type. Different types of nodes support different OSs.                                                                                                                                                                                                             |
      |                                              |                                                                                                                                                                                                                                                                                |
      |                                              | -  **Public image**: Select a public image for the node.                                                                                                                                                                                                                       |
      |                                              | -  **Private image**: Select a private image for the node.                                                                                                                                                                                                                     |
      |                                              | -  **Shared image**: You can select an image shared by other users. This option is supported by BMS and PM nodes.                                                                                                                                                              |
      |                                              |                                                                                                                                                                                                                                                                                |
      |                                              | .. note::                                                                                                                                                                                                                                                                      |
      |                                              |                                                                                                                                                                                                                                                                                |
      |                                              |    Service container runtimes share the kernel and underlying calls of nodes. To ensure compatibility, select a Linux distribution version that is the same as or close to that of the final service container image for the node OS.                                          |
      +----------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Login Mode                                   | -  **Key Pair**                                                                                                                                                                                                                                                                |
      |                                              |                                                                                                                                                                                                                                                                                |
      |                                              |    Select the key pair used to log in to the node. Private key pairs are accessible only to you. Account key pairs are shared with all users in the account.                                                                                                                   |
      |                                              |                                                                                                                                                                                                                                                                                |
      |                                              |    A key pair is used for identity authentication when you remotely log in to the node. If no key pair is available, click **Create Key Pair**.                                                                                                                                |
      +----------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

   **Storage Settings**

   Configure storage resources for containers running on the node.

   .. table:: **Table 2** Storage parameters

      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                                                                            |
      +===================================+========================================================================================================================================================================================================================================================================================================================================================================================================================+
      | System Disk                       | Directly use the system disk of the cloud server.                                                                                                                                                                                                                                                                                                                                                                      |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Retain Data Disks                 | When this function is enabled, data on non-default data disks mounted to a specified directory or used as persistent storage volumes is retained. This function is available only in clusters v1.29.15-r90, v1.30.14-r90, v1.31.14-r50, v1.32.13-r20, v1.33.12-r0, v1.34.8-r0, v1.35.5-r0, v1.36.1-r10, or later.                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | .. caution::                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   |    CAUTION:                                                                                                                                                                                                                                                                                                                                                                                                            |
      |                                   |    Regardless of whether data disk retention is enabled, the default data disk used by system components (container runtime and kubelet) and any non-default data disk mounted as ephemeral storage will be cleared. Data on non-default data disks using the default mount setting is retained. For details, see :ref:`Mounting types and data retention policies for node disks <cce_10_0003__table13974925134315>`. |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Default Data Disk                 | Select a data disk for the container runtime and kubelet.                                                                                                                                                                                                                                                                                                                                                              |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | System Component Storage          | Select a disk for storing system components.                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | -  **Data Disk**: A default data disk must be added for the container runtime and kubelet. This data disk cannot be detached. Otherwise, the node will be unavailable.                                                                                                                                                                                                                                                 |
      |                                   | -  **System Disk**: stores CCE resources such as downloaded images, ephemeral storage for containers, and container stdout logs. If the system disk is fully occupied, it will negatively affect the stability of the node.                                                                                                                                                                                            |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                                                                              |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   |    In clusters v1.23.18-r0, v1.25.13-r0, v1.27.10-r0, v1.28.8-r0, v1.29.4-r0, or later, you can select a disk for storing system components. If :ref:`CCE Node Problem Detector <cce_10_0132>` is used, ensure its version is 1.19.2 or later.                                                                                                                                                                         |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Data Disk                         | -  **A default data disk must be available** for storing container runtime and kubelet components if **System Component Storage** is set to **Data Disk**. **This data disk cannot be detached. Otherwise, the node will be unavailable.**                                                                                                                                                                             |
      |                                   | -  If **System Component Storage** is set to **System Disk**, you do not need to add a default data disk. All data disks are general-purpose ones. This function is available for clusters v1.23.18-r0, v1.25.13-r0, v1.27.10-r0, v1.28.8-r0, v1.29.4-r0, or later versions.                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | Click **Expand** to configure **Data Disk Space Allocation**. This reserves space for the container runtime, images, and ephemeral storage to ensure they run normally. For details about how to allocate data disk space, see :ref:`Space Allocation of a Data Disk <cce_10_0341>`.                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | For other data disks, a raw disk is created without formatting by default. Alternatively, click **Expand** and select **Mount Disk** to mount the data disk to a specified directory.                                                                                                                                                                                                                                  |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

   **Advanced Settings**

   .. table:: **Table 3** Advanced configuration parameters

      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                                                               |
      +===================================+===========================================================================================================================================================================================================================================================================================================================================================================================================+
      | Resource Tag                      | You can add resource tags to classify resources. A maximum of eight resource tags can be added.                                                                                                                                                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | You can create **predefined tags** on the TMS console. These tags are available to all resources that support tags. You can use these tags to improve the tag creation and resource migration efficiency.                                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | CCE will automatically create the **CCE-Dynamic-Provisioning-Node=**\ *Node ID* tag.                                                                                                                                                                                                                                                                                                                      |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Kubernetes Label                  | Click **Add Label** to set the key-value pair attached to the Kubernetes objects (such as pods). A maximum of 20 labels can be added.                                                                                                                                                                                                                                                                     |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | Labels can be used to distinguish nodes. With workload affinity settings, container pods can be scheduled to a specified node. For more information, see `Labels and Selectors <https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/>`__.                                                                                                                                            |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Kubernetes Taint                  | This parameter is left blank by default. You can add taints to configure anti-affinity for the node. A maximum of 20 taints are allowed for each node. Each taint contains the following parameters:                                                                                                                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | -  **Taint Key**: A key must contain 1 to 63 characters, starting and ending with a letter or digit. Only letters, digits, hyphens (-), underscores (_), and periods (.) are allowed. A DNS subdomain name can be used as a key prefix.                                                                                                                                                                   |
      |                                   | -  **Taint Value**: A value must contain 1 to 63 characters, starting and ending with a letter or digit. Only letters, digits, hyphens (-), underscores (_), and periods (.) are allowed.                                                                                                                                                                                                                 |
      |                                   | -  **Effect**: Available options are **NoSchedule**, **PreferNoSchedule**, and **NoExecute**.                                                                                                                                                                                                                                                                                                             |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   |    If taints are used, you must configure pod tolerations. Otherwise, scale-out operations may fail, or pods may fail to schedule onto the added nodes.                                                                                                                                                                                                                                                   |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Max. Pods                         | Maximum number of pods that can run on the node, including the default system pods.                                                                                                                                                                                                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | This limit prevents the node from being overloaded with pods.                                                                                                                                                                                                                                                                                                                                             |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Pre-installation Script           | Installation script command. The script command will be Base64-transcoded. The characters of both the pre-installation and post-installation scripts are centrally calculated, and the total number of characters after transcoding cannot exceed 10,240.                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | A pre-installation script runs before Kubernetes is installed. If it fails, the Kubernetes installation may also fail.                                                                                                                                                                                                                                                                                    |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Post-installation Script          | Installation script command. The script command will be Base64-transcoded. The characters of both the pre-installation and post-installation scripts are centrally calculated, and the total number of characters after transcoding cannot exceed 10,240.                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | The script will be executed after Kubernetes software is installed, which does not affect the installation. During post-installation script execution, pods can be scheduled normally. However, if the script times out, node installation fails. To prevent pod scheduling on nodes with incomplete script execution, enable the option to schedule pods only after post-installation script completion. |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   | .. caution::                                                                                                                                                                                                                                                                                                                                                                                              |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                           |
      |                                   |    CAUTION:                                                                                                                                                                                                                                                                                                                                                                                               |
      |                                   |    Do not use the **reboot** command in the post-installation script to restart the system immediately. Instead, use the **shutdown -r 1** command to restart the system with a one-minute delay.                                                                                                                                                                                                         |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Next: Confirm**.

#. Read the instructions, select the check box for confirmation, and click **Submit**.

Resetting Nodes in a Node Pool
------------------------------

.. note::

   -  When resetting a node in a node pool, you can only change its storage configuration. All other configurations will follow the settings of the node pool.
   -  Resetting a node will execute the pre- and post-installation scripts in the current node pool and update the security group configurations to those of the node pool.

#. Log in to the CCE console and click the cluster name to access the cluster console.
#. In the navigation pane, choose **Nodes**. On the displayed page, click the **Nodes** tab.
#. In the node list of the target node pool, select a node to be reset and choose **More** > **Reset Node** in the **Operation** column.
#. Modify the node storage parameters.

   .. table:: **Table 4** Configuration parameters

      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                     |
      +===================================+=================================================================================================================================================================================================================================================================================================================+
      | System Disk                       | Directly use the system disk of the cloud server.                                                                                                                                                                                                                                                               |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Default Data Disk                 | Select a data disk for the container runtime and kubelet.                                                                                                                                                                                                                                                       |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | System Component Storage          | Select a disk for storing system components.                                                                                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   | -  **Data Disk**: A default data disk must be added for the container runtime and kubelet. This data disk cannot be detached. Otherwise, the node will be unavailable.                                                                                                                                          |
      |                                   | -  **System Disk**: stores CCE resources such as downloaded images, ephemeral storage for containers, and container stdout logs. If the system disk is fully occupied, it will negatively affect the stability of the node.                                                                                     |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   |    In clusters v1.23.18-r0, v1.25.13-r0, v1.27.10-r0, v1.28.8-r0, v1.29.4-r0, or later, you can select a disk for storing system components. If :ref:`CCE Node Problem Detector <cce_10_0132>` is used, ensure its version is 1.19.2 or later.                                                                  |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Data Disk                         | Configure advanced settings for each data disk.                                                                                                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   | For the default data disk, click **Expand** to configure **Data Disk Space Allocation**. This reserves space for the container runtime, images, and ephemeral storage to ensure they run normally. For details about how to allocate data disk space, see :ref:`Space Allocation of a Data Disk <cce_10_0341>`. |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   | For a non-default data disk, click **Expand** and configure mount options.                                                                                                                                                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                                                                                 |
      |                                   | -  **Default**: The data disk is attached as a raw disk without any settings.                                                                                                                                                                                                                                   |
      |                                   | -  **Mount Disk**: The data disk is attached to the service directory path. This parameter cannot be left blank or set to a key OS path such as the root directory.                                                                                                                                             |
      |                                   | -  **Use as PV**: The data disk is used as persistent storage volumes for PVCs. For details, see :ref:`Local PVs <cce_10_0391>`.                                                                                                                                                                                |
      |                                   | -  **Use as ephemeral volume**: The data disk is used as ephemeral storage volumes for PVCs. For details, see :ref:`Local EV <cce_10_0726>`.                                                                                                                                                                    |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Read the instructions, select the check box for confirmation, and click **OK**.

Resetting Nodes in a Batch
--------------------------

Resetting nodes in a batch varies depending on application scenarios.

+----------------------------------------------------+-------------------------+-----------------------------------------------------------------------------------------------------------------+
| Scenario                                           | Supported or Not        | Description                                                                                                     |
+====================================================+=========================+=================================================================================================================+
| Resetting nodes in the default pool in a batch     | Conditionally supported | This operation can be performed only if the node flavor, AZ, and disk configurations of all nodes are the same. |
+----------------------------------------------------+-------------------------+-----------------------------------------------------------------------------------------------------------------+
| Resetting nodes in a node pool in a batch          | Conditionally supported | This operation can be performed only if the disk configurations of all nodes are the same.                      |
+----------------------------------------------------+-------------------------+-----------------------------------------------------------------------------------------------------------------+
| Resetting nodes in different node pools in a batch | Not supported           | Only the nodes in the same node pool can be reset in a batch.                                                   |
+----------------------------------------------------+-------------------------+-----------------------------------------------------------------------------------------------------------------+

Common Issues
-------------

Failed to Reset a Node Because No Unpartitioned Disk Found
----------------------------------------------------------

**Symptom**

Node reset fails with an error indicating that no unpartitioned disk is found. Error message:

.. code-block::

   disk /dev/vda has been partition, will skip this device\nRaw disk /dev/vdb has been partition, will skip this device\nwarning: selector can not match any evs volume

|image1|

**Root Cause**

Both **/dev/vda** and **/dev/vdb** are partitioned. The node skips partitioned disks when selecting a data disk, causing the reset to fail.

Log in to the affected node and check the disk information.

.. code-block::

   lsblk

|image2|

Check whether any disks are available for use as data disks. In the example above, **vda** is partitioned into **vda1**, and **vdb** is partitioned into **vdb1**. The CCE disk selection logic skips partitioned disks. If no unpartitioned disks are available, the reset fails.

**Solution**

Clear the original disk partitions and retry the reset.

.. caution::

   Clearing disk partitions will clear all data on the disk. Back up any required data before proceeding.

Run **fdisk** **<data_disk_name>**, enter **d**, specify the partition number, and enter **w** to save the changes.

Example result

|image3|

Data Disk Retention Unavailable: Disk Configuration Changed
-----------------------------------------------------------

**Symptom**

Data disk retention cannot be enabled during node reset if the node's disk configuration (quantity or capacity) has changed. A message indicates that this function is unsupported.

**Root Cause**

If you attach, detach, or resize a disk on the ECS console (such as expanding from 40 GiB to 60 GiB), data disk retention becomes unavailable.

**Solution**

In these scenarios, to preserve data, detach the disk before resetting the node.

.. |image1| image:: /_static/images/en-us_image_0000002631690672.png
.. |image2| image:: /_static/images/en-us_image_0000002631530778.png
.. |image3| image:: /_static/images/en-us_image_0000002662009905.png
