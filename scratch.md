Orchestration -> Airflow
Scheduler replicas 2
workers replicas 1
webserver replicas 2
triggerer replicas 1
API server replicas 2
dag processor replicas 1
executor: CeleryExecutor with Redis Broker
Dependencies: postgres (metadata), redis (celery broker), git (dag sync)

Data Governance -> DataHub
datahub-gms replicas 1
datahub-frontedn replicas 2
datahub-mae-consumer replicas 1
datahub-mce consumer replicas 1
acryl-datahub-actions replicas 1
authentication: OIDC via keycloak
kafka: tls-enabled connection
elasticsearch
postgres

CDC -> Apache Kafka
Kakfa UI replicas 2

Distributed query engine -> Trino
public cluster -> coordninator replicas 1
public cluster -> workers replicas 2
internal cluster -> coordinator replicas 1
internal cluster -> coordinator replicas 1
query max memory per node to be set
oidc authentication via keycloak
opa integration for policy bases authorization
dynamic catalog loading via label selector

object storage -> Ceph s3
Metastore config: hive cluster -> hive-datalake with replicas 2, connector iceberg

SQL client:
cloudbeaver replicas 2

BI -> Apache superset with redis ha proxy
authentication with OAuth2 with keycloak

Secrets vault -> hashicorp vault

Container image registry
Quay registry


