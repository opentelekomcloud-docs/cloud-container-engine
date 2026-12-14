:original_name: cce_bulletin_0131.html

.. _cce_bulletin_0131:

Kubernetes 1.36 Release Notes
=============================

This section describes the changes in Kubernetes 1.36.

Indexes
-------

-  :ref:`New and Enhanced Features <cce_bulletin_0131__en-us_topic_0000002580887850_section14972102702312>`
-  :ref:`API Changes and Removals <cce_bulletin_0131__en-us_topic_0000002580887850_section1898982110241>`
-  :ref:`Enhanced Kubernetes 1.36 on CCE <cce_bulletin_0131__en-us_topic_0000002580887850_section115291322132513>`
-  :ref:`References <cce_bulletin_0131__en-us_topic_0000002580887850_en-us_topic_0000001072975092_en-us_topic_0261805759_en-us_topic_0261793154_section1272182810583>`

.. _cce_bulletin_0131__en-us_topic_0000002580887850_section14972102702312:

New and Enhanced Features
-------------------------

-  Fine-grained kubelet API authorization (GA)

   In Kubernetes 1.36, fine-grained kubelet API authorization has graduated to GA. This feature adds independent RBAC authorization subresources (configz, healthz, and pods) to the kubelet API, while retaining the original nodes/proxy subresources for backward compatibility. For details, see `Fine-grained Kubelet API Authorization <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/2862-fine-grained-kubelet-authz/README.md>`__.

-  Volume Group Snapshot (GA)

   In Kubernetes 1.36, volume group snapshots have reached GA. This feature allows you to use a label selector to group multiple PVCs and create a crash-consistent group snapshot for a set of volumes, preventing data inconsistency caused by point-in-time snapshots of multiple volumes. CCE storage add-ons will support this feature in the near future. For details, see `Volume Group Snapshot <https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/3476-volume-group-snapshot/README.md>`__.

-  Mutable CSI node allocatable count (GA)

   In Kubernetes 1.36, this feature has reached GA. This feature allows dynamic modification of the **CSINode.Spec.Drivers[*].Allocatable.Count** field. When volume mounting fails due to insufficient capacity, the capacity information is automatically corrected to prevent the scheduler from suspending pods based on outdated data. For details, see `Mutable CSINode Allocatable Property <https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/4876-mutable-csinode-allocatable/README.md>`__.

-  External service account token signing (GA)

   In Kubernetes 1.36, external service account token signing has advanced to GA. This feature allows kube-apiserver to connect to an external key management system through Unix domain sockets and offloads the service account JWT token signing logic to the external system. For details, see `Support external signing of service account tokens <https://github.com/kubernetes/enhancements/blob/master/keps/sig-auth/740-service-account-external-signing/README.md>`__.

-  Mutating admission policies (GA)

   In Kubernetes 1.36, mutating admission policies have reached GA. This feature introduces two new API resources: MutatingAdmissionPolicy and MutatingAdmissionPolicyBinding, so that built-in mutating admission capabilities can be implemented based on CEL expressions. This feature serves as a lightweight alternative to traditional mutating admission webhooks. For details, see `Mutating Admission Policies <https://github.com/kubernetes/enhancements/blob/master/keps/sig-api-machinery/3962-mutating-admission-policies/README.md>`__.

-  Node log query (GA)

   In Kubernetes 1.36, node log query has reached GA. This feature extends the kubelet **/proxy/logs** API to allow users to remotely query system service logs of a node using the kubectl API without logging in to the node. For details, see `Node log query <https://github.com/kubernetes/enhancements/blob/master/keps/sig-windows/2258-node-log-query/README.md>`__.

-  User namespaces (GA)

   In Kubernetes 1.36, user namespaces have advanced to GA. This feature enables user namespace isolation using the **pod.spec.hostUsers** field, improving pod security isolation. This feature has certain requirements on the OS kernel and runtime. It is recommended that you use this feature on the HCE 3.0, which will be supported by CCE soon. For details, see `Support User Namespaces <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/127-user-namespaces/README.md>`__.

-  PSI metric exposure (GA)

   In Kubernetes 1.36, exposing PSI metrics has advanced to GA. This feature allows kubelet to collect PSI metrics for CPU, memory, and I/O usage from runc and cAdvisor using cgroups v2. The metrics are directly exposed through the kubelet **/stats/summary** API and the cAdvisor Prometheus monitoring API. For details, see `Expose PSI Metrics <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/4205-psi-metric/README.md>`__.

-  OCI volume source (GA)

   In Kubernetes 1.36, OCI volume source has advanced to GA. This feature adds image volumes for pods, so users can directly mount OCI images or artifacts as read-only volumes. To use this feature, containerd must be v2.1 or later. For details, see `OCI VolumeSource <https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/4639-oci-volume-source>`__.

-  Faster SELinux volume relabeling (GA)

   In Kubernetes 1.36, this feature has advanced to GA. This feature optimizes the mechanism for handling storage volume permissions in SELinux enforcing mode. It replaces recursive file relabeling with the **mount -o context** option to apply the correct SELinux label to the volume during mounting. For details, see `Speed up SELinux volume relabeling using mounts <https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/1710-selinux-relabeling/README.md>`__.

-  IP/CIDR validation improvements (beta)

   In Kubernetes 1.36, this feature has graduated to beta. This feature tightens the validation rules for **IP** and **CIDR** fields in Kubernetes native APIs. For details, see `IP/CIDR Validation Improvements <https://github.com/kubernetes/enhancements/blob/master/keps/sig-network/4858-ip-cidr-validation/README.md>`__.

-  Updating resources (CPU, memory, and extended resources) of suspended jobs (beta)

   In Kubernetes 1.36, the feature of updating suspended jobs' resources (CPU, memory, and extended resources) has moved to beta. This feature allows you to directly modify the requests and limits of CPU, memory, GPU, and extended resources in the pod template of a suspended job (**spec.suspend** is set to **true**). For details, see `Allow updating pod template resources (CPU, memory, GPU, extended resources) of suspended jobs <https://github.com/kubernetes/enhancements/blob/master/keps/sig-apps/5440-mutable-job-pod-resource-updates/README.md>`__.

-  Constrained impersonation (Beta)

   In Kubernetes 1.36, constrained impersonation has graduated to beta. This feature hardens fine-grained permissions of the existing identity impersonation mechanism of the clusters to implement dual authentication and verification of the simulated subject identity and target resource operations. For details, see `Constrained Impersonation <https://github.com/kubernetes/enhancements/blob/master/keps/sig-auth/5284-constrained-impersonation/README.md>`__.

-  statusz and flagz (beta)

   In Kubernetes 1.36, statusz and flagz have graduated to beta. Basic component information and effective command parameters can be exposed through the statusz and flagz endpoints. For details, see `Component Statusz <https://github.com/kubernetes/enhancements/blob/master/keps/sig-instrumentation/4827-component-statusz/README.md>`__ and `Component Flagz <https://github.com/kubernetes/enhancements/blob/master/keps/sig-instrumentation/4828-component-flagz/README.md>`__.

-  Mixed version proxy (beta)

   In Kubernetes 1.36, the UnknownVersionInteroperabilityProxy feature gate has graduated to beta. This feature lets an API Server automatically proxy resource requests to other peer API Servers that have the corresponding service capabilities, preventing the 404 error. For details, see `Mixed Version Proxy <https://github.com/kubernetes/enhancements/blob/master/keps/sig-api-machinery/4020-unknown-version-interoperability-proxy/README.md>`__.

-  Relaxed validation for Service names (beta)

   In Kubernetes 1.36, the relaxed validation for Service names has graduated to beta. This feature changes the validation rule for Service names from NameIsDNS1035Label to NameIsDNSLabel, allowing Service names to start with a digit. For details, see `Relaxed validation for Services names <https://github.com/kubernetes/enhancements/blob/master/keps/sig-network/5311-relaxed-validation-for-service-names/README.md>`__.

-  Restart all containers on container exits (beta)

   In Kubernetes 1.36, this feature has graduated to beta. This feature allows you to configure a specific exit code for a container to trigger a restart of all containers in the pod. For details, see `Restart All Containers on Container Exits <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5532-restart-all-containers-on-container-exits/README.md>`__.

-  Node declared features (Beta)

   In Kubernetes 1.36, this feature has graduated to beta. This feature adds the **node.status.declaredFeatures** status field, which allows kubelet to automatically report new Kubernetes capabilities supported by the node based on its feature gates and static configuration. For details, see `Node Declared Features <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5328-node-declared-features/README.md>`__.

-  In-place pod-level resources resize (beta)

   In Kubernetes 1.36, this feature has graduated to beta. This feature allows you to change pod resource requests and limits in place. It is only available on cgroup v2 nodes. For details, see `In-Place Pod-Level Resources Resize <https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5419-pod-level-resources-in-place-resize/README.md>`__.

.. _cce_bulletin_0131__en-us_topic_0000002580887850_section1898982110241:

API Changes and Removals
------------------------

-  In Kubernetes 1.36, the gitRepo volume driver is permanently disabled and cannot be re-enabled.
-  In Kubernetes 1.36, the **Service .spec.externalIPs** field is deprecated. If it is still used, an alarm will be reported.
-  In Kubernetes 1.36, the etcd monitoring metric is renamed from etcd_bookmark_counts to etcd_bookmark_total.
-  In Kubernetes 1.36, the workload and PodGroup APIs of the scheduling.k8s.io/v1alpha2 version are released in the scheduling domain, and the APIs of the v1alpha1 version are completely deprecated.
-  In Kubernetes 1.36, the in-place pod-level resources resize feature has advanced to beta and is enabled by default. This feature allows you to directly adjust the container resources of running pods.
-  In Kubernetes 1.36, **StrictIPCIDRValidation** is enabled by default to strictly verify IP addresses and CIDR blocks and intercept network addresses in invalid formats.
-  In Kubernetes 1.36, the kube-controller-manager metric is renamed from volume_operation_total_errors to volume_operation_errors_total.

.. _cce_bulletin_0131__en-us_topic_0000002580887850_section115291322132513:

Enhanced Kubernetes 1.36 on CCE
-------------------------------

During a version maintenance period, CCE periodically updates Kubernetes 1.36 with enhanced functions.

For details about cluster version updates, see :ref:`Patch Versions <cce_10_0405>`.

.. _cce_bulletin_0131__en-us_topic_0000002580887850_en-us_topic_0000001072975092_en-us_topic_0261805759_en-us_topic_0261793154_section1272182810583:

References
----------

For more details about the performance comparison and functional enhancements between Kubernetes 1.36 and other versions, see `Kubernetes 1.36 Release Notes <https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md>`__.
