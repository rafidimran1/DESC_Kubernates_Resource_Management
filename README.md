# Kubernetes resource management on K3s

Your team shares a cluster. You need to answer two questions before accepting another Pod. How much of the team's budget is still available? Is the size of each new container sensible? These labs let you make both decisions, trigger a rejection deliberately, and verify the smallest change that admits the workload.

| Practice folder | Policy scope | Trainee task |
|---|---|---|
| [01 · Resource quotas](01-resource-quotas/README.md) | Aggregate usage across one namespace | Fit a second Pod into the CPU request budget and prove the totals. |
| [02 · Limit ranges](02-limit-ranges/README.md) | Individual containers in one namespace | Inspect the resources Kubernetes adds to a Pod, then repair two out-of-range values. |

## Read the units first

A CPU request of `100m` means one tenth of a CPU core. `1000m` equals one core. Memory uses units such as `Mi` (mebibytes). Keep CPU and memory calculations separate.

A **request** is the amount the scheduler accounts for when deciding where a Pod fits. A **limit** constrains resource use when the container runs. CPU can be throttled at its limit. A container that exceeds its memory limit may be killed. A container can use more than its request when resources are available, up to its limit.

## ResourceQuota: how much may the team declare?

A ResourceQuota sets a separate ceiling for each resource listed in its hard budget. In lab 1, CPU requests, memory requests, CPU limits, memory limits and Pod count each have a ceiling. Every applicable total must fit. A team's idle API Pod still counts toward its declared CPU request. Read the Used and Hard columns with kubectl describe quota to decide whether another Pod fits.

## LimitRange: what may one container declare?

A LimitRange can supply missing requests and limits and constrain the sizes admitted. Lab 2 uses the Container type, so each container in a new Pod is checked individually. The policy has four entries: min, max, defaultRequest and default. A default fills an omitted value. An explicitly invalid value causes a rejection. Existing Pods retain the resources recorded when they were admitted.

## How the policies work together

Suppose a new one-container Pod omits all resource values. With lab 2's defaults, that container requests 100m CPU and 64Mi memory. If both policies are active in its namespace, those amounts count toward the namespace quota alongside its default limits and its Pod count. With only 50m of CPU requests remaining, admission would fail even though the container itself satisfies the LimitRange. The exercises use separate namespaces so you can observe each mechanism independently.

## Running the exercises

Use Bash, kubectl configured for your practice cluster, and permission to create namespaces, policies and Pods. One Ready, schedulable K3s node with room for the lab workloads and access to nginx:alpine is sufficient. Use fresh lab namespaces and one trainee per cluster or coordinate the fixed namespace names. These exercises use API objects and admission responses, so a metrics server is optional.

```bash
kubectl config current-context
kubectl get nodes
cd 01-resource-quotas
```

Open the folder README before applying its manifests. Apply them in the stated order: each starter includes an intentional admission failure. Save the error at the terminal. A rejected direct Pod creation leaves no Pod to inspect. If a Pod exists but stays Pending, inspect its events for scheduling or startup issues. Finish each lab with its cleanup command.

[Official ResourceQuota documentation](https://kubernetes.io/docs/concepts/policy/resource-quotas/) · [Official LimitRange documentation](https://kubernetes.io/docs/concepts/policy/limit-range/)
