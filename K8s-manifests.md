# 總覽
現在專案底下有一個`manifests`的資料夾，裡面提供了要把這個app部屬到一個K8s叢集所需要的檔案。

你需要以下的東西：
- 一個K8s叢集（[GKE](https://cloud.google.com/kubernetes-engine?hl=zh-TW) 或 [kind](https://kind.sigs.k8s.io/docs/user/quick-start/)）
- 能控制叢集的工具（[kubectl](https://kubernetes.io/docs/reference/kubectl/)）

確保你的kubectl能控制你的叢集以後，apply所以有的manifests到叢集裡面：
```bash
kubectl apply -f <file1>,<file2>,...
```

## 本地叢集部屬
你需要把request forward進docker容器運行的虛擬機（如果你已經是用Linux的話應該就不用）：
```bash
kubectl port-forward svc/reverse-proxy 8080:80
```
這個時候瀏覽器直接localhost:8080應該就會有畫面了。


