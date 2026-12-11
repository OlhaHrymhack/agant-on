# Лабораторна №2: always-on агент стежить за DevLog

Курс Always-on Agents (fwdays). Агент [alwayson](https://github.com/triageagent-dev/alwayson) спостерігає за Kubernetes Events у локальному кластері KinD, застосунок — [DevLog](https://github.com/OlhaHrymhack/DevLog).

## Завдання і стан

| Завдання | Стан |
|---|---|
| 1. Власне середовище й агент (запуск із готового репо) | ✅ |
| 2а. MCP для k8s і GitHub | ✅ |
| 2б. Знайти коректну версію образу `atecontroller` (Agent Substrate) | ⛔ у роботі |

## Середовище

KinD (кластер `alwayson`), x-ray з Ollama `nomic-embed-text`, alwayson із Gemini.

| Що | Звідки |
|---|---|
| Сервіси на Graph | [x-ray/devlog-services.json](x-ray/devlog-services.json), карта `devlog-services` |
| Карта коду DevLog | `xray-parser graph snapshot -repo devlog=<шлях>`, карта `devlog` |
| Застосунок у кластері | [k8s/devlog.yaml](k8s/devlog.yaml) |

## MCP: k8s і GitHub

```bash
XRAY_MAP=devlog-services ./run-local.sh \
  --mcp-server=gh=https://api.githubcopilot.com/mcp/ \
  --reflection-prompt-seed=docs/reflection-system-prompt.md \
  --chat-prompt-seed=docs/chat-system-prompt.md \
  --reflection-model=gemini-3.5-flash-lite \
  --reflection-issue-actions
```

- `run-local.sh` — мій локальний скрипт: читає `.env`, додає k8s (`kubernetes-mcp-server`, `read_only = true`) та x-ray.
- GitHub: fine-grained токен лише на читання, змінна `MCP_GH_TOKEN` у `.env`, якого немає в git.
- alwayson дозволяє інструментам GitHub лише репозиторії `triageagent-dev` (`cmd/alwayson/main.go`). Я додала свій акаунт: [patches/alwayson-allow-owners.diff](patches/alwayson-allow-owners.diff).

![k8s працює, gh ще заблокований кодом](evidence/09-chat-k8s-gh-blocked.jpg)
![gh працює після зміни](evidence/10-chat-gh-ok.jpg)

## Інцидент 1: `devlog-db`

1. alwayson відкрив critical issue: под `devlog-db` у `ImagePullBackOff`.
2. Образ `registry.invalid/devlog-db:1` не може існувати: домен `.invalid`.
3. `managedFields` показує `kubectl-create`: Deployment створено вручну, у репозиторіях його немає.
4. DevLog використовує SQLite (файл), окремий сервер бази не потрібен.
5. Виправлення: зайвий Deployment видалено, натомість розгорнуто DevLog.

![Граф до виправлення](evidence/05-graph-before.jpg)
![Деталі issue](evidence/07-iss-1-details-before.jpg)

## Інцидент 2: DevLog (навмисна поломка для перевірки)

1. `kubectl set image deployment/devlog devlog=devlog:broken`.
2. alwayson побачив `ErrImagePull` і `ImagePullBackOff`, відкрив critical issue на сервісі `devlog`.
3. Виправлення **декларативне**: `kubectl apply -f k8s/devlog.yaml`. Правильна версія записана в маніфесті в репозиторії, а не набрана вручну в `set image`.
4. Перевірка: под `1/1 Running`, образ `devlog:d57a3fb`, `/api/health` відповідає `ok`.

Issues після відновлення на момент запису лишалися `open` ([14](evidence/14-issues-after-recovery.json)): reflection їх ще не закрив.

![Events](evidence/12-events-devlog-broken.jpg)
![Issues](evidence/13-issues-devlog.jpg)
![Graph](evidence/11-graph-devlog-broken.jpg)

## Як відтворити DevLog

Потрібні Docker, KinD (кластер `alwayson`), `kubectl` і клон DevLog (коміт `d57a3fb`). Команди запускати з теки `triage/`.

```bash
docker build -t devlog:d57a3fb <шлях до DevLog>
kind load docker-image devlog:d57a3fb --name alwayson
kubectl --context kind-alwayson -n default apply -f k8s/devlog.yaml
kubectl --context kind-alwayson -n default port-forward service/devlog 3000:3000
```

## Ще треба (2б)

- [ ] Розгорнути `atecontroller` з неіснуючим тегом образу.
- [ ] Агент через k8s MCP знаходить образ, що не завантажується.
- [ ] Агент через GitHub MCP перевіряє релізи [agent-substrate/substrate](https://github.com/agent-substrate/substrate/releases) і називає коректну версію.
- [ ] Виправити тег у маніфесті, застосувати, перевірити.
