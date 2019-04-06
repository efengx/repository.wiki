1, kubernetes time zone is inconsistent
```
% minikube ssh -- docker run -it --rm --privileged --pid=host alpine nsenter -t 1 -m -u -n -i date -u $(date -u +%m%d%H%M%Y)
% sudo systemsetup -gettimezone
% minikube ssh -- sudo ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
% minikube ssh -- sudo date -s 23:52:23
```

2, chrome print delete header/footer
```html
<style type="text/css" media="print">
 @page 
 {
   size: auto;/* auto is the initial value */
   margin: 0mm;/* this affects the margin in the printer settings */
 }
</style>
```