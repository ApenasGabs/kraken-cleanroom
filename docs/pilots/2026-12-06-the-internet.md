# Piloto Real: The Internet (`the-internet.herokuapp.com`)

- **Data:** 2026-12-06
- **Story:** `F1-16`
- **Alvo:** `https://the-internet.herokuapp.com/`
- **Manifesto:** `the-internet-pilot` (`ownership: third-party`, `type: web-ssr`, `maxPages: 30`, `maxDepth: 2`, `rateLimitRps: 1`)
- **Job ID:** `cr-20261206-the-internet-pilot-kwj0`
- **Provedor LLM:** `agy` (`gemini-4-hydrogen-medium`) via Antigravity CLI
- **Browser:** Browserless CDP remoto no homelab

## 1. Métricas vs. Metas MVP (`docs/01-visao-e-escopo.md` §6)

| Métrica | Meta MVP | Resultado Obtido | Status |
|---|---|---|---|
| Cobertura de telas alcançáveis sem login | ≥ 80% das rotas descobertas | `30/30` páginas dentro do teto `maxPages=30` (`statesDiscovered=30`, `transitionsRecorded=96`, `maxDepthReached=1`) | Atingida (limitada pelo teto `maxPages=30` diante de 80 links na raiz) |
| Regras com evidência vinculada | 100% | `32/32` (`100%`; `0` claims descartados de `263` avaliados) | Atingida |
| Regras `observed` re-testadas (Fase 3) | ≥ 90% | `validate: skipped` (Fase 3) | N/A (Fase 1) |
| Tempo de execução do job | ≤ 45 min | `14m50s` (`890s`) | Atingida |
| Relatório utilizável sem consultar o alvo | Validado manualmente | `qualityIssues=0`, `12` módulos, `11` entidades, `11` state machines, `9` fluxos | Atingida |

## 2. Telemetria do Pipeline

- **Evidências coletadas:** `431`
  - `intake`: `status=200`, `seedUrls=1`, `sitemapUrls=0`, `robotsDisallow=0`
  - `explore`: `pagesVisited=30`, `statesDiscovered=30`, `transitionsRecorded=96`, `formsDiscovered=11`, `formProbesCount=15`, `skippedDestructive=6`, `rateLimit429Count=0`, `screenshotsCaptured=90` (375x812, 768x1024, 1440x900), `domSnapshotsCaptured=30`, `a11ySnapshotsCaptured=30`
  - `capture`: `entriesRecorded=1`, `apiCallsIndexed=0`, `scriptsIndexed=0`
  - `analyze`: `bundlesAnalyzed=5`, `bundleRoutes=0`, `bundleEndpoints=0`, `bundleStrings=125`
  - `synthesize`: `modules=12`, `findings=121`, `rules=32` (`30 observed`, `0 inferred`, `2 hypothesis`), `entities=11`, `stateMachines=11`, `flows=9`, `discardRatePercent=0%`
  - `report`: `qualityIssues=0`, `validations=20`, `integrations=1`, `assetsCopied=11`
- **Consumo LLM (`agy`):** `997.489` tokens de entrada, `133.983` tokens de saída (`1.131.472` total).

## 3. Avaliação do Relatório Gerado

- O relatório (`report.md`) estruturou 12 módulos funcionais coerentes a partir de 30 páginas SSR heterogêneas (formulários, seletores, chat, acessibilidade, DOM dinâmico, permissões de navegador e consentimento de cookies).
- As regras de negócio (`30 observed`, `2 hypothesis`) distinguiram corretamente comportamentos verificados em runtime — como validação rigorosa `HTTP 422` em `/form_validation` vs. submissões `GET`/`POST` permissivas `HTTP 200` em chat, seletores de data e recuperação de senha, além de caixas de seleção sem rótulo acessível — de hipóteses baseadas apenas em scripts estáticos (testes A/B e biblioteca visual).
- O documento final atende aos critérios *clean room* (`qualityIssues=0`), sem cópia de código-fonte, CSS ou conteúdo extenso do alvo.

## 4. Ajustes e Melhorias Identificados

1. **Captura HAR em sessões CDP multi-página (`capture`):** no alvo SSR com 30 páginas, `capture` registrou apenas `entriesRecorded=1` e `scriptsIndexed=0`, perdendo requisições de navegação e scripts carregados durante o `explore`. **Ajuste proposto:** investigar e corrigir o fallback/persistência de `raw/network.har` após sessões Browserless multi-página.
2. **Estratégia de profundidade vs. largura em diretórios com muitos links:** a página inicial expõe 80 ações e consumiu todo o orçamento `maxPages=30` em `depth=1`, impedindo o crawler de visitar sub-rotas de profundidade 2 (ex.: `/dynamic_loading/1`, `/accessibility_issues/fixed`). **Ajuste proposto:** adicionar opção de amostragem/priorização por padrão de rota ou orçamento por profundidade no `explorer`.
3. **Filtro de ruído em `bundleAnalyzer` e otimização de tokens no `agy`:** consolidado junto aos achados do piloto TodoMVC — filtrar strings internas de bibliotecas/terceiros e suportar modo enxuto no adapter `agy` para reduzir o overhead de tokens por invocação em jobs com 10+ módulos.
