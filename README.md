# GitOps

## RabbitMQ

To access the RabbitMQ interface run:

```sh
kubectl --kubeconfig ~/.kube/config -n app port-forward svc/rabbitmq 15672:15672
```

Then the interface will be available at <http://localhost:15672>.

## Mailpit

Mailpit is a test mail server: it catches the e-mails sent by notification-service
instead of delivering them. Its web interface shows every e-mail, so it has no Ingress.

```sh
kubectl --kubeconfig ~/.kube/config -n app port-forward svc/mailpit 8025:8025
```

Then the inbox will be available at <http://localhost:8025>. E-mails are kept in memory
only: they are lost when the pod restarts.

## Monitoring

Prometheus collects the metrics of the services, RabbitMQ and the pods every 30 seconds;
Grafana shows them. Neither has an Ingress: use a port-forward.

### Grafana

```sh
kubectl --kubeconfig ~/.kube/config -n app port-forward svc/grafana 3000:3000
```

Then Grafana will be available at <http://localhost:3000>. Log in as `admin` with the
password from the `grafana-admin` Secret:

```sh
kubectl --kubeconfig ~/.kube/config -n app get secret grafana-admin -o jsonpath='{.data.GF_SECURITY_ADMIN_PASSWORD}' | base64 -d
```

The dashboards *ShareShelf services* (traffic, errors, latency, CPU and memory per pod,
e-mails) and *RabbitMQ* (messages per queue, consumers) are under **Dashboards**.

### Prometheus

```sh
kubectl --kubeconfig ~/.kube/config -n app port-forward svc/prometheus 9090:9090
```

Then Prometheus will be available at <http://localhost:9090>: **Status > Targets** shows
what is scraped, **Alerts** shows the alert rules (no Alertmanager: nothing is sent).
