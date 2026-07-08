# GitHub Actions

O repositório segue o ciclo de versionamento do `oficina-auth-lambda`, mas publicando uma imagem da aplicação no ECR e fazendo rollout no EKS criado pelo `oficina-infra-k8s`. Os workflows não declaram GitHub Environment para evitar aprovações manuais nos jobs; variáveis e secrets de deploy devem ficar em nível de repositório ou organização.

Workflows disponíveis:

- `./.github/workflows/open-pr-to-main.yml`
- `./.github/workflows/deploy-app-lab.yml`

No fluxo principal da suíte, este workflow é disparado pelo encadeamento `oficina-infra-k8s -> oficina-infra-db -> oficina-app`. O deploy manual por `Deploy App Lab` é reservado para operação pontual da aplicação em `main`.

Depois do deploy integrado, o teste principal é:

```bash
MODO_ACESSO=aws ./scripts/validar-metricas-paineis.sh
```

## Gatilho

- `push` em `develop`: executa testes unitários e de integração e abre o PR `develop -> main` quando houver diferença de conteúdo e ainda não existir PR aberto, mesmo quando a release da versão atual já existe
- `push` em `main`: avalia o estado da release, da imagem no ECR e do Deployment no EKS, criando imagem, release e rollout apenas quando necessário
- `workflow_dispatch` em `deploy-app-lab.yml`: avalia release, imagem no ECR e estado do Deployment no EKS para decidir se precisa buildar, criar release e/ou fazer deploy

Os workflows que alteram a aplicação no cluster compartilham o grupo de `concurrency` `lab-app`, evitando deploys simultâneos do app.

Quando a release da versão atual já existe, o `push` em `develop` continua executando os testes e mantém um PR automático aberto para `main` quando houver diferença entre as branches. O merge em `main` não gera nova imagem, release nem deploy enquanto `project.version` continuar apontando para uma release existente.

Para que a criação automática do PR funcione, o repositório precisa permitir que o `GITHUB_TOKEN` crie pull requests: `Settings -> Actions -> General -> Workflow permissions -> Allow GitHub Actions to create and approve pull requests`.

## Release e imagem

O GitHub Release é a origem oficial da versão fechada do app. Em `main`, quando a release da versão atual ainda não existe, o workflow:

1. resolve `project.version` no `pom.xml`
2. monta a imagem com a tag igual a `project.version`
3. publica a imagem no ECR do laboratório
4. cria a release `v<project.version>`
5. anexa `oficina-app-image.txt` com os metadados da imagem
6. atualiza o Deployment `oficina-app` no EKS para a imagem versionada

No fluxo automático, os testes unitários e de integração rodam antes, no `push` em `develop`, e o PR só é criado se esses testes passarem, houver diferença entre `develop` e `main`, e ainda não existir PR aberto. Quando o PR é aceito, o `push` gerado em `main` começa no build da imagem somente se a release da versão atual ainda não existir.

O PR automático não é aberto para versões `-SNAPSHOT`. Versões em `main` também não podem terminar com `-SNAPSHOT` quando houver deploy pendente. Se a versão mudar para uma release que já existe, o workflow falha em `main` e exige incremento de versão antes de gerar outra imagem.

O workflow manual `Deploy App Lab` segue esta matriz de decisão:

- release ausente + imagem ausente no ECR: valida, faz build, publica a imagem, cria a release e faz deploy se o EKS ainda não estiver nessa versão
- release ausente + imagem presente no ECR: cria a release e faz deploy apenas se o EKS ainda não estiver nessa versão
- release presente + imagem presente no ECR: faz deploy apenas se o EKS ainda não estiver nessa versão
- release presente + imagem ausente no ECR: não reutiliza a mesma versão; abre um PR automático de bump de versão e encerra a execução

No último caso, depois do merge do PR automático em `main`, o workflow deve ser executado novamente para publicar a nova release.

## Integração com os repos de infra

Este repositório não cria RDS, EKS, ECR nem API Gateway.

Ele espera que:

- `../oficina-infra-k8s` tenha criado ou reutilizado o ECR e o cluster EKS
- `../oficina-infra-db` tenha criado o RDS PostgreSQL e o secret Kubernetes `oficina-database-env`

Em todos os deploys, `scripts/deploy-k8s.sh` reaplica os manifests mínimos em `k8s/overlays/lab`, alinhados ao padrão do repo `oficina-infra-k8s`. Quando o Deployment `oficina-app` ainda não existir, o mesmo fluxo faz o bootstrap inicial e cria/atualiza:

- Deployment e Service `oficina-app`
- ConfigMap `oficina-app-config`
- secret `oficina-jwt-keys`

O secret `oficina-database-env` continua seguindo o contrato do `oficina-infra-db`, mas o deploy deste repo tenta recriá-lo automaticamente a partir do AWS Secrets Manager quando ele estiver ausente no cluster. O identificador padrão é `K8S_DATABASE_SECRET_ID=oficina/lab/database/app`. Se esse secret da aplicação não existir, o deploy tenta usar o secret master do RDS descoberto por `DB_INSTANCE_IDENTIFIER=oficina-postgres-lab`, suficiente para bootstrap do laboratório. Se nenhuma origem existir ou for legível, o deploy falha antes do rollout porque a aplicação precisa das variáveis de datasource para iniciar.

O secret Kubernetes `oficina-jwt-keys` é derivado do AWS Secrets Manager por padrão. O deploy usa o secret `oficina/lab/jwt`; se ele ainda não existir, cria um par RSA 2048 bits e salva o JSON com os campos `privateKeyPem` e `publicKeyPem`. Em deploys seguintes, o mesmo par é reutilizado e reaplicado no Kubernetes.

Esse fluxo remove a necessidade de cadastrar chaves JWT como GitHub Secrets neste repositório. Para o `oficina-auth-lambda` emitir tokens compatíveis, ele também precisa usar o mesmo par de chaves do Secrets Manager, ou o secret `oficina/lab/jwt` precisa ser criado manualmente com o par atualmente usado pelo lambda antes do primeiro deploy deste app.

Quando a autenticação estiver publicada no API Gateway, o deploy tenta descobrir `OFICINA_AUTH_ISSUER` por `API_GATEWAY_ID`, depois por `API_GATEWAY_NAME` e, no padrão do laboratório, por `<EKS_CLUSTER_NAME>-http-api`. Se `OFICINA_AUTH_JWKS_URI` ficar vazio e o issuer for HTTP(S), o deploy deriva automaticamente `https://.../.well-known/jwks.json`. Se encontrar a combinação legada `OFICINA_AUTH_ISSUER=oficina-api` e `OFICINA_AUTH_JWKS_URI=file:/jwt/publicKey.pem`, o script migra automaticamente para o gateway público para manter o issuer alinhado ao `oficina-auth-lambda`. Os links mágicos e a chamada para a lambda de notificação reutilizam esse mesmo host por default e podem ser sobrescritos por `OFICINA_MAGIC_LINK_BASE_URL` e `OFICINA_NOTIFICACAO_BASE_URL`. Para manter o modo legado com chave pública montada em `/jwt/publicKey.pem`, configure os dois valores explicitamente e acrescente `OFICINA_AUTH_FORCE_LEGACY=true`.

Rotação de JWT é uma operação explícita. Configure `ROTATE_JWT_SECRET=true` somente quando quiser gerar um novo par de chaves no Secrets Manager; tokens assinados com a chave anterior deixam de validar depois que a aplicação e o emissor passarem a usar a nova chave.

As credenciais AWS usadas pelo workflow precisam permitir, no mínimo, estas ações para o secret JWT:

- `secretsmanager:DescribeSecret`
- `secretsmanager:CreateSecret`
- `secretsmanager:GetSecretValue`
- `secretsmanager:PutSecretValue`

Nos deploys seguintes, depois de validar o secret de banco e reaplicar o secret JWT a partir da origem configurada, o workflow atualiza a imagem versionada:

```bash
kubectl set image deployment/oficina-app oficina-app=<ecr-url>:<project.version>
kubectl rollout status deployment/oficina-app
```

Para desabilitar o bootstrap automático e exigir que os manifests já existam, configure `BOOTSTRAP_K8S_APP_IF_MISSING=false`.

## Autenticação AWS

Secrets obrigatórios:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

Secret opcional:

- `AWS_SESSION_TOKEN`: necessário quando o laboratório entregar credenciais temporárias

Como o laboratório costuma recriar as credenciais a cada sessão, atualize esses secrets antes de executar deploy ou redeploy.

## Variables principais

- `AWS_REGION`: default `us-east-1`
- `EKS_CLUSTER_NAME`: default `eks-lab`
- `ECR_REPOSITORY_NAME`: default `oficina`
- `ECR_REPOSITORY_URL`: opcional; quando ausente, o workflow descobre a URL pelo nome do repositório ECR
- `PUSH_LATEST_IMAGE`: default `false`; quando `true`, também publica a tag `latest`, mas o deploy continua usando a tag versionada
- `K8S_NAMESPACE`: default `default`
- `K8S_DEPLOYMENT_NAME`: default `oficina-app`
- `K8S_CONTAINER_NAME`: default `oficina-app`
- `K8S_ROLLOUT_TIMEOUT`: default `300s`
- `BOOTSTRAP_K8S_APP_IF_MISSING`: default `true`
- `K8S_APP_OVERLAY`: default `k8s/overlays/lab`
- `K8S_DB_SECRET_NAME`: default `oficina-database-env`
- `K8S_DATABASE_SECRET_ID`: default `oficina/lab/database/app`; secret do AWS Secrets Manager usado para recriar `oficina-database-env` automaticamente quando ele estiver ausente no cluster
- `K8S_DATABASE_FALLBACK_TO_RDS_MASTER_SECRET`: default `true`; quando o secret da aplicação não existe, tenta usar o secret master do RDS para bootstrap do laboratório
- `DB_INSTANCE_IDENTIFIER`: default `oficina-postgres-lab`; usado para descobrir endpoint e secret master do RDS no fallback
- `DB_NAME`: default `app`; usado quando o secret AWS não informa `dbname`
- `REQUIRE_K8S_DB_SECRET`: default `true`; falha antes do rollout quando o secret de banco ainda não existe
- `K8S_JWT_SECRET_NAME`: default `oficina-jwt-keys`
- `JWT_SECRET_SOURCE`: default `aws-secrets-manager`; também aceita `local-files` para uso manual
- `JWT_SECRET_NAME`: default `oficina/lab/jwt`
- `JWT_SECRET_PRIVATE_KEY_FIELD`: default `privateKeyPem`
- `JWT_SECRET_PUBLIC_KEY_FIELD`: default `publicKeyPem`
- `ROTATE_JWT_SECRET`: default `false`; quando `true`, gera e grava um novo par no AWS Secrets Manager
- `REGENERATE_JWT`: default `false`; usado apenas com `JWT_SECRET_SOURCE=local-files`
- `JWT_DIR`: default `.tmp/jwt`; usado apenas com `JWT_SECRET_SOURCE=local-files`
- `API_GATEWAY_ID`: opcional; ID do HTTP API usado para descobrir `OFICINA_AUTH_ISSUER`
- `API_GATEWAY_NAME`: opcional; default `<EKS_CLUSTER_NAME>-http-api`; usado quando `API_GATEWAY_ID` nao for informado
- `OFICINA_AUTH_ISSUER`: issuer esperado nos access tokens; quando vazio, o deploy tenta descobrir pelo API Gateway
- `OFICINA_AUTH_JWKS_URI`: JWKS ou chave pública usada para validar access tokens; quando vazio e `OFICINA_AUTH_ISSUER` for HTTP(S), o deploy usa `<issuer>/.well-known/jwks.json`
- `OFICINA_AUTH_FORCE_LEGACY`: default `false`; quando `true`, preserva explicitamente o modo legado `oficina-api` + `file:/jwt/publicKey.pem`
- `OFICINA_MAGIC_LINK_BASE_URL`: opcional; quando ausente, os links mágicos reutilizam o host descoberto de `OFICINA_AUTH_ISSUER`
- `OFICINA_NOTIFICACAO_BASE_URL`: opcional; quando ausente, o app reutiliza o host descoberto de `OFICINA_AUTH_ISSUER`
- `OFICINA_OBSERVABILITY_ENABLED`: default `true`
- `OFICINA_OBSERVABILITY_JSON_LOGS_ENABLED`: default `true`
- `OFICINA_OBSERVABILITY_METRICS_ENABLED`: default `true`
- `OFICINA_OBSERVABILITY_TRACING_ENABLED`: default `true`
- `OTEL_SERVICE_NAME`: default `oficina-app`
- `OTEL_RESOURCE_ATTRIBUTES`: default `service.namespace=oficina,deployment.environment=lab`
- `OTEL_EXPORTER_OTLP_ENDPOINT`: default vazio nesta fase
- `OTEL_EXPORTER_OTLP_PROTOCOL`: default `grpc`
- `OTEL_TRACES_EXPORTER`: default `none`
- `OTEL_METRICS_EXPORTER`: default `none`
- `OTEL_LOGS_EXPORTER`: default `none`

## Deploy manual

Use `Deploy App Lab` quando precisar executar pontualmente o fluxo idempotente da aplicação em `main`. O caminho principal da suíte continua sendo o `Deploy Lab` do `../oficina-infra-k8s`, que dispara este workflow ao final do deploy do banco.

O workflow executa:

- validação da release `v<project.version>`
- validação da imagem `<ecr-url>:<project.version>` no ECR
- build e publicação da imagem quando ela ainda não existe
- criação da release quando ela ainda não existe
- rollout do Deployment `oficina-app` quando ele ainda não estiver na imagem esperada

Selecione a branch `main` ao executar o workflow. Em outras branches, os jobs ficam bloqueados por guarda explícita.

Se o laboratório tiver sido recriado e a release atual existir mas a imagem não estiver mais no ECR, o workflow não reconstrói a mesma versão. Ele abre um PR automático de bump para `main`; depois do merge, execute novamente `Deploy App Lab` ou rode o fluxo principal a partir do `oficina-infra-k8s`.

## Validação local

```bash
./mvnw test
./mvnw verify -DskipITs=false
bash -n scripts/*.sh
```
