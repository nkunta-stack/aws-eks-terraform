# Operational Runbooks

These are procedure templates. Update commands and expected outcomes after testing them in our cluster.

## Check overall cluster health

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
kubectl top nodes
kubectl top pods -A
```

## Investigate a failing pod

```bash
kubectl get pod <pod-name> -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Check image, command/arguments, environment/configuration, probes, resource requests/limits, volume mounts, permissions, and application logs.

## Investigate a NotReady node

```bash
kubectl describe node <node-name>
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
```

Correlate Kubernetes node conditions with EC2 instance status, networking, disk, memory, kubelet, and container-runtime health. Do not terminate or replace a node before checking workload capacity and disruption impact.

## Safely drain a node

Before draining, check replicas, PodDisruptionBudgets, available capacity, and stateful workloads.

```bash
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets
kubectl get nodes
kubectl get pods -A -o wide
```

Only uncordon a node if it is healthy and intended to return to service:

```bash
kubectl uncordon <node-name>
```

Do not use eviction-bypass flags to force a drain without understanding the impact on PDBs and workloads.

## Check a deployment rollout

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
```

Rollback only after confirming the previous revision is valid:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

## Incident record template

- Date/time:
- Environment/region:
- Alert or symptom:
- User/application impact:
- Affected resources:
- Evidence (events/logs/metrics):
- Root cause:
- Recovery steps:
- Verification:
- Follow-up prevention:
- Documentation/code links:
