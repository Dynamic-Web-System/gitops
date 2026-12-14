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

## TLS certificate

The site `app.group-17-m7011e-ltu.se` uses one Let's Encrypt certificate, managed by
[cert-manager](https://cert-manager.io) (installed in the cluster, namespace `cert-manager`).

### How it is issued

- The ClusterIssuer `letsencrypt-prod` talks to Let's Encrypt with the ACME protocol and proves that we
  control the domain with the **HTTP-01** challenge, answered through Traefik.
- Only the Keycloak Ingress requests the certificate: it carries the annotation
  `cert-manager.io/cluster-issuer: letsencrypt-prod`
  ([`infra/keycloak/templates/ingress.yaml`](infra/keycloak/templates/ingress.yaml), values in
  [`infra/keycloak/values.yaml`](infra/keycloak/values.yaml)). cert-manager creates a `Certificate` from it and
  stores the key and certificate in the Secret `app-tls-prod`.
- All other Ingress objects (front end and services) use the same host and only **reference** that Secret
  (`ingress.tlsSecretName` in `apps/*/values.yaml`). They must not request it too: several Ingress objects
  requesting the same certificate would fight over the Secret and waste Let's Encrypt rate limits.
- Traefik terminates TLS with this certificate. Plain HTTP is redirected (`301`) to HTTPS by a Traefik
  `redirectScheme` middleware created for each Ingress
  ([`charts/microservice/templates/ingress.yaml`](charts/microservice/templates/ingress.yaml)).

### Automatic renewal

Let's Encrypt certificates are valid for 90 days. cert-manager renews the certificate automatically when one
third of its lifetime is left (about 30 days before expiry), with no manual step:

1. it creates a temporary pod and Ingress that answer `/.well-known/acme-challenge/<token>` over HTTP;
2. Let's Encrypt fetches that URL and checks the answer;
3. cert-manager stores the new certificate in `app-tls-prod` and deletes the temporary objects;
4. Traefik picks up the new Secret without a restart.

The HTTPS redirect does not block the challenge: the temporary Ingress has a longer, more specific path, so
Traefik routes the challenge to it first.

### Check the certificate

```bash
kubectl -n app get certificate                       # READY must be True
kubectl -n app describe certificate app-tls-prod     # Not After, Renewal Time, events
kubectl -n app get challenges                        # only present while a renewal is running
```

From any machine:

```bash
echo | openssl s_client -connect app.group-17-m7011e-ltu.se:443 -servername app.group-17-m7011e-ltu.se 2>/dev/null \
  | openssl x509 -noout -issuer -dates
```

If the certificate stays not ready, read `kubectl describe certificate` and `kubectl get challenges` before
changing anything: Let's Encrypt production has strict rate limits, so deleting and recreating the certificate in
a loop can block new certificates for days.
