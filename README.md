# Домашнее задание к занятию «Запуск приложений в K8S»
Чтобы минимизировать вероятность конфликтов и не забивать адреса я повесил контейнеры на нестандартные порты.
## Задание 1
Создаём манифест [deployment-1.yaml](project/1/deployment-1.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ nano deployment-1.yaml
```
Создаём манифест [service-1.yaml](project/1/service-1.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ nano service-1.yaml
```
Создаём манифест [multitool-client.yaml](project/1/multitool-client.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ nano multitool-client.yaml
```
Запускаем деплой:
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f deployment-1.yaml
deployment.apps/web-multitool-deploy created
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl get pods
NAME                                    READY   STATUS    RESTARTS   AGE
web-multitool-deploy-7b49d96dfb-lg4gk   2/2     Running   0          2m57s
```
Количество подов до масштабирования:

<img src="img/1/%D0%9A%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE%20%D0%BF%D0%BE%D0%B4%D0%BE%D0%B2%20%D0%B4%D0%BE%20%D0%BC%D0%B0%D1%81%D1%88%D1%82%D0%B0%D0%B1%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.png" alt="Рисунок 1.1" width="auto" height="auto"></br>
Рисунок 1.1. Количество подов до масштабирования.</br>
Запускаем реплики:
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl scale deployment web-multitool-deploy --replicas=2
deployment.apps/web-multitool-deploy scaled
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl get pods
NAME                                    READY   STATUS    RESTARTS   AGE
web-multitool-deploy-7b49d96dfb-lg4gk   2/2     Running   0          19m
web-multitool-deploy-7b49d96dfb-pxhtq   2/2     Running   0          7s
```
Количнство подов после масштабирования:

<img src="img/1/%D0%9A%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE%20%D0%BF%D0%BE%D0%B4%D0%BE%D0%B2%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%20%D0%BC%D0%B0%D1%81%D1%88%D1%82%D0%B0%D0%B1%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.png" alt="Рисунок 1.2" width="auto" height="auto"></br>
Рисунок 1.2. Количество подов после масштабирования.</br>
Запускаем сервис и мультитул:
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f service-1.yaml
service/web-multitool-svc created
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f multitool-client.yaml
pod/multitool-client created
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl get pods,svc
NAME                                        READY   STATUS    RESTARTS   AGE
pod/multitool-client                        1/1     Running   0          75s
pod/web-multitool-deploy-7b49d96dfb-lg4gk   2/2     Running   0          30m
pod/web-multitool-deploy-7b49d96dfb-pxhtq   2/2     Running   0          10m
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)           AGE
service/kubernetes          ClusterIP   10.152.183.1     <none>        443/TCP           48d
service/web-multitool-svc   NodePort    10.152.183.103   <none>        18080:31080/TCP   85s
```
С помощью мультитула из терминала проверяем доступ к приложениям:

<img src="img/1/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0%20%D0%BA%20%D0%BC%D1%83%D0%BB%D1%8C%D1%82%D0%B8%D1%82%D1%83%D0%BB%D1%83.PNG" alt="Рисунок 1.3" width="auto" height="auto"></br>
Рисунок 1.3. Проверка доступа к приложениям с помощью мультитул через терминал.</br>
Также проверим доступ к приложениям из браузера компьютера с Windows:

<img src="img/1/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0%20%D1%87%D0%B5%D1%80%D0%B5%D0%B7%20%D0%B1%D1%80%D0%B0%D1%83%D0%B7%D0%B5%D1%80.png" alt="Рисунок 1.4" width="auto" height="auto"></br>
Рисунок 1.4. Проверка доступа к приложениям из браузера с внешнего узла.</br>

## Задание 2
Создаём манифест [deployment-2.yaml](project/2/deployment-2.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ nano deployment-2.yaml
```
Создаём манифест [service-2.yaml](project/2/service-2.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ nano service-2.yaml
```
Запускаем сначала один деплой без сервиса:
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f deployment-2.yaml
deployment.apps/nginx-init-deploy created
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl get pods
NAME                                    READY   STATUS     RESTARTS   AGE
multitool-client                        1/1     Running    0          26m
nginx-init-deploy-558b75458c-zj4kq      0/1     Init:0/1   0          20s
web-multitool-deploy-7b49d96dfb-lg4gk   2/2     Running    0          55m
web-multitool-deploy-7b49d96dfb-pxhtq   2/2     Running    0          36m
```
Поды в дашборде до запуска сервиса:

<img src="img/2/%D0%94%D0%BE%20%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0%20%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0.png" alt="Рисунок 2.1" width="auto" height="auto"></br>
Рисунок 2.1. До запуска сервисного приложения.</br>
Запускаем сервис и перезапускаем деплой:
```
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f service-2.yaml
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl apply -f deployment-2.yaml
deployment.apps/nginx-init-deploy created
tankist@ubuntu:~/tankist-kubernetes-hw-3$ kubectl get pods,svc
NAME                                        READY   STATUS    RESTARTS   AGE
pod/multitool-client                        1/1     Running   0          82m
pod/nginx-init-deploy-bcbdc4dfb-npdrg       1/1     Running   0          27s
pod/web-multitool-deploy-7b49d96dfb-lg4gk   2/2     Running   0          112m
pod/web-multitool-deploy-7b49d96dfb-pxhtq   2/2     Running   0          92m
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)           AGE
service/kubernetes          ClusterIP   10.152.183.1     <none>        443/TCP           48d
service/nginx-init-svc      NodePort    10.152.183.208   <none>        18090:31090/TCP   19m
service/web-multitool-svc   NodePort    10.152.183.103   <none>        18080:31080/TCP   83m
```
Поды в дашборде после запуска сервиса. Видно что деплой заработал.

<img src="img/2/%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%20%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0%20%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0.png" alt="Рисунок 2.2" width="auto" height="auto"></br>
Рисунок 2.2. После запуска сервисного приложения.</br>
Проверяем доступ к деплой приложению из браузера внешнего узла:

<img src="img/2/%D0%94%D0%BE%D1%81%D1%82%D1%83%D0%BF%20%D0%BA%20%D0%B2%D0%B5%D0%B1%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%83.png" alt="Рисунок 2.3" width="auto" height="auto"></br>
Рисунок 2.3. Доступ из браузера.</br>