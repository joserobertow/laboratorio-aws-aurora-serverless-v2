# Laboratório AWS — Escalabilidade Relacional com Amazon Aurora Serverless v2

Projeto de aprendizado prático sobre **Amazon Aurora Serverless v2** (compatível com PostgreSQL), mostrando como a capacidade do banco de dados se ajusta automaticamente conforme a demanda da aplicação. O laboratório envolve criar o cluster, gerar carga com `pgbench`, acompanhar o escalonamento por métricas no **Amazon CloudWatch** e analisar desempenho de consultas com o **CloudWatch Database Insights / Performance Insights**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, endpoint real, ID de conta ou dado sensível é publicado aqui.

## Objetivos

- Criar um cluster **Aurora Serverless v2** (PostgreSQL-compatible) com capacidade mínima/máxima em ACUs.
- Preparar o ambiente de teste (host de comando) e conectar ao banco com credenciais gerenciadas com segurança.
- Usar scripts do `pgbench` para simular cargas de trabalho (mista e somente leitura) com diferentes níveis de concorrência.
- Monitorar escalabilidade e utilização no **CloudWatch** (dashboard com métricas-chave).
- Observar carga e consultas no **Database Insights / Performance Insights**.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Aurora Serverless v2** | Banco relacional com ajuste automático de capacidade (ACUs) |
| **ACU (Aurora Capacity Unit)** | Limites mínimo/máximo para escalar conforme demanda |
| **Amazon RDS / Aurora** | Provisionamento do cluster, instância writer e configurações de rede/segurança |
| **pgbench** | Geração de carga (inicialização de dados e testes com múltiplos clientes/jobs) |
| **Amazon CloudWatch** | Dashboard para `ServerlessDatabaseCapacity`, `ACUUtilization`, `DatabaseConnections`, `CPUUtilization` |
| **Database Insights / Performance Insights** | Análise de sessões ativas (AAS) e SQL que mais consomem recursos |
| **Secrets/credenciais** | Uso de variáveis/segredo para conexão sem expor senha no código |

## Cenário

Uma aplicação pode ter picos imprevisíveis de acesso ao banco. Em vez de superprovisionar (custo alto) ou subprovisionar (lentidão), o Aurora Serverless v2 aumenta ou reduz a capacidade conforme a carga real, mantendo desempenho e otimizando custo.

## Arquitetura

![Arquitetura do laboratório Aurora Serverless v2 com monitoramento](images/arquitetura-aurora-serverless-v2.svg)

Componentes principais:

- **VPC** com sub-redes públicas/privadas em múltiplas AZs.
- **Host de comando** (EC2) na sub-rede pública para executar `psql`/`pgbench`.
- **Cluster Aurora Serverless v2 (PostgreSQL)** em sub-redes privadas, acessível pelo host de comando/SG permitido.
- **Amazon CloudWatch** (dashboard + métricas) e **Database Insights** para observabilidade.

## Pré-requisitos

- Conta AWS com permissões para RDS/Aurora, EC2, VPC, CloudWatch e Secrets Manager.
- Cluster/instância Aurora Serverless v2 compatível com PostgreSQL.
- Host com `psql` e `pgbench` instalados e acesso de rede ao endpoint do banco.

## Passo a passo (resumo da prática)

### 1) Criar o cluster Aurora Serverless v2

1. No console do RDS/Aurora, criar banco **Aurora (PostgreSQL Compatible)** com modelo Dev/Test.
2. Selecionar **Aurora Serverless v2** e definir capacidade (ex.: mín. 2 ACUs, máx. 32 ACUs).
3. Definir identificador do cluster, usuário admin e senha segura (autogerenciada ou Secrets Manager).
4. Configurar VPC, sub-rede DB, security group (acesso apenas do host autorizado) e acesso público desabilitado.
5. Habilitar monitoramento (Database Insights / Enhanced Monitoring conforme o lab).
6. Criar database inicial e aguardar status **Available**.

### 2) Preparar conexão no host de comando

1. Obter endpoint do cluster e credenciais de forma segura (ex.: Secrets Manager/variáveis de ambiente).
2. Testar conexão:

```bash
psql <NOME_DO_BANCO>
```

3. Validar usuário/banco conectado e sair (`\q`).

### 3) Inicializar dados e gerar carga com pgbench

1. Inicializar tabelas/dados de teste (fator de escala conforme o lab):

```bash
pgbench -i --fillfactor=90 --scale=500 --host=$PGHOST --username $PGUSER <NOME_DO_BANCO>
```

2. Executar carga mista (leitura/escrita) por alguns minutos:

```bash
pgbench <NOME_DO_BANCO> --host $PGHOST --username $PGUSER \
  --protocol=prepared -P 60 --time=300 --client=500 --jobs=500
```

3. Executar cargas somente leitura aumentando concorrência (ex.: 500, 2000, 4000 clientes) para observar o scaling:

```bash
pgbench <NOME_DO_BANCO> --host $PGHOST --username $PGUSER \
  --time=200 --client=2000 --select-only --jobs=100
```

> Os parâmetros exatos (tempo, clientes, jobs, escala) podem ser ajustados ao ambiente/lab.

### 4) Monitorar no CloudWatch

1. Criar dashboard (ex.: `Scaling-metrics`).
2. Adicionar widgets (Stacked area) para a instância do cluster:
   - `ServerlessDatabaseCapacity`
   - `ACUUtilization`
   - `DatabaseConnections`
   - `CPUUtilization`
3. Ajustar período (ex.: últimos 30–45 min) e auto-refresh (10s) para ver a resposta ao aumento de carga.

### 5) Analisar no Database Insights / Performance Insights

1. Abrir **CloudWatch Database Insights** e selecionar a instância.
2. Observar carga média de sessões ativas (AAS) e dimensões de espera.
3. Verificar **Top SQL** para identificar consultas que mais geram carga.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Cluster Aurora | Status `Available` com instância writer |
| Conexão `psql` | Conexão bem-sucedida ao banco |
| `pgbench` | Transações executadas sem falhas (ou dentro do esperado do teste) |
| Dashboard CloudWatch | `ServerlessDatabaseCapacity`/ACU sobem com a carga e recuam quando diminui |
| Database Insights | AAS/Top SQL visíveis durante o teste |

## Boas práticas

- Definir limites de ACU (mín/máx) alinhados a desempenho e orçamento.
- Manter banco em sub-rede privada e SG restrito ao mínimo necessário.
- Não expor senha/endpoint em código público; usar Secrets Manager/IAM/variáveis seguras.
- Monitorar métricas e alarmes (CPU, conexões, capacidade, latência).
- Avaliar consultas (Top SQL) antes de escalar capacidade indiscriminadamente.
- Limpar recursos de teste para evitar custos.

## Limpeza

Em conta própria:

1. Excluir instância/cluster Aurora criado para o lab.
2. Remover snapshots/backups de teste (se criados).
3. Apagar dashboard/alarms/segredos de teste.
4. Encerrar o host de comando se não for mais usado.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-aurora-serverless-v2.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial da AWS (Amazon Aurora Serverless v2, Amazon RDS, Amazon CloudWatch e Database Insights), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 30 de outubro de 2026.
