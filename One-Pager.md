## Why?
1-pagers are valuable project level planning and management documents that help succinctly outline the plan for the project. 

# Story
The security disciplines of Threat Intelligence, Hunt, Engineering, Incident Response, and Vulnerability Management are deeply and irrevocably intertwined. Deprecating one discipline with inadequate, inconvenient, or ineffective resources inevitably affects the other disciplines--sometimes by orders of magnitude. A common framework should be:

* designed for end user extensibility and iterative development
* optimized for polyglot programming preferences
* non-discriminatory between service and human needs
* workflow agnostic--> does not prescribe flows but rather rewards workflow reuse and extension

# Background 

# goals vs non-goals

* tool integration, not replication
* byo k8s, not a k8s distribution
* (goal) two continuously supported deployment patterns--devel and prod
* (goal) batteries included and safe defaults
* (goal) FOSS First, Always
* (goal) chatops, wikiops, ticketops friendly

# requirements and resources

* platform level 
  * k8s only
  * one service per namespace

* dev/engineering (CI/CD & SRE)
  * resource visualization with [weaveworks/scope](https://github.com/helm/charts/tree/master/stable/weave-scope)
  * [genuinetools/img](https://github.com/genuinetools/img) for builds
  * [kubeCI](https://www.kubeci.io/)
  * [gitlab](https://github.com/helm/charts/tree/master/stable/gitlab-ce) 
  * service health event routing using [eventrouter](https://github.com/helm/charts/tree/master/stable/eventrouter)

* monitoring
  * [elastic-k8s](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-quickstart.html)
  * [metricbeat-kubernetes](https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-module-kubernetes.html#metricbeat-module-kubernetese) for cluster metrics

* self sufficient authn
  * [ory/hydra](https://github.com/ory/hydra)

* knowledge & workflow management: 
  * [airflow](https://github.com/helm/charts/tree/master/stable/airflow)
  * [openCTI](https://github.com/OpenCTI-Platform)
  * [bookstack](https://github.com/helm/charts/tree/master/stable/bookstack)
  * thehive
  * cortex
  * Jira Client
  * Slack Bot

* Analytic Tools:
  * [cyberchef](https://github.com/gchq/CyberChef)
  * [binderhub](https://github.com/jupyterhub/binderhub/tree/master/helm-chart)

* data services
  * [elastic-k8s-operator](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-quickstart.html)
  * [minio](https://github.com/helm/charts/tree/master/stable/minio)
  * [arangodb-operator](https://github.com/arangodb/kube-arangodb)
  * [postgresql-operator](https://github.com/CrunchyData/postgres-operator)

