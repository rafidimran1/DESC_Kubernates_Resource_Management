# Lab 1 · Fit a worker into the namespace budget

The API is already deployed. A developer now needs a worker Pod. Your job is to give the worker the **largest CPU request that still fits**, while preserving the API, the quota and every other worker value.

## Understand the budget

Open `02-quota.yaml`. The `spec.hard` map sets five independent ceilings. For these single-container Pods, add the values from the two container manifests to predict each resulting total. Admission succeeds only if all five totals fit. Quota measures declared resources even when the applications are idle. It also does not guarantee that a node has room to run an admitted Pod.

| Budget | Hard ceiling | Used by API | Worker starter asks for |
|---|---:|---:|---:|
| Pods | 2 | 1 | 1 |
| CPU requests | 500m | 200m | 400m |
| Memory requests | 256Mi | 96Mi | 128Mi |
| CPU limits | 1 core | 400m | 500m |
| Memory limits | 512Mi | 192Mi | 256Mi |

## 1. Establish the baseline

Run these commands from this folder on your practice cluster.

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-quota.yaml
kubectl describe quota team-budget -n desc-quota-lab
kubectl apply -f 03-api.yaml
kubectl get pod api -n desc-quota-lab -o wide
kubectl describe quota team-budget -n desc-quota-lab
```

Wait for quota status to show its hard values before creating the API Pod. After creation, check that Used reflects the API column above. Repeat the describe command if status is still updating.

## 2. Predict and observe the rejection

For each row, add the API and worker values. Write down which budget will be exceeded and by how much. Then submit the starter.

```bash
kubectl apply -f 04-worker.yaml
kubectl get pods -n desc-quota-lab
```

Expect a Forbidden response naming team-budget and the CPU request constraint. Save the error and confirm that only the API Pod exists. No worker resources were charged by this rejected request.

## 3. Repair and verify

Calculate the worker's maximum CPU request by subtracting the API request from the hard ceiling. Edit only `spec.containers[0].resources.requests.cpu` in `04-worker.yaml`. Keep the worker CPU limit at 500m.

```bash
kubectl apply -f 04-worker.yaml
kubectl wait -n desc-quota-lab --for=condition=Ready pod/api pod/worker --timeout=120s
kubectl get pods -n desc-quota-lab
kubectl describe quota team-budget -n desc-quota-lab
```

**Success check.** Both Pods are admitted. Used shows 2 Pods, 500m CPU requests, 224Mi memory requests, 900m CPU limits and 448Mi memory limits. Equivalent quantity formats are valid. Explain how the namespace can still have memory available yet reject another ordinary Pod.

**Submit** the edited manifest, original denial, final quota table and your explanation. Compare your edit with `solution/04-worker.yaml` after testing.

## Cleanup

```bash
kubectl delete -f 01-namespace.yaml
```

[Return to the resource management guide](../README.md)
