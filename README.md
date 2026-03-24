# DevOps Test Tasks

## Последовательность действий для подготовки к тестированию

### 1. Клонирование репозитория
### 2. Создание ветки кандидата

Создайте ветку с именем в формате `candidate/{login}` или `candidate/{name}`:

### 3. Создайте Pull Request (Merge Request) в ветку `main` через интерфейс GitLab/GitHub


**Порядок работы:**
1. Прочитать очередной вопрос или задание
2. Указать в комментарии к коду как вы бы его выполнили, если задача решается на определенной строке - укажите комментарий там


**Примечание:** Все изменения должны быть выполнены в вашей ветке `candidate/{login}` и отправлены через Pull Request для ревью.

## Задания

1. **Health Checks**
   - В файле `demo/.helm/charts/backend/templates/deployment.yaml` отсутствуют `livenessProbe` и `readinessProbe`, хотя в `frontend` они присутствуют.
   - **Вопросы:** Почему? Как это влияет на production?

2. **Resource Limits и QoS**
   - В `prod-back/helmrelease.yaml` у backend указано `requests.memory: 256Mi`, но `limits.memory: 3Gi`.
   - **Вопросы:** Это нормально? Что произойдет при OOM? Какие QoS-классы будут присвоены?

3. **Image Policy Strategy**
   - В `flux-imagepolicy.yaml` для prod-backend используется `alphabetical: order: asc`.
   - **Вопросы:** Это безопасно для production? Что лучше использовать?

4. **Flux Sync Interval**
   - В `helmrelease.yaml` установлен `interval: 1m`.
   - **Вопросы:** Это оптимально? Что произойдет при частых изменениях в Helm chart?

5. **Secrets Management**
   - В `helmrelease.yaml` есть закомментированные секреты в `values.env` и `values.secrets`.
   - **Вопрос:** Как правильно управлять секретами в Helm?

6. **CI/CD Pipeline Testing**
   - Jobs запускаются только при изменениях в определенных путях.
   - **Вопросы:** Что произойдет, если изменить только `.gitlab-ci.yml`? Как протестировать изменения в CI?

7. **Hardcoded Secrets**
   - В `template/helmrelease.yaml` (строка 30) есть хардкод секрета `APP_SECRET: ogo_vot_eto_daaaa_f1` в values. Это в Git.
   - **Вопрос:** Какой риск?

8. **Centralized Logging**
   - В deployment нет настроек логирования.
   - **Вопрос:** Как организовать централизованное логирование для всех компонентов?

9. **Rollback Strategy**
   - **Вопросы:** Как откатить HelmRelease в Flux, если новый деплой сломал production? Сколько времени займет?

10. **Disaster Recovery**
    - **Вопросы:** Как восстановить кластер, если он полностью упал? Что нужно бэкапить?