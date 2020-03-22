# ORY 
> Open Source Identity Infrastructure and Services
> 사용자 관리, 권한 및 역할 관리, OAuth 2.0 및 OpenID

## ORY 프로젝트
- ORY Hydra
  - OAuth 2.0 및 OpenID Connect 공급자입니다.
- ORY Oathkeeper
  - 아이디 및 액세스 프록시입니다.
- ORY Keto
  - 액세스 제어 서버입니다.
- ORY Kratos
  - ID 관리 서버입니다.

 ![img](https://d33wubrfki0l68.cloudfront.net/d7b9fa0b24d95725465b7c765e0001f6c6fd39ce/67d8a/images/docs/ecosystem/ory-ecosystem.png)

## 특징

- 데이터저장
  -  RDBMS(PostgreSQL, MySQL, SQLite)에 저장
  - CockroachDB 베타
  - 메모리 (dsn 을 memory 로 지정)



## k8s install
- https://k8s.ory.sh/helm/
- https://github.com/ory/k8s
- https://k8s.ory.sh/helm/hydra.html
- https://k8s.ory.sh/helm/oathkeeper.html
- https://k8s.ory.sh/helm/hydra-maester.html
- https://k8s.ory.sh/helm/oathkeeper-maester.html

```
helm repo add ory https://k8s.ory.sh/helm/charts
helm repo update
```

개발 진행중인 것으로 보이고, hydra, oathkeeper 정도만 들어 있는 듯 함.
문서 부실.

## docker examples

docker 
https://github.com/ory/examples/tree/master/full-stack

```
git clone https://github.com/ory/examples.git ory-example
cd ory-example
make start-full-stack
```

5분 정도 대기후..
로그 확인
```
docker logs hydra-bc_postgresd_1
docker logs hydra-bc_keto-migrate_1
docker logs hydra-bc_oathkeeper-migrate_1
docker logs hydra-bc_hydra-migrate_1
docker logs hydra-bc_services_1
```

서비스 확인
```
$ curl http://localhost:4445/clients
$ curl http://localhost:4456/rules
$ curl http://localhost:4466/engines/acp/ory/exact/policies
$ curl http://localhost:4466/engines/acp/ory/exact/roles
```

## ORY Keto

Open Policy Agent 엔진을 사용
- https://github.com/open-policy-agent/opa
- https://www.openpolicyagent.org/docs/latest/

