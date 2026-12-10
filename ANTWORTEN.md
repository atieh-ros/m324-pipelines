# M324 – Pipelines mit GitHub Actions

Alle Workflows liegen im Ordner `.github/workflows`.

---

## 1 Workflow, Job, Step

### 1.1 Begriffe

| Begriff | Erklärung |
|---|---|
| Workflow | Ein automatisierter Ablauf, definiert in einer YAML-Datei im Ordner `.github/workflows`. Er wird durch ein Ereignis (`on:`, z. B. `push`) gestartet und besteht aus einem oder mehreren Jobs. |
| Job | Eine Gruppe von Steps, die zusammen auf einem Runner (einer virtuellen Maschine) laufen. Jobs laufen standardmässig parallel; mit `needs` legt man eine Reihenfolge fest. |
| Step | Ein einzelner Arbeitsschritt in einem Job: entweder ein Befehl (`run`) oder eine fertige Action (`uses`). Die Steps eines Jobs laufen nacheinander. |

### 1.2 Success und Failure

Ein Workflow mit 3 Jobs nacheinander, jeder Job mit 2 Steps:

1. **Success:** Alle 6 Steps sind erfolgreich, also werden alle 3 Jobs erfolgreich abgeschlossen.
2. **Failure:** Mindestens ein Step schlägt fehl (Exit-Code ungleich 0). Dann schlägt sein Job fehl, die restlichen Steps dieses Jobs laufen nicht mehr, und die nachfolgenden Jobs werden übersprungen (skipped).

### 1.3 Build- und Test-Jobs

Datei: `.github/workflows/aufgabe-1-3-build-test.yml`

- `build_1` und `build_2` haben kein `needs` und laufen darum parallel.
- `test_1` und `test_2` haben `needs: [build_1, build_2]` und starten erst, wenn beide Build-Jobs abgeschlossen sind.
- Jeder Job gibt mit `${{ github.job }}` seinen Namen aus.

### 1.4 Jobs mit Images

Datei: `.github/workflows/aufgabe-1-4-images.yml`

| Job | Ausführung |
|---|---|
| `hi_alpine` | `container: image: alpine` – die Steps laufen in einem Container aus dem Image `alpine` |
| `hi_busybox` | `container: image: busybox` – die Steps laufen in einem Container aus dem Image `busybox` |
| `hi_default` | kein `container` – die Steps laufen direkt auf dem Runner `ubuntu-latest` |

Mit `cat /etc/os-release` bzw. `uname -a` sieht man im Log, dass die Jobs in verschiedenen Umgebungen laufen.

---

## 2 Include, Variablen, Bedingungen

### 2.1 C++ kompilieren und testen

Dateien: `main.cpp` und `.github/workflows/aufgabe-2-1-cpp.yml`

- Job `build`: holt den Code (`actions/checkout`), kompiliert mit `g++ main.cpp -o hello` und speichert das Programm als Artifact (`actions/upload-artifact`).
- Job `test`: startet erst nach `build` (`needs: build`), lädt das Artifact herunter (`actions/download-artifact`) und führt das Programm aus.
- Jeder Job läuft auf einem neuen, leeren Runner. Darum muss das kompilierte Programm als Artifact von `build` an `test` übergeben werden.
- Artifacts verlieren die Ausführungsrechte, darum braucht es `chmod +x hello`.

### 2.2 Mehrere Workflow Files

Dateien: `.github/workflows/main.yml`, `workflow_1.yml`, `workflow_2.yml`

1. **Inhalte:**
   - `workflow_1.yml` und `workflow_2.yml` haben `on: workflow_call`. Sie starten nicht selbst, sondern nur, wenn ein anderer Workflow sie aufruft (Reusable Workflow).
   - `main.yml` startet bei `push` und ruft die beiden Workflows mit `uses: ./.github/workflows/workflow_1.yml` bzw. `workflow_2.yml` auf.
   - Alle drei haben einen Job, der den Namen des aktuellen Workflows ausgibt.
   - In einem aufgerufenen Workflow liefert `${{ github.workflow }}` den Namen des aufrufenden Workflows (`main`). Darum steht der Name in `workflow_1.yml` und `workflow_2.yml` direkt im Befehl.

2. **Printscreen:**

   ![Workflow main mit den Jobs print_name, call_workflow_1 und call_workflow_2](screenshots/2-2-main-workflow.png)

### 2.3 Variable auf Workflow-Ebene und auf Job-Ebene

Beispiel: `.github/workflows/aufgabe-2-3-variablen-ebenen.yml`

- Eine Variable auf **Workflow-Ebene** (`env:` ganz oben im Workflow) gilt für alle Jobs und Steps des Workflows.
- Eine Variable auf **Job-Ebene** (`env:` in einem Job) gilt nur in diesem einen Job.
- Haben beide denselben Namen, gilt im Job der Wert der Job-Variable: Sie überschreibt die Workflow-Variable.

Im Beispiel gibt `job_mit_eigener_variable` den Wert `job` aus und `job_ohne_eigene_variable` den Wert `workflow`.

### 2.4 Ausgabe mit Variablen

Datei: `.github/workflows/aufgabe-2-4-variablen.yml`

| Ausgabe | Variable |
|---|---|
| Name des Repositories | `$GITHUB_REPOSITORY` (gleich wie `${{ github.repository }}`) |
| Name des aktuellen Branches | `$GITHUB_REF_NAME` (gleich wie `${{ github.ref_name }}`) |
| Name des aktuellen Workflows | `$GITHUB_WORKFLOW` (gleich wie `${{ github.workflow }}`) |
| Name des aktuellen Jobs | `$GITHUB_JOB` (gleich wie `${{ github.job }}`) |

Diese Variablen stellt GitHub auf jedem Runner automatisch zur Verfügung.

### 2.5 Job nur im Branch deployment

Datei: `.github/workflows/aufgabe-2-5-deployment.yml`

1. **Workflow:**
   - `build`, `test` und `deployment` laufen nacheinander (`needs`).
   - Der Job `deployment` hat die Bedingung `if: github.ref_name == 'deployment'`. Er läuft nur im Branch `deployment`; in allen anderen Branches wird er übersprungen (skipped).

2. **Grafische Ansicht:**

   | Branch | Ergebnis |
   |---|---|
   | `main` | `build` und `test` erfolgreich, `deployment` übersprungen (grau) |
   | `deployment` | `build`, `test` und `deployment` erfolgreich |

   **Branch `main`:** Der Job `deployment` wird übersprungen.

   ![Workflow 2.5 im Branch main](screenshots/2-5-branch-main.png)

   **Branch `deployment`:** Alle drei Jobs laufen.

   ![Workflow 2.5 im Branch deployment](screenshots/2-5-branch-deployment.png)
