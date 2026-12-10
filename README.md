# Elastic GitHub Connector on OpenShift

Deploys a self-managed Elastic GitHub content connector on OpenShift using the OpenShift web console, then validates the connector-managed index `content-github-4559`.

**Scope:** Steps 1–11 stop after source synchronization and field inspection.

## 1. Collect the Required Values

- Encoded Elasticsearch API key generated from the existing connector page.
- Connector ID: `ZyoTQaEB9xEWdNxbA455`
- Connector-managed index: `content-github-4559`
- Elasticsearch endpoint: `---YOUR ELASTIC ENDPOINT----`
- Elastic connector image version matching the Elasticsearch cluster version. The examples assume `9.4.2`.
- GitHub App credentials or a GitHub Personal Access Token.

Existing Kibana connector page:

```
https://---YOUR KIBANA ENDPOINT----/app/elasticsearch/content/connectors/ZyoTQaEB9xEWdNxbA455
```

> **Security:** Use the encoded Elasticsearch API key in `config.yml`. Do not place a GitHub token in the Elasticsearch `api_key` field.

## 2. Create or Select the OpenShift Project

1. Sign in to the OpenShift web console.
2. Choose **Administrator** from the perspective selector.
3. Open **Home → Projects**.
4. Select **Create Project**.
5. Enter the values below and select **Create**.

| Field        | Value                                  |
|--------------|----------------------------------------|
| Name         | `elastic-connectors`                   |
| Display name | `Elastic Connectors`                   |
| Description  | `Self-managed Elastic content connectors` |

If the project already exists, select `elastic-connectors` in the project selector instead of recreating it.

## 3. Create the Service Account

6. In the Administrator perspective, open **User Management → ServiceAccounts**. In some console versions this is shown under **Workloads → ServiceAccounts**.
7. Confirm that the `elastic-connectors` project is selected.
8. Select **Create ServiceAccount**.
9. Enter `elastic-github-connector` as the name.
10. Select **Create**.

No additional RoleBinding is required for the connector process. It reads its mounted Secret and makes outbound connections to Elasticsearch and GitHub.

## 4. Create the Connector Configuration Secret

Preferred method: Import YAML.

11. Change to the **Developer** perspective.
12. Select the `elastic-connectors` project.
13. Open **+Add → Import YAML**.
14. Paste the resource below.
15. Replace the API-key placeholder with the encoded key generated for the connector.
16. Select **Create**.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: elastic-github-connector-config
  namespace: elastic-connectors
  labels:
    app.kubernetes.io/name: elastic-github-connector
type: Opaque
stringData:
  config.yml: |
    elasticsearch:
      host: "----- YOUR ELASTIC ENDPOINT-----"
      api_key: "REPLACE_WITH_ENCODED_ELASTICSEARCH_API_KEY"
      ssl:
        enabled: true
        verify: true
    connectors:
      - connector_id: "ZyoTQaEB9xEWdNxbA455"
        service_type: "github"
```

> **API-key format:** Normally enter only the encoded key value. Do not prefix it with `ApiKey ` unless the Elastic connector page explicitly provides that format.

## 5. Verify the Secret

17. Open **Workloads → Secrets**.
18. Select `elastic-github-connector-config`.
19. Open the **Data** tab.
20. Confirm that the Secret contains the key `config.yml`.
21. Do not expose the decoded value in screenshots, support tickets, or source control.

## 6. Create the Connector Deployment

22. Remain in the Developer perspective.
23. Confirm that `elastic-connectors` is selected.
24. Open **+Add → Import YAML**.
25. Paste the Deployment below.
26. Select **Create**.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elastic-github-connector
  namespace: elastic-connectors
  labels:
    app.kubernetes.io/name: elastic-github-connector
    app.kubernetes.io/component: content-connector
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app.kubernetes.io/name: elastic-github-connector
  template:
    metadata:
      labels:
        app.kubernetes.io/name: elastic-github-connector
        app.kubernetes.io/component: content-connector
    spec:
      serviceAccountName: elastic-github-connector
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: elastic-github-connector
          image: docker.elastic.co/integrations/elastic-connectors:9.4.2
          imagePullPolicy: IfNotPresent
          command:
            - /app/bin/elastic-ingest
          args:
            - -c
            - /config/config.yml
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "2"
              memory: 2Gi
          volumeMounts:
            - name: connector-config
              mountPath: /config
              readOnly: true
            - name: connector-temp
              mountPath: /tmp
      volumes:
        - name: connector-config
          secret:
            secretName: elastic-github-connector-config
            defaultMode: 0440
        - name: connector-temp
          emptyDir:
            sizeLimit: 1Gi
```

> **Version check:** The example uses `elastic-connectors:9.4.2`. In Kibana Dev Tools, run `GET /` and replace the image tag if the Elasticsearch version is different.

No OpenShift Service or Route is required. The connector is a background worker that makes outbound connections.

## 7. Monitor the Pod in the OCP Console

**Developer perspective**

27. Open **Topology**.
28. Select `elastic-github-connector`.
29. Open the **Resources** tab.
30. Select the generated pod.
31. Open the **Logs** tab.

**Administrator perspective**

32. Open **Workloads → Pods**.
33. Select the pod whose name starts with `elastic-github-connector-`.
34. Open **Logs** and select the connector container if prompted.

Expected state:

- Pod phase: `Running`
- Ready: `1/1`

## 8. Confirm Connector Registration in Kibana

35. Open the existing Kibana connector page.
36. Confirm that the connector service changes from waiting or disconnected to connected.
37. Confirm the connector ID, service type, and index shown below.

- Connector ID: `ZyoTQaEB9xEWdNxbA455`
- Service type: `github`
- Index: `content-github-4559`

Optional validation in Kibana Dev Tools:

```
GET _connector/ZyoTQaEB9xEWdNxbA455
```

The response should identify `service_type` as `github` and `index_name` as `content-github-4559`.

## 9. Configure GitHub Authentication

38. Open the connector's **Configuration** page in Kibana.
39. Select GitHub Cloud or GitHub Enterprise Server.
40. Select GitHub App (recommended), or Personal Access Token for initial testing.
41. Enter the organization and approved repository scope.
42. Save the configuration.
43. Select **Test connection**.

Recommended GitHub App permissions:

- Repository contents: Read-only
- Repository metadata: Read-only
- Issues: Read-only
- Pull requests: Read-only
- Commit statuses: Read-only
- Organization members: Read-only

> **Repository scope:** Install the GitHub App only on approved repositories. Start with one documentation repository before expanding the scope.

## 10. Run the First Synchronization

44. On the Kibana connector page, open **Scheduling**.
45. Configure the synchronization schedule.
46. Select **Sync now** or **Full sync**.
47. Monitor synchronization status in Kibana.
48. At the same time, observe the connector pod **Logs** tab in OpenShift.

After completion, use Kibana Dev Tools:

```
GET content-github-4559/_count

GET content-github-4559/_search
{
  "size": 10,
  "_source": true
}

GET content-github-4559/_mapping
```

## 11. Validate the Synchronized GitHub Documents

Inspect representative documents and identify the actual source fields used by your connector version. Record the fields that represent:

- Document title
- Document body or extracted content
- GitHub URL
- Repository
- Branch
- Document type
- Access-control information
- Last updated timestamp

```
GET content-github-4559/_search
{
  "size": 20,
  "_source": true,
  "query": {
    "match_all": {}
  }
}

GET content-github-4559/_field_caps?fields=*
```

> **Important:** Do not assume that the document body field is named `body`. Record the exact fields returned by `content-github-4559` for subsequent processing and integration work.

## Completion Checklist

- [ ] Project `elastic-connectors` exists and is selected.
- [ ] Service account `elastic-github-connector` exists.
- [ ] Secret `elastic-github-connector-config` contains `config.yml`.
- [ ] Deployment `elastic-github-connector` is available.
- [ ] Pod is Running and Ready 1/1.
- [ ] Kibana shows connector `ZyoTQaEB9xEWdNxbA455` as connected.
- [ ] GitHub connection test succeeds.
- [ ] First full synchronization completes.
- [ ] `content-github-4559` contains synchronized documents.
- [ ] Actual content, title, URL, metadata, and ACL fields have been recorded.
