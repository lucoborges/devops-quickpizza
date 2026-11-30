# =============================================================================
# Dockerfile da aplicação QuickPizza (grafana/quickpizza)
# Build multi-stage:
#   1) source  -> baixa o código-fonte numa versão fixa (commit) e adiciona /health
#   2) frontend-> compila o frontend (Svelte) com Node
#   3) backend -> compila o binário Go (estático)
#   4) runtime -> imagem final pequena (Alpine) só com o binário
# =============================================================================

# ---------- 1) Código-fonte ----------
FROM alpine/git:2.47.2 AS source
# Commit fixo para o build ser reproduzível
ARG QUICKPIZZA_REF=79faa4ebf5411b976233ac377f024c33594cb27c
WORKDIR /src
RUN git clone https://github.com/grafana/quickpizza.git . \
 && git checkout ${QUICKPIZZA_REF}
# O projeto original expõe /healthz e /ready. O enunciado exige /health (HTTP 200),
# então adicionamos essa rota. O grep faz o build falhar se o patch não for aplicado.
RUN sed -i '/\/\/ Liveness probe/i\	s.router.Get("/health", func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(http.StatusOK) })' pkg/http/http.go \
 && grep -q '"/health"' pkg/http/http.go

# ---------- 2) Frontend ----------
FROM node:22-alpine AS frontend
WORKDIR /app/pkg/web
COPY --from=source /src/pkg/web ./
RUN npm install && npm run build

# ---------- 3) Backend (Go) ----------
FROM golang:1.26-alpine AS backend
WORKDIR /app
COPY --from=source /src ./
COPY --from=frontend /app/pkg/web/build /app/pkg/web/build
# CGO desligado => binário estático, roda em qualquer imagem base
RUN CGO_ENABLED=0 go build -o /bin/quickpizza ./cmd

# ---------- 4) Runtime ----------
FROM alpine:3.20
# Usuário sem privilégios (boa prática de segurança)
RUN adduser -D -H -u 10001 quickpizza
COPY --from=backend /bin/quickpizza /bin/quickpizza
USER quickpizza
EXPOSE 3333
# Healthcheck do próprio Docker (wget vem no busybox do Alpine)
HEALTHCHECK --interval=15s --timeout=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:3333/health || exit 1
ENTRYPOINT ["/bin/quickpizza"]
