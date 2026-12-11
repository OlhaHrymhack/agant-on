# Лабораторна №2: always-on агент стежить за DevLog

Курс Always-on Agents (fwdays). Агент [alwayson](https://github.com/triageagent-dev/alwayson) спостерігає за Kubernetes Events у локальному кластері KinD, застосунок — [DevLog](https://github.com/OlhaHrymhack/DevLog).

**Статус: у роботі.**

## Інцидент

alwayson відкрив `iss-1` (critical): под `devlog-db` у стані `ImagePullBackOff`.

- Образ `registry.invalid/devlog-db:1`: домен `.invalid` не існує, образ не завантажиться ніколи.
- `managedFields` показує `manager: kubectl-create`, тобто Deployment створено вручну, а не з маніфесту. У репозиторіях alwayson і DevLog його немає.
- DevLog використовує SQLite (файл), окремий сервер бази йому не потрібен.

**Виправлення:** зайвий Deployment `devlog-db` видалено, натомість розгорнуто сам DevLog.

`iss-1` після видалення не закривається сам: alwayson закриває issues лише через reflection із прапорцем `--reflection-issue-actions`.

## Як запустити

Потрібні Docker, KinD (кластер `alwayson`), `kubectl` і клон DevLog (коміт `d57a3fb`).

```bash
docker build -t devlog:d57a3fb <шлях до DevLog>
kind load docker-image devlog:d57a3fb --name alwayson
kubectl --context kind-alwayson -n default apply -f k8s/devlog.yaml
kubectl --context kind-alwayson -n default rollout status deployment/devlog
kubectl --context kind-alwayson -n default port-forward service/devlog 3000:3000
```

DevLog працює в demo-режимі, ключ OpenAI не потрібен. База лежить на PVC `devlog-data`.

## Докази

| Файл | Що показує |
|---|---|
| [01](evidence/01-devlog-db-deployment-before.yaml) | Deployment `devlog-db` до видалення |
| [02](evidence/02-devlog-db-pod-describe-before.txt) | `describe` пода |
| [03](evidence/03-default-events-before.txt) | Events `ImagePullBackOff` |
| [04](evidence/04-issues-before.json) | Issues агента |
| [08](evidence/08-devlog-deployed.txt) | DevLog після розгортання |

![Граф сервісів до виправлення](evidence/05-graph-before.jpg)
![Список issues](evidence/06-issues-before.jpg)
![Деталі iss-1](evidence/07-iss-1-details-before.jpg)

## Ще треба

- [ ] Побудувати карту коду DevLog в x-ray і перезапустити alwayson з `--xray-map=devlog`
- [ ] Закрити `iss-1` через reflection
- [ ] Перевірити, що події DevLog видно в Events та Issues
