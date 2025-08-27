# Kubernetes SRE Optimal Deployment 🚀

## Описание проекта
Этот репозиторий содержит **оптимальное production-ready решение** для развертывания веб-приложения в Kubernetes, разработанное в соответствии с принципами Site Reliability Engineering (SRE). Решение учитывает:

- **Мультизональный кластер**: 3 зоны, 5 нод для максимальной отказоустойчивости.
- **Время инициализации**: 5-10 секунд с поддержкой burst CPU.
- **Нагрузка**: Пиковая на 4 пода днем, низкая ночью; стабильное потребление 0.1 CPU и 128Mi памяти.
- **Цели SRE**: Zero-downtime деплойменты, autoscaling, resource efficiency и high availability (HA).

Решение реализовано в одном YAML-манифесте (`deployment.yaml`), который включает Deployment, Service, HPA и PDB. Это минималистичный, но полный setup, подходящий для реального production.

## Почему это идеальное решение? 🤔
- **Отказоустойчивость**: Распределение по зонам (TopologySpreadConstraints) и нодам (PodAntiAffinity) обеспечивает выживание даже при падении зоны или ноды.
- **Autoscaling**: HPA на CPU с кастомным поведением — агрессивное вверх для пиков, медленное вниз для стабильности ночью.
- **Resource optimization**: Requests/limits настроены на burst init и steady-state, минимизируя затраты.
- **Probes**: Liveness/readiness с задержкой для init time, предотвращая downtime.
- **Updates**: RollingUpdate с PDB для seamless деплойментов.
- **Альтернативы**: Не использовали VPA (вертикальное масштабирование), так как нагрузка горизонтальная. Если app stateful — замените на StatefulSet.

## Требования
- Kubernetes кластер версии 1.20+ с поддержкой autoscaling/v2.
- Metrics Server установлен для HPA (CPU metrics).
- Ваш Docker-образ приложения готов (замените в YAML).

## Инструкции по использованию 📋
1. **Клонируйте репозиторий**:
`git clone https://github.com/Sergey171184/kubernetes-sre-optimal-deployment.git`
`cd kubernetes-sre-optimal-deployment`

2. **Настройте YAML**:
- Замените `image: your-app-image:latest` на ваш образ.
- Укажите реальные порты и пути для probes (/health, /ready).
- Если нужен внешний доступ, измените Service type на LoadBalancer.

3. **Примените манифест**:
`kubectl apply -f deployment.yaml`

4. **Мониторинг**:
- Проверьте поды: `kubectl get pods -l app=mindbox-app`
- Масштабирование: `kubectl get hpa mindbox-app-hpa`
- Логи: `kubectl logs -l app=mindbox-app`

5. **Тестирование**:
- Симулируйте нагрузку (например, с hey или locust) и наблюдайте autoscaling.
- Проверьте HA: Удалите ноду/зону и убедитесь в доступности.

## Возможные улучшения 🔧
- **Ingress**: Добавьте для HTTPS и routing (если несколько сервисов).
- **Secrets/ConfigMaps**: Для конфигурации (не в задаче).
- **Monitoring**: Интегрируйте Prometheus для custom metrics.
- **CI/CD**: Используйте ArgoCD или Flux для gitops-деплойментов.