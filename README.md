
# Домашнее задание к занятию «Helm» - Морозов Александр

### Цель задания

В тестовой среде Kubernetes необходимо установить и обновить приложения с помощью Helm.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение, например, MicroK8S.
2. Установленный локальный kubectl.
3. Установленный локальный Helm.
4. Редактор YAML-файлов с подключенным репозиторием GitHub.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция](https://helm.sh/docs/intro/install/) по установке Helm. [Helm completion](https://helm.sh/docs/helm/helm_completion/).

------

### Задание 1. Подготовить Helm-чарт для приложения

1. Необходимо упаковать приложение в чарт для деплоя в разные окружения. 
2. Каждый компонент приложения деплоится отдельным deployment’ом или statefulset’ом.
3. В переменных чарта измените образ приложения для изменения версии.

### Ответ:
1. Создаем Helm 
```
helm crete netology
```

2. Подготовим манифесты:
- [deployment.yml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/templates/deployment.yml) 
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Chart.Name }}
  labels:
    app: {{ .Values.app }}
spec:
  replicas: {{ .Values.repl }}
  selector:
    matchLabels:
      app: {{ .Values.app }}
  template:
    metadata:
      labels:
        app: {{ .Values.app }}
    spec:
      containers:
      - name: {{ .Values.image.namenginx }} 
        image: {{ .Values.image.namenginx }}:{{ .Values.image.tag | default .Chart.AppVersion }}
      - name: {{ .Values.image.namenetworkmultitool }}  
        image: {{ .Values.image.imagenetworkmultitool }}
        env:
          - name: HTTP_PORT
            value: "{{.Values.image.networkmultitool.port}}"
```

- [service.yml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/templates/service.yml)
```
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc{{ .Chart.Name }}
spec:
  ports:
  - name: {{ .Values.svc.nginxsvc }}
    port: {{ .Values.svc.port }}
  selector:
    app: {{ .Values.app }}
```
- [values.yaml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/values.yaml)
```
namespace: app
app: main
name: netology-deployment
image:
  namenginx: nginx
  tag: ""
  namenetworkmultitool: network-multitool
  imagenetworkmultitool: wbitt/network-multitool
  networkmultitool:
    port: " 8080 "
repl : 3  
svc:
  nginxsvc: nginx-svc
  port: 80
```

- [Chart.yaml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/Chart.yaml)
```
apiVersion: v2
name: chart1
description: A Helm chart for Kubernetes

type: application
version: 0.1.1
appVersion: "1.16.0"
```

3. Проверяем чарт
![alt text](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/img/1.png)

4. Изменим версию приложения в [value.yaml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/value.yaml)
```
namespace: app
app: main
name: netology-deployment
image:
  namenginx: nginx
  tag: "1.19.0"
  namenetworkmultitool: network-multitool
  imagenetworkmultitool: wbitt/network-multitool
  networkmultitool:
    port: " 8080 "
repl : 3  
svc:
  nginxsvc: nginx-svc
  port: 80
```

5. Проверим чарт 
![alt text](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/img/2.png)

Видим что версия Nginx изменилась с версии 1.16.0 на 1.19.0

------
### Задание 2. Запустить две версии в разных неймспейсах

1. Подготовив чарт, необходимо его проверить. Запуститe несколько копий приложения.
2. Одну версию в namespace=app1, вторую версию в том же неймспейсе, третью версию в namespace=app2.
3. Продемонстрируйте результат.

### Ответ
1. Запускаем несколько копий приложения. Между запуском копий приложения в одном NS меняем в [Chart.yaml](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/helm/netology/Chart.yaml) Name и номер Version
![alt text](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/img/3.png)

2. Проверяем версию Chart и состояние Deploy
![alt text](https://github.com/Mars12121/kuber-homeworks_2.4/blob/main/img/4.png)


### Правила приёма работы

1. Домашняя работа оформляется в своём Git репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl`, `helm`, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.

