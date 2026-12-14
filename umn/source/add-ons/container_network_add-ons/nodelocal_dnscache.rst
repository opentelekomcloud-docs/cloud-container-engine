:original_name: cce_10_0404.html

.. _cce_10_0404:

NodeLocal DNSCache
==================

Introduction
------------

The NodeLocal DNSCache add-on (formerly node-local-dns) is developed based on the community `NodeLocal DNSCache <https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/>`__. This add-on functions as a DaemonSet to run the DNS cache proxy on each cluster node to improve cluster DNS performance.

Open-source community: https://github.com/kubernetes/dns

After NodeLocal DNSCache is enabled, a DNS query goes through the path as shown below.


.. figure:: /_static/images/en-us_image_0000002631690426.png
   :alt: **Figure 1** NodeLocal DNSCache query path

   **Figure 1** NodeLocal DNSCache query path

The resolution lines are described as follows:

-  1. By default, the pods with DNSConfig injected use NodeLocal DNSCache to resolve requested domain names.
-  2. If NodeLocal DNSCache cannot resolve domain names, it will ask CoreDNS for resolution.
-  3. CoreDNS resolves domain names outside the cluster by using the DNS server in the VPC.
-  4. If a pod with DNSConfig injected cannot access NodeLocal DNSCache, CoreDNS will resolve the domain name.
-  5. By default, CoreDNS resolves domain names for the pods without DNSConfig injected.

Notes and Constraints
---------------------

-  This add-on is available only in clusters v1.19 or later.

Installing the Add-on
---------------------

#. Log in to the CCE console and click the cluster name to access the cluster console.
#. In the navigation pane, choose **Add-ons**. Locate **NodeLocal DNSCache** on the right and click **Install**.
#. On the **Install Add-on** page, configure the specifications as needed.

   -  If you selected **Preset**, you can choose between **Standalone** or **HA** based on the cluster scale. The system will automatically set the number of add-on pods and resource quotas according to the preset specifications. You can see the configurations on the console.

      **Standalone** means that a DNSConfig admission controller is deployed on a single pod, which consumes few resources. **HA** means that DNSConfig admission controllers are deployed on two pods, which enhances the availability of the add-on.

   -  If you selected **Custom**, you can adjust the number of pods and resource quotas as needed. High availability is not possible with a single pod. If an error occurs on the node where the add-on pod runs, the add-on will fail.

#. Configure the add-on parameters.

   -  **DNSConfig**: After this function is enabled, a DNSConfig admission controller will be created. The controller intercepts pod creation requests in the namespace labeled with **node-local-dns-injection=enabled** based on admission webhooks and automatically configures DNSConfig for pods. If this function is disabled or the pods to be created are not in the target namespace, you must manually configure DNSConfig for the pods.

      After this function is enabled, you can customize the ConfigMaps below for DNSConfig (supported when the add-on version is 1.6.7 or later):

      .. note::

         In scenarios where DNSConfig is enabled, the DNS configuration specified within the pod overrides any injected DNSConfig settings.

      -  (Optional) **IP Address of DNS Server**: an IP address list of the DNS server obtained when the container resolves the domain name. NodeLocal DNSCache and CoreDNS IP addresses are added by default. You have the option to add one extra IP address, but any duplicates will be removed.
      -  (Optional) **Search Domain**: a search list for host-name lookup. When a domain name cannot be resolved, DNS queries will be attempted combining the domain name with each domain in the search list in turn until a match is found or all domains in the search list are tried. You can add up to three extra search domains, but any duplicates will be removed.
      -  (Optional) **ndots**: specifies that if a domain name has fewer periods (.) than the specified value of **ndots**, it will be combined with the search domain list for DNS query. If the domain name still cannot be resolved, it will be used for DNS query. If the number of periods (.) in a domain name is greater than or equal to the value of **ndots**, the system will perform a DNS query on the domain name. If the domain name cannot be resolved, the system will sequentially combine it with the search domain list and then perform a DNS query.

   -  **Target Namespace**: This parameter is available after **DNSConfig** is enabled. Only NodeLocal DNSCache of 1.3.0 or later supports this function.

      -  **Enable All**: CCE adds the **node-local-dns-injection=enabled** label to all created namespaces excluding built-in ones and the ones preset by some add-ons (such as **kube-system**, **kube-public**, **kube-node-lease**, **istio-system**, and **monitoring**), identifies namespace creation requests, and automatically adds the label to newly created namespaces.

         In add-ons of 1.6.77 or later, the **node-local-dns-injection=enabled** label cannot be manually deleted. You can set **node-local-dns-injection** to **disabled** to disable automatic DNSConfig injection in a namespace.

      -  **Manually Configure**: You must manually add the **node-local-dns-injection=enabled** label to the namespaces requiring DNSConfig injection. For details, see :ref:`Managing Namespace Labels <cce_10_0285__section124953014352>`.

#. Configure deployment policies for the add-on pods.

   .. note::

      -  Scheduling policies do not take effect on the DaemonSet pods of the add-on.
      -  When configuring multi-AZ deployment or node affinity, ensure that there are nodes meeting the scheduling policy and that resources are sufficient in the cluster. Otherwise, the add-on pods cannot run.

   .. table:: **Table 1** Configurations for add-on scheduling

      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                    |
      +===================================+================================================================================================================================================================================================================================================================================================================================================================================================================================================+
      | Multi-AZ Deployment               | -  **Preferred**: Deployment pods of the add-on will be preferentially scheduled to nodes in different AZs. If all the nodes in the cluster are deployed in the same AZ, the pods will be scheduled to different nodes in that AZ.                                                                                                                                                                                                             |
      |                                   | -  **Equivalent mode**: Deployment pods of the add-on are evenly scheduled to the nodes in the cluster in each AZ. If a new AZ is added, you are advised to increase add-on pods for cross-AZ HA deployment. With the Equivalent multi-AZ deployment, the difference between the number of add-on pods in different AZs will be less than or equal to 1. If resources in one of the AZs are insufficient, pods cannot be scheduled to that AZ. |
      |                                   | -  **Forcible**: Deployment pods of the add-on are forcibly scheduled to nodes in different AZs. There can be at most one pod in each AZ. If nodes in a cluster are not in different AZs, some add-on pods cannot run properly. If a node is faulty, the add-on pods on it may fail to be migrated.                                                                                                                                            |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Node Affinity                     | -  **Not configured**: Node affinity is disabled for the add-on pods.                                                                                                                                                                                                                                                                                                                                                                          |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | -  **Specify node**: Specify the nodes where the add-on pods are deployed. If you do not specify the nodes, the add-on pods will be randomly scheduled based on the default cluster scheduling policy.                                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | -  **Specify node pool**: Specify the node pool where the add-on pods are deployed. If you do not specify the node pools, the add-on pods will be randomly scheduled based on the default cluster scheduling policy.                                                                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | -  **Customize affinity**: Enter the labels of the nodes where the add-on pods are to be deployed for more flexible scheduling policies. If you do not specify node labels, the add-on pods will be randomly scheduled based on the default cluster scheduling policy.                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   |    If multiple custom affinity policies are configured, ensure that there are nodes that meet all the affinity policies in the cluster. Otherwise, the add-on pods cannot run.                                                                                                                                                                                                                                                                 |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Toleration                        | Using both taints and tolerations enables (but does not require) the add-on's Deployment pods to be scheduled on nodes with matching taints, and allows control over pod eviction policies when host nodes are tainted.                                                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | The add-on applies default toleration policies for the **node.kubernetes.io/not-ready** and **node.kubernetes.io/unreachable** taints on pods. The tolerance time window is 60s.                                                                                                                                                                                                                                                               |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | For details, see :ref:`Configuring Tolerance Policies <cce_10_0728>`.                                                                                                                                                                                                                                                                                                                                                                          |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Install**.

Components
----------

.. table:: **Table 2** Add-on components

   +-------------------------------------+----------------------------------------------------------------------------+---------------+
   | Component                           | Description                                                                | Resource Type |
   +=====================================+============================================================================+===============+
   | node-local-dns-admission-controller | Provide automatic DNSConfig injection.                                     | Deployment    |
   +-------------------------------------+----------------------------------------------------------------------------+---------------+
   | node-local-dns-cache                | The DNS cache proxy on nodes to improve the DNS performance of the cluster | DaemonSet     |
   +-------------------------------------+----------------------------------------------------------------------------+---------------+

Using NodeLocal DNSCache
------------------------

By default, application requests are sent through the CoreDNS proxy. To use NodeLocal DNSCache as the DNS cache proxy, use either of the methods below. For details, see :ref:`Using NodeLocal DNSCache <cce_10_0362__section454110448388>`.

-  Auto injection: Automatically configure the **dnsConfig** field of a pod during its creation. (This function is not available for pods in system namespaces such as kube-system.)
-  Manual configuration: Manually configure the **dnsConfig** field of a pod.

Changing the Default Health Check Port of the Add-on
----------------------------------------------------

NodeLocal DNSCache defaults to using port 8080 on the host node, but this can cause conflicts with other services sharing the same port. This section describes how to change the default NodeLocal DNSCache port.

.. caution::

   You can change the default port of the NodeLocal DNSCache add-on of 1.6.66 or later.

#. Log in to the CCE console and click the cluster name to access the cluster console.
#. Choose **Add-ons** in the navigation pane, find the **NodeLocal DNSCache** add-on on the right, and click **Install**. If this add-on has been installed in the cluster, click **Edit**.
#. On the displayed page, configure parameters and click **Installation Using YAML** in the upper part of the page. If this add-on has been installed in the cluster, click **Edit YAML**.

   .. note::

      To simplify configuration, configure other parameters on the console, and then change the port number in the YAML file. For more information about other parameters, see :ref:`NodeLocal DNSCache <cce_10_0404>`.

#. Configure both parameters to the specified port number, ensuring they have the same value.

   a. Search for the **healthPort** parameter and change its value to a specified port number, for example, 8081.

      |image1|

   b. Search for the **cluster.local** parameter and change the value of **port** in the array to the specified port number, for example, 8081.

      |image2|

#. Click **Submit**.

Uninstalling the Add-on
-----------------------

Uninstalling the add-on will affect the pods that have used the node-local-dns address for domain name resolution. Before uninstalling the add-on, delete the **node-local-dns-injection=enabled** label from the involved namespaces, and delete and recreate the pods with the **node-local-dns-webhook.k8s.io/status: injected** label.

#. Check the add-on.

   a. Log in to the CCE console and click the cluster name to access the cluster console.

   b. In the navigation pane, choose **Add-ons**. Locate **NodeLocal DNSCache** on the right and click **Edit**.

   c. In the **Parameters** area, check whether **DNSConfig** is enabled.

      If **DNSConfig** has been enabled:

      #. In the navigation pane, choose **Namespaces**.
      #. Locate the rows that contain the namespaces with the **node-local-dns-injection=enabled** label and delete the label. For details, see :ref:`Managing Namespace Labels <cce_10_0285__section124953014352>`.
      #. Delete the pods in these namespaces and recreate pods.

      If **DNSConfig** has not been enabled:

      #. Use kubectl to access the cluster.

      #. Check the pods with DNSConfig manually injected. If multiple namespaces are involved, check all the pods in these namespaces.

         For example, to check pods in the **default** namespace, run the following command:

         .. code-block::

            kubectl get pod -n default -o yaml

      #. Manually remove DNSConfig and recreate pods.

#. Uninstall the add-on.

   a. In the navigation pane, choose **Add-ons**. Locate **NodeLocal DNSCache** on the right and click **Uninstall**.
   b. In the displayed dialog box, click **Yes**.

Helpful Links
-------------

-  For details about the principles and detailed explanations of workload DNS-related configuration options, see :ref:`DNS Configuration <cce_10_0365>`.
-  After the add-on is installed, you can inject DNSConfig of the local domain name into workloads to ensure DNS performance. For details, see :ref:`Using NodeLocal DNSCache to Improve DNS Performance <cce_10_0362>`.

Release History
---------------

.. table:: **Table 3** NodeLocal DNSCache updates

   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | Add-on Version  | Supported Cluster Version | New Feature                               | Community Version |
   +=================+===========================+===========================================+===================+
   | 1.7.102         | v1.29                     | Fixed some issues.                        | 1.26.0            |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.33                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.34                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.35                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.36                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | 1.7.100         | v1.29                     | Supported CCE clusters v1.36.             | 1.26.0            |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.33                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.34                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.35                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.36                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | 1.7.93          | v1.29                     | Supported CCE clusters v1.35.             | 1.26.0            |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.33                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.34                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.35                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | 1.7.66          | v1.28                     | Supported CCE clusters v1.34.             | 1.26.0            |
   |                 |                           |                                           |                   |
   |                 | v1.29                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.33                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.34                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | 1.7.2           | v1.27                     | Upgraded the community version to 1.26.0. | 1.26.0            |
   |                 |                           |                                           |                   |
   |                 | v1.28                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.29                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.33                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+
   | 1.6.80          | v1.25                     | Supported CCE clusters v1.32.             | 1.22.20           |
   |                 |                           |                                           |                   |
   |                 | v1.27                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.28                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.29                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.30                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.31                     |                                           |                   |
   |                 |                           |                                           |                   |
   |                 | v1.32                     |                                           |                   |
   +-----------------+---------------------------+-------------------------------------------+-------------------+

.. |image1| image:: /_static/images/en-us_image_0000002631530702.png
.. |image2| image:: /_static/images/en-us_image_0000002631530704.png
