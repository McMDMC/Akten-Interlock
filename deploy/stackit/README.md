# akten-interlock auf STACKIT Kubernetes Engine (SKE)

Der MCP-Server läuft als **clusterinterner Dienst**. Ein Agent-Orchestrator im selben
Cluster ruft ihn über Streamable HTTP auf. Es gibt keinen öffentlichen Endpunkt.

```text
Orchestrator-Pod ──(NetworkPolicy: nur mit Label)──► Service akten-interlock:8765 ──► Pod
  akten-interlock.de/client=erlaubt                   ClusterIP, kein Ingress          1 Replica
                                                                                     PVC: Audit + Sperrzustand
```

## Warum so

Der Server prüft **keine Tokens**. Deshalb lehnt `akten-interlock mcp` jede
Nicht-Loopback-Adresse ab, solange nicht `--ohne-auth-im-netz` gesetzt ist. In diesem
Deployment übernimmt die Netzgrenze die Zugangskontrolle:

| Schicht | Was sie tut |
| --- | --- |
| `Service` vom Typ `ClusterIP` | Von außerhalb des Clusters nicht erreichbar |
| `NetworkPolicy` | Rein nur von Pods **und** Namespaces mit `akten-interlock.de/client=erlaubt`, nur Port 8765. Raus: nichts |
| `--erlaubte-hosts` | Nur Anfragen an den Service-Namen. Andere Host-Header bekommen `421`, Anfragen mit `Origin`-Header `403` |
| Pod | `restricted` Pod Security, kein Root, Root-Dateisystem nur lesbar, keine Capabilities, kein ServiceAccount-Token |
| Policy (`akte.toml`) | Rolle `posteingang`: ablegen nur nach Identitätsprüfung, Export ist kein Werkzeug |

SKE setzt NetworkPolicy durch, mit Calico (Standard) oder Cilium als CNI. Sollen
Anfragen von außerhalb des Clusters kommen, gehört ein Gateway mit Authentifizierung
davor (z. B. `interlock mcp-http` aus agent-interlock hinter einem OIDC-Proxy). Das ist
hier bewusst nicht enthalten.

**Eine Instanz.** Audit-Kette und Sperrzustand (Lockout, Not-Halt) sind Dateien mit einem
Schreiber. Deshalb `replicas: 1` und `strategy: Recreate`. Nicht hochskalieren.

## Ausrollen

1. Image in die STACKIT Container Registry schieben (Projekt dort vorher anlegen):

   ```bash
   docker build -t registry.onstackit.cloud/PROJEKT/akten-interlock:0.2.0 .
   docker login registry.onstackit.cloud
   docker push registry.onstackit.cloud/PROJEKT/akten-interlock:0.2.0
   ```

2. In `kustomization.yaml` unter `images` `PROJEKT` ersetzen. Ist das Registry-Projekt
   privat, ein `imagePullSecret` im Namespace `akten` anlegen und im Deployment eintragen.

3. Ausrollen und prüfen:

   ```bash
   kubectl apply -k deploy/stackit
   kubectl -n akten rollout status deploy/akten-interlock
   ```

4. Orchestrator freischalten: seinen Namespace **und** seine Pods labeln.

   ```bash
   kubectl label namespace ORCHESTRATOR-NS akten-interlock.de/client=erlaubt
   # im Pod-Template des Orchestrators:
   #   metadata.labels: { akten-interlock.de/client: erlaubt }
   ```

   MCP-Endpunkt für den Orchestrator:
   `http://akten-interlock.akten.svc.cluster.local:8765/mcp`

## Audit prüfen

```bash
kubectl -n akten exec deploy/akten-interlock -- akten-interlock audit-pruefen /daten/audit.jsonl
```

## Grenzen

- Die Beispielakten (`akten.json`) sind synthetisch. Echte Akten kommen aus dem
  Fachverfahren und gehören nicht in eine ConfigMap.
- Transport im Cluster ist HTTP. Wer Verschlüsselung zwischen Pods braucht, nimmt ein
  Service Mesh oder Ciliums transparente Verschlüsselung.
- Nicht in einem echten SKE-Cluster getestet. Die CI baut die Manifeste mit
  `kubectl kustomize` und das Image mit Docker. Host- und Origin-Prüfung sind lokal und
  per Test geprüft.
