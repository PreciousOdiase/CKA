🔹 SCHEDULING — PRACTICE QUESTIONS
1️⃣ Manual Scheduling (10)

Create a Pod named manual-pod in namespace default and manually schedule it to node node01.

A Pod nginx-manual is stuck in Pending. Modify it so it runs on node02 without using nodeSelector or affinity.

Create a Pod that runs on controlplane by bypassing the default scheduler.

Fix the Pod db-pod which is not scheduled because the schedulerName is incorrect.

Create a Pod using no scheduler and ensure it remains in Pending.

Identify why Pod test-pod is not scheduled and manually assign it to node03.

Create a Pod manifest that uses a custom scheduler name but no scheduler exists yet.

Modify an existing Pod to manually assign it to a node (Pod recreation allowed).

Create a Pod that is manually scheduled and verify the scheduler never processes it.

Troubleshoot a Pod where both nodeName and nodeSelector are defined.

2️⃣ Scale Applications (10)

Scale Deployment web to 5 replicas.

Reduce replicas of api-server to 1 using kubectl.

Scale a ReplicaSet named rs-app to 3 pods.

Identify which controller manages scaling for Deployment frontend.

Scale StatefulSet mysql to 3 replicas.

Prevent a Deployment from scaling below 2 replicas.

Scale a Deployment and verify pod distribution across nodes.

Scale down an application and confirm Pods are terminated gracefully.

Identify why scaling legacy-app fails.

Scale an application without editing YAML files.

3️⃣ Labels and Selectors (10)

Add label env=prod to Pod nginx.

List all Pods with label tier=frontend.

Modify Deployment web so it selects Pods with app=webapp.

Fix Service frontend-svc that has an incorrect selector.

Add multiple labels to a node.

Remove label deprecated=true from all Pods.

Create a Pod with labels app=test and env=dev.

Use a selector to delete Pods with version=v1.

Identify why a Service has no endpoints.

Change a Pod label and observe Service behavior.

4️⃣ Taints and Tolerations (10)

Taint node node01 with key=app:NoSchedule.

Create a Pod that cannot be scheduled on node01.

Create a Pod that can tolerate the taint on node01.

Remove a taint from node02.

Identify why Pod gpu-pod is unschedulable.

Add a NoExecute taint and observe Pod eviction.

Create a toleration with a time-based eviction.

Allow only specific Pods to run on a tainted node.

Fix a Deployment blocked by node taints.

List all taints on all nodes.

5️⃣ Node Selectors (10)

Label a node with disktype=ssd.

Create a Pod that runs only on ssd nodes.

Fix a Pod that cannot be scheduled due to missing labels.

Update Deployment db to use nodeSelector.

Identify why nodeSelector is ignored.

Add nodeSelector to an existing Pod (recreate allowed).

Schedule Pods on zone=us-east-1.

Verify which node a Pod was scheduled on.

Combine nodeSelector with tolerations.

Remove nodeSelector constraints from a Deployment.

6️⃣ Node Affinity (10)

Create a Pod using requiredDuringScheduling affinity.

Use preferredDuringScheduling for zone selection.

Modify a Pod to require env=prod.

Identify why affinity rules are not satisfied.

Convert nodeSelector to nodeAffinity.

Use In operator in node affinity.

Use multiple affinity expressions.

Schedule Pods across multiple zones.

Fix broken affinity configuration.

Verify affinity rules using kubectl describe.

7️⃣ Resource Limits (10)

Set CPU and memory requests for a Pod.

Set CPU and memory limits for a Pod.

Identify why Pod is OOMKilled.

Fix a Pod exceeding its CPU limit.

Create a Pod with guaranteed QoS.

Create a Pod with burstable QoS.

Identify QoS class of existing Pods.

Update resource limits in a Deployment.

Observe throttling behavior.

Fix a Pod stuck in Pending due to insufficient resources.

8️⃣ DaemonSets (10)

Create a DaemonSet running nginx.

Verify DaemonSet Pods on all nodes.

Exclude DaemonSet from master nodes.

Modify DaemonSet to use nodeSelector.

Identify why DaemonSet is not running on a node.

Update DaemonSet image.

Roll back DaemonSet update.

Delete a DaemonSet without deleting Pods.

Convert Deployment to DaemonSet.

Observe DaemonSet behavior when new node is added.

9️⃣ Static Pods (10)

Identify static Pods running on a node.

Locate static Pod manifests.

Create a static Pod running busybox.

Modify static Pod and observe behavior.

Delete a static Pod.

Identify difference between static and API Pods.

Fix static Pod crashing repeatedly.

Verify kubelet manages static Pods.

Convert static Pod to normal Pod.

Restart kubelet and observe static Pods.

🔟 Priority Classes (10)

Create a PriorityClass named high-priority.

Assign priority class to a Pod.

Observe Pod preemption behavior.

Identify which Pod was preempted.

Modify Deployment to use PriorityClass.

List all PriorityClasses.

Set a global default PriorityClass.

Prevent Pod from being preempted.

Fix a Pod with invalid priority class.

Compare scheduling between high and low priority Pods.

1️⃣1️⃣ Multiple Schedulers (10)

Identify default scheduler.

Deploy a second scheduler.

Configure Pod to use custom scheduler.

Verify scheduler logs.

Fix Pod stuck due to missing scheduler.

Run two schedulers simultaneously.

Compare scheduling behavior.

Identify scheduler used by a Pod.

Disable default scheduler temporarily.

Troubleshoot scheduler conflicts.

1️⃣2️⃣ Scheduler Profiles (10)

Identify scheduler profiles in kube-scheduler config.

Create a new scheduler profile.

Assign profile to a Pod.

Verify profile selection.

Modify scoring plugins.

Enable/disable scheduler plugins.

Troubleshoot profile mismatch.

Compare default vs custom profile behavior.

Validate scheduler configuration file.

Restart scheduler safely.

1️⃣3️⃣ Admission Controllers (10)

List enabled admission controllers.

Enable a new admission controller.

Identify controller blocking Pod creation.

Disable an admission controller.

Observe behavior of LimitRanger.

Observe behavior of ResourceQuota.

Fix Pod rejected by admission controller.

Verify admission controller order.

Identify mutating controllers.

Identify validating controllers.

1️⃣4️⃣ Validating & Mutating Admission Controllers (10)

Identify MutatingWebhookConfiguration.

Identify ValidatingWebhookConfiguration.

Create a validating webhook.

Create a mutating webhook.

Observe object mutation.

Block Pod creation using validation.

Troubleshoot webhook TLS issue.

Disable webhook temporarily.

Fix failing webhook service.

Verify webhook execution order.
