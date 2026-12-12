# GitOps

## RabbitMQ

To access the RabbitMQ interface run:

```sh
kubectl --kubeconfig ~/.kube/config -n app port-forward svc/rabbitmq 15672:15672
```

Then the interface will be available at <http://localhost:15672>.
