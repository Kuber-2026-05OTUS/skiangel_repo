## подготовка ##

Выполняем действия из предыдущего урока.
Все предыдущие действия и последующие, описанные здесь, собрад в start.sh
Можно просто запустить этот сценарий в директории с манифестами.

## Добавлено в этом модуле ##

### Слоздание кастомного StorageController###
```
kubectl apply -f StorageClassCustom.yaml
```

```
$ kubectl get sc -o wide
NAME                 PROVISIONER                RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION   AGE
standard (default)   k8s.io/minikube-hostpath   Delete          Immediate           false                  6d3h
standard-retain      k8s.io/minikube-hostpath   Retain          Immediate           false                  6d2h
```
Второй - наш

```
default       nginx-service   ClusterIP      10.102.204.123   <none>        80/TCP                       24m
```

### Создаем PVC ###

```
$ kubectl apply -f pvc_3g.yaml
$ kubectl get pvc -o wide
NAME             STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      VOLUMEATTRIBUTESCLASS   AGE    VOLUMEMODE
first-pv-claim   Bound    pvc-ef460ec9-3069-40c2-a040-5c89a962a200   3Gi        RWO            standard-retain   <unset>                 6d2h   Filesystem
```

### Изменения в deployment.yaml:

```
     volumes:
        - name: html
          persistentVolumeClaim:
            claimName: first-pv-claim
```
