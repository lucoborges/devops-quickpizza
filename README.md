# Projeto Final – DevOps Tools: QuickPizza + observabilidade

**Disciplina:** DEVOPS Tools · **Professor:** Renato Sousa Botacim<br>
**Equipe:** Ademar · Arthur Andrade · Lucas Borges<br>
**Turma:** AN3TN / AN4TN · **Data:** 30/11/2026

Ambiente que roda a aplicação **QuickPizza** em Docker e monitora tudo com **cAdvisor + Prometheus + Grafana**, além de **Uptime Kuma** com alertas no **Discord**. A carga é gerada pelo **Apache JMeter**.

---

## 1. Arquitetura

```
                 navegador / JMeter
                        │ :3333
                        ▼
 ┌──────────────── rede docker "monitoring" (bridge) ────────────────┐
 │                                                                    │
 │  quickpizza (app Go, 1 CPU / 2 GB) ◄── HTTP /health ── uptime-kuma │──► Discord (webhook)
 │      ▲ /metrics                                        :3001       │
 │      │                                                             │
 │  prometheus :9090 ──scrape──► cadvisor :8080 (lê o Docker/cgroups) │
 │      ▲                                                             │
 │  grafana :3000 (datasource Prometheus + dashboard provisionado)    │
 └────────────────────────────────────────────────────────────────────┘
 Volumes persistentes: prometheus_data, grafana_data, uptime_kuma_data
```

| Serviço | Imagem | Porta | Função |
|---|---|---|---|
| quickpizza | build local (`app/Dockerfile`) | 3333 | Aplicação web que gera pizzas |
| cadvisor | `ghcr.io/google/cadvisor:v0.53.0` | 8080 | Expõe métricas de CPU, memória e estado de cada container |
| prometheus | `prom/prometheus:v2.53.0` | 9090 | Coleta (scrape) e armazena as métricas |
| grafana | `grafana/grafana:11.1.0` | 3000 | Dashboards |
| uptime-kuma | `louislam/uptime-kuma:1` | 3001 | Checagem HTTP de disponibilidade + notificações Discord |

## 2. Estrutura do repositório

```
.
├── app/Dockerfile                     # build multi-stage da QuickPizza (+ rota /health)
├── docker-compose.yml                 # todos os serviços, rede, volumes, limites, restart
├── .env.example                       # variáveis sem segredos (copiar para .env)
├── prometheus/prometheus.yml          # alvos e intervalos de coleta
├── grafana/
│   ├── provisioning/datasources/      # datasource Prometheus automático
│   ├── provisioning/dashboards/       # provider que carrega o dashboard
│   └── dashboards/quickpizza-infra.json
├── jmeter/quickpizza-load-test.jmx    # plano de teste (150 usuários x 10)
└── evidencias/                        # prints para a entrega
```

## 3. Pré-requisitos

- Docker Desktop (Windows/Mac) ou Docker Engine + plugin Compose v2 (Linux)
- ~4 GB de RAM livres e acesso à internet (o build baixa o código da QuickPizza do GitHub)
- Apache JMeter 5.6+ (requer Java 8+) para o cenário 3

## 4. Como executar

```bash
cp .env.example .env          # Windows PowerShell: copy .env.example .env
# edite .env: senha do Grafana e (localmente) o webhook do Discord
docker compose up -d --build
docker compose ps             # todos devem ficar "running" / quickpizza "healthy"
```

| O quê | URL |
|---|---|
| Aplicação | http://localhost:3333 |
| Health check | http://localhost:3333/health → HTTP 200 |
| cAdvisor | http://localhost:8080 |
| Prometheus (targets) | http://localhost:9090/targets |
| Grafana | http://localhost:3000 (usuário/senha do `.env`) |
| Uptime Kuma | http://localhost:3001 |

Parar: `docker compose down` (mantém volumes) · Zerar tudo: `docker compose down -v`.

## 5. Componentes explicados

### 5.1 Dockerfile (`app/Dockerfile`)
Build em 4 estágios: **source** (clona `grafana/quickpizza` num commit fixo, para o build ser reproduzível, e adiciona a rota `/health`, já que o projeto original só tem `/healthz` e `/ready`), **frontend** (Node compila o Svelte), **backend** (Go compila um binário estático com `CGO_ENABLED=0`) e **runtime** (Alpine com usuário sem privilégios, `HEALTHCHECK` via `wget` em `/health`). A imagem final tem só o binário, sem Node e sem Go.

### 5.2 Docker Compose
- **Rede** `monitoring` (bridge): os containers se encontram pelo nome (`quickpizza`, `prometheus`…).
- **Volumes** nomeados para Prometheus, Grafana e Uptime Kuma: dados sobrevivem a `down`/`up`.
- **Variáveis de ambiente** vindas do `.env` (porta, senha do Grafana, retenção).
- **Limites**: `cpus: 1.0` e `memory: 2G` na aplicação, como pede o enunciado.
- **restart: unless-stopped**: reinicia após falha ou reboot, mas respeita um `docker stop` manual (essencial para o cenário 1).

#### cAdvisor no Docker Desktop (Windows)
O Docker Desktop recente guarda imagens no **containerd image store**. O coletor "docker" do cAdvisor não consegue ler esse formato (erro `failed to identify the read-write layer ID`). Por isso o cAdvisor:
- lê os containers **direto do containerd** (`--containerd=/run/containerd/containerd.sock --containerd-namespace=moby`), com o coletor docker desligado;
- roda com `pid: host` e com o `/proc` do host montado em `/rootfs/proc`.

Nesse modo, o rótulo `name` vem com o ID do container. O Prometheus reescreve esse rótulo com o nome curto da imagem (ver abaixo).

### 5.3 Prometheus (`prometheus/prometheus.yml`)
`scrape_interval` global de 15 s. Jobs:
- `cadvisor` a cada **5 s**: CPU, memória, limites e estado dos containers. Um `metric_relabel_configs` transforma `image="docker.io/library/quickpizza:1.0"` em `name="quickpizza"`;
- `quickpizza` a cada **5 s** em `/metrics`: gera a métrica `up` (1 = app respondendo, 0 = fora do ar) e as métricas da própria aplicação (requisições HTTP, latência e tráfego de rede do processo);
- `prometheus`: automonitoramento.

### 5.4 Dashboard Grafana: "QuickPizza - Infraestrutura (DevOps)"
Datasource e dashboard são **provisionados** por arquivo, ou seja, sobem prontos. O dashboard foi montado pela equipe. Variável `$container` permite comparar containers.

| Painel | Consulta PromQL | Explicação |
|---|---|---|
| Status da aplicação | `up{job="quickpizza"}` | 1=UP / 0=DOWN |
| CPU por container | `sum by (name)(rate(container_cpu_usage_seconds_total{name=~"$container"}[1m]))*100` | `rate` transforma o contador de segundos de CPU em uso por segundo; ×100 = % de 1 core (= limite) |
| Memória RAM | `container_memory_working_set_bytes{...}` + `container_spec_memory_limit_bytes` | memória realmente em uso e linha do limite de 2 GB |
| Rede RX/TX do container | `rate(process_network_receive_bytes_total{job="quickpizza"}[1m])` / `transmit` (negativo) | bytes/s da interface do container, lidos pela app em `/proc/self/net/dev` (o cAdvisor via containerd não exporta rede por container) |
| Estado ao longo do tempo | `up{job="quickpizza"}` (state timeline) | faixas verdes/vermelhas mostram queda e recuperação |
| Tempo desde o start | `time() - container_start_time_seconds{name="quickpizza"}` | zera quando o container reinicia |
| Containers em execução | `count(count by (name)(time() - container_last_seen{image!=""} < 30))` | containers vistos nos últimos 30 s (5 → 4 quando a app para) |
| Requisições HTTP/s por status | `sum by (status)(rate(quickpizza_server_http_requests_total[1m]))` | vazão e erros HTTP, essencial no teste de carga |
| Tempo de resposta p50/p95/p99 | `histogram_quantile(0.95, sum by (le)(rate(quickpizza_server_http_request_duration_seconds_bucket[1m])))` | latência percebida; sobe quando a CPU satura |

### 5.5 Uptime Kuma (configuração pela interface, feita uma vez)
1. Acesse http://localhost:3001 e crie o usuário admin.
2. **Settings → Notifications → Setup Notification**: tipo **Discord**, nome "Discord Professor", cole o webhook (do seu `.env`, **nunca** em print). Marque *Default enabled* e clique em **Test**.
3. **Add New Monitor**:
   - Tipo: **HTTP(s)** · Nome: `QuickPizza`
   - URL: `http://quickpizza:3333/health` (nome do container, mesma rede Docker)
   - **Heartbeat Interval: 20 s** · **Retries: 0** · **Request Timeout: 10 s**
   - Notificação Discord marcada → **Save**

Os dados ficam no volume `uptime_kuma_data`, então essa configuração persiste.

**Evidências do Discord:** a equipe não tem acesso de leitura ao servidor do professor. Por isso, além da notificação com o webhook do professor, cadastramos no monitor uma segunda notificação ("Discord Equipe"), com o webhook de um servidor próprio da equipe. As duas são disparadas pelo mesmo evento, e os prints do canal da equipe comprovam o envio do alerta de queda e do de recuperação.

> 🔒 **Segurança:** o webhook só existe no `.env` local (ignorado pelo Git) e no banco do Uptime Kuma (volume). Nos prints, esconda a URL do webhook.

## 6. Cenários de teste

### Cenário 1: Indisponibilidade
```bash
docker stop quickpizza
```
Em até ~20 s o monitor fica **DOWN** (vermelho), o Discord recebe "🔴 QuickPizza … Down" e o painel "Estado" do Grafana fica vermelho. 📸 Prints: Discord, histórico do Kuma e Grafana.

### Cenário 2: Recuperação
```bash
docker start quickpizza
```
O monitor volta a **UP**, o Discord recebe "✅ … Up" e o histórico (barras e eventos) mostra a transição DOWN → UP. 📸 Prints iguais aos do cenário 1.

### Cenário 3: Teste de carga (JMeter)
Plano `jmeter/quickpizza-load-test.jmx`:
- Thread Group: **150 usuários**, ramp-up 15 s, **10 iterações** cada;
- Por iteração: `GET /`, `POST /api/pizza` (JSON + header de autorização + asserção de status 200) e `GET /health` → **4.500 requisições** no total;
- Listeners: Summary Report, Aggregate Report e View Results Tree (só erros).

Abra o Grafana (últimos 15 min, refresh 5 s) e execute:
```bash
# modo GUI (para print da configuração): jmeter -t jmeter/quickpizza-load-test.jmx
# modo CLI (recomendado para a carga) + relatório HTML:
mkdir jmeter/results          # o JMeter não cria a pasta pai do relatório
jmeter -n -t jmeter/quickpizza-load-test.jmx -l jmeter/results/resultado.jtl -e -o jmeter/results/relatorio
```
Parâmetros opcionais: `-Jhost=localhost -Jport=3333 -Jusers=150 -Jloops=10`.

📸 Evidências: tela do Thread Group, Summary/Aggregate Report (ou `jmeter/results/relatorio/index.html`) e painéis CPU/Memória/Rede do Grafana durante a carga.

#### Resultados obtidos (execução de 30/11/2026, 11:53–11:54)

**JMeter (relatório HTML):**

| Requisição | Amostras | Erros | Média | Mediana | p90 | p95 | p99 | Máx |
|---|---|---|---|---|---|---|---|---|
| GET / (página inicial) | 1500 | 0 | 22,9 ms | 10 ms | 62 ms | 68 ms | 93 ms | 252 ms |
| GET /health | 1500 | 0 | 21,0 ms | 9 ms | 63 ms | 71 ms | 106 ms | 248 ms |
| POST /api/pizza | 1500 | 0 | 770,1 ms | 698,5 ms | 1391 ms | 1620 ms | 2046 ms | 2589 ms |
| **Total** | **4500** | **0 (0,00%)** | **271,3 ms** | **28 ms** | **992 ms** | **1230 ms** | **1766 ms** | **2589 ms** |

- Throughput: **186,6 req/s** · Rede (JMeter): 228,5 KB/s recebidos / 37,5 KB/s enviados
- APDEX total **0,873** (T = 500 ms): `GET /` e `/health` = 1,000; `POST /api/pizza` = 0,620

**Grafana/Prometheus durante a carga:**

| Indicador | Repouso | Pico na carga |
|---|---|---|
| CPU do container (100% = limite de 1 core) | ~0,3% | **~55%** no painel (média de 1 min) · **~95%** em janela de 30 s* |
| Memória (working set) | ~14 MiB | **~34 MiB** (limite 2 GB) |
| Rede do container: entrada / saída | ~0 | ~47 KB/s / ~224 KB/s |
| Latência p95 medida pela aplicação | ~5 ms | ~864 ms |
| Requisições/s (painel, média de 1 min) | ~0 | ~300 req/s |
| Status (`up`) / Uptime Kuma | UP | **UP o tempo todo** (sem indisponibilidade) |

\* O teste inteiro durou só ~25 s. O painel usa `rate(...[1m])`, que faz a média de 1 minuto e por isso "achata" o pico em ~55%. Consultando no Prometheus com janela menor, `max_over_time((sum(rate(container_cpu_usage_seconds_total{name="quickpizza"}[30s]))*100)[30m:5s])`, o pico real fica em ~95% do core.

#### Análise
1. **A CPU foi o gargalo.** Com 150 usuários simultâneos, o uso de CPU subiu de ~0,3% para ~95% (em janela de 30 s; ~55% na média de 1 min do painel) do limite de 1 core definido no Compose. Com a CPU quase saturada, as requisições passam a esperar na fila do processador, e por isso o tempo de resposta aumenta.
2. **O impacto ficou concentrado no `POST /api/pizza`.** Essa é a única rota com processamento de verdade: ela gera uma pizza aleatória seguindo as restrições, consulta o catálogo em SQLite e grava o resultado. A média dela foi 770 ms, com p99 de 2 s. As rotas leves (`/` e `/health`) ficaram em ~22 ms de média, com p99 ≈ 100 ms. Por isso a **mediana total é baixa (28 ms)** e a **média é alta (271 ms)**: a média é puxada pela rota pesada. O APDEX 0,62 do POST mostra que parte dessas respostas passou do limite "tolerável" de 500 ms.
3. **A latência cresce mais nas caudas.** A média do POST foi 770 ms, mas o p99 chegou a 2.046 ms. Esse é o comportamento típico de fila: a maioria das requisições é atendida razoavelmente, mas as que chegam no pico esperam bem mais.
4. **A memória não é problema.** Ela subiu de ~14 MiB para ~34 MiB (Go é leve; o crescimento vem dos buffers de conexão e das pizzas gravadas no SQLite em memória). Isso representa menos de 2% do limite de 2 GB.
5. **Não houve erros nem indisponibilidade.** Todas as 4.500 requisições retornaram sucesso (0% de erro), o `up` ficou em 1 e o Uptime Kuma manteve o monitor UP. O sistema ficou **mais lento, mas não caiu**.
6. **A aplicação se recuperou sozinha.** Ao fim do teste, CPU, rede e latência voltaram ao patamar de repouso em poucos segundos, sem precisar reiniciar nada.

**Conclusão / melhorias possíveis:** para suportar essa carga com p95 abaixo de 500 ms, seria preciso dar mais CPU ao container (por exemplo, `cpus: "2.0"`) ou escalar horizontalmente, com mais réplicas atrás de um balanceador. A memória pode continuar como está, ou até ser reduzida.

## 7. Evidências
| Arquivo | O que comprova |
|---|---|
| [01-app-navegador.png](evidencias/01-app-navegador.png) | QuickPizza acessível em http://localhost:3333 |
| [02-compose-ps.txt](evidencias/02-compose-ps.txt) | todos os serviços rodando via Compose (healthchecks OK) |
| [03-prometheus-targets.png](evidencias/03-prometheus-targets.png) | Prometheus coletando cAdvisor, app e ele mesmo (UP) |
| [04-grafana-dashboard.png](evidencias/04-grafana-dashboard.png) | dashboard próprio com CPU, memória, rede, estado, req/s e latência |
| [05-kuma-monitor.png](evidencias/05-kuma-monitor.png) | monitor HTTP(s) em `/health`, intervalo de 20 s |
| [06-cenario1-grafana-down.png](evidencias/06-cenario1-grafana-down.png) | cenário 1: `docker stop quickpizza` → status DOWN |
| [07-cenario2-grafana-recuperacao.png](evidencias/07-cenario2-grafana-recuperacao.png) | cenário 2: `docker start quickpizza` → UP, contador de start zerado, faixa vermelha no estado |
| [08-kuma-historico-down-up.png](evidencias/08-kuma-historico-down-up.png) | histórico do Kuma: Ligado → Desligado (11:42:38) → Ligado (11:43:31) |
| [09-jmeter-plano.png](evidencias/09-jmeter-plano.png) | plano JMeter: 150 usuários, ramp-up 15 s, 10 iterações |
| [10-jmeter-resultado.png](evidencias/10-jmeter-resultado.png) | relatório JMeter: 4.500 amostras, 0% de erro |
| [11-grafana-durante-carga.png](evidencias/11-grafana-durante-carga.png) | CPU, rede, req/s e latência durante a carga (~11:54) |
| [12-discord-down.png](evidencias/12-discord-down.png) | cenário 1: alerta "❌ QuickPizza went down" recebido no Discord (13:55:22) |
| [13-discord-down-e-up.png](evidencias/13-discord-down-e-up.png) | cenário 2: alerta "✅ QuickPizza is up" recebido no Discord (13:56:16) |

## 8. Checklist
- [ ] App acessível no navegador e `/health` → 200
- [ ] `docker compose up -d --build` sobe todos os serviços
- [ ] Prometheus coletando do cAdvisor (targets UP)
- [ ] Dashboard com CPU, memória, rede e estado
- [ ] Uptime Kuma monitorando `/health`
- [ ] Alertas DOWN e UP recebidos no Discord
- [ ] 3 cenários executados com prints
- [ ] Nenhum segredo no Git (`git grep -i webhook` só mostra o README e o `.env.example`)
