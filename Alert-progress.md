Monitoring:
# Implemented:
1. API for notifier and project/cluster Alert  (tested)
2. Deploy alertmanager to cluster by the controller (tested)
3. Mute/unmute/active/deactive action for alert  (tested)
4. add pre-can system alert rules without notifier when new cluster is added  (tested)
5. Alert rule:  
* Pod: Not running/Not scheduled/Restarted (tested)
* Node: kubelet not ready (not test)
* System component: etcd/scheduler/contoller-manager(not test)

# TODO:
1. support test action for notifier
2. Alert rule:
* Node: disk/cpu/mem usage
* System component: networking/dns

