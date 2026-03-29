---
name: analytical-report
description: "Use este skill sempre que o usuário pedir para criar um **relatório analítico**, **six pager**, **estudo de dados**, **relatório executivo** ou qualquer documento de análise longa em formato HTML. O output é um arquivo `.html` único, auto-contido, pronto para leitura no browser e compartilhamento."
---

## Identidade Visual do Relatório

O relatório segue uma estética **editorial-executiva**: tipografia serif para títulos e valores de impacto, monospace para metadados e labels, sans-serif leve para corpo de texto. Fundo quase-branco (`#faf9f7`), cartões brancos, linha-regra preta e cor de acento semântica.

### Paleta de Cores (CSS Variables)
```css
:root {
  --ink:        #0f1419;   /* texto primário */
  --ink2:       #2d3748;   /* texto secundário / parágrafos */
  --ink3:       #4a5568;   /* texto terciário / labels */
  --rule:       #e2e8f0;   /* divisórias leves */
  --rule2:      #cbd5e0;   /* divisórias médias */
  --accent:     #c53030;   /* vermelho — alerta, destaque, acento principal */
  --accent2:    #2b6cb0;   /* azul — dados, neutro-positivo */
  --accent3:    #276749;   /* verde — positivo, meta atingida */
  --gold:       #b7791f;   /* âmbar — atenção, warnings */
  --bg:         #faf9f7;   /* fundo da página */
  --card:       #ffffff;   /* fundo dos cards */
  --highlight:  #fff8e1;   /* fundo callout gold */
  --red-light:  #fff5f5;   /* fundo callout vermelho */
  --blue-light: #ebf8ff;   /* fundo callout azul */
  --green-light:#f0fff4;   /* fundo callout verde */
}
```

### Tipografia
```html
<!-- Sempre importar estas três famílias -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=IBM+Plex+Sans:wght@300;400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
```

| Uso | Família | Peso / Tamanho |
|-----|---------|----------------|
| Título da capa (h1) | Playfair Display | 700, 48px |
| Títulos de seção | Playfair Display | 700, 22px |
| Valores KPI grandes | Playfair Display | 700, 28px |
| Corpo de texto | IBM Plex Sans | 400, 14px, line-height 1.7 |
| Labels, eyebrows, monoespaçado | IBM Plex Mono | 400–500, 9–11px |
| Cabeçalho de tabela | IBM Plex Mono | 9px, uppercase, letter-spacing .1em |
| Números em tabela | IBM Plex Mono | 12px |

---

## Estrutura do Documento

```
<div class="page">          ← max-width 860px, centralizado
  .cover                    ← Cabeçalho / título principal
  .kpi-strip                ← Faixa de KPIs (4–6 colunas, opcional)
  .section × N              ← Seções numeradas (01, 02, 03...)
  .report-footer            ← Rodapé com metadados
</div>
```

---

## Componentes Disponíveis

### 1. COVER — Capa
```html
<div class="cover">
  <div class="cover-eyebrow">
    <span>TIPO DE ANÁLISE</span>
    NOME DA EMPRESA &nbsp;·&nbsp; MÊS ANO
  </div>
  <h1>Título principal<br>com <em>palavra de impacto</em></h1>
  <p class="cover-sub">Subtítulo descritivo do escopo do estudo, metodologia e período analisado.</p>
  <div class="cover-meta">
    <div class="meta-pill">N = X registros</div>
    <div class="meta-pill">Base: jan/AAAA – mês/AAAA</div>
    <div class="meta-pill outline">Dado complementar</div>
    <div class="meta-pill outline">Tipo do relatório</div>
  </div>
</div>
```
- `h1 em` fica em `var(--accent)` — use para a palavra que resume o tema
- `.meta-pill` = fundo preto; `.meta-pill.outline` = fundo transparente com borda

### 2. KPI STRIP — Faixa de métricas
```html
<div class="kpi-strip">
  <div class="kpi">
    <div class="kpi-val red">1.234</div>
    <div class="kpi-label">LABEL DA MÉTRICA</div>
    <div class="kpi-sub">contexto opcional</div>
  </div>
  <!-- Repetir para cada KPI -->
</div>
```
- Modificadores de cor do `.kpi-val`: `red`, `blue`, `green`, `gold`
- Sempre definir `grid-template-columns` com o número exato de KPIs
- Cada `.kpi` deve ter `background: var(--card)` explícito
- Quando um `.kpi-val` tiver texto longo, reduzir o `font-size` para `22px` ou `20px` via `style=""`

### 3. SECTION — Seção numerada
```html
<div class="section">
  <div class="section-header">
    <span class="section-num">01</span>
    <h2 class="section-title">Título da seção <em>com ênfase</em></h2>
  </div>
  <!-- Conteúdo da seção -->
</div>
```
- `.section-num` em `var(--accent)`, monospace
- `.section-title em` em `var(--accent2)` (azul)

### 4. CALLOUT — Caixa de destaque
```html
<!-- Variantes: (sem classe)=vermelho, .blue, .green, .gold -->
<div class="callout [blue|green|gold]">
  <div class="callout-label">TÍTULO DO CALLOUT</div>
  <p>Conteúdo do insight ou alerta.</p>
</div>
```

### 5. DATA TABLE — Tabela de dados
```html
<table class="data-table">
  <thead>
    <tr>
      <th>Coluna texto</th>
      <th class="num">Coluna numérica</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Nome / item</strong></td>
      <td class="num">1.234</td>
    </tr>
  </tbody>
</table>
```
- Tags de status: `<span class="tag tag-red|amber|green|blue|gray">TEXTO</span>`

### 6. BAR CHART — Gráfico de barras CSS
```html
<div class="bar-chart">
  <div class="bar-row">
    <div class="bar-label">Nome da categoria</div>
    <div class="bar-track">
      <div class="bar-fill" style="width: 72%; background: var(--accent);"></div>
    </div>
    <div class="bar-val">72%</div>
  </div>
</div>
```
- `.bar-label` tem `flex: 0 0 220px` (use `.wide` para 260px se os labels forem longos)
- `.bar-val` deve ter `min-width: 70px` e `flex-shrink: 0`

### 7. CHART CONTAINER — Card de gráfico com título
```html
<div class="chart-container">
  <div class="chart-title">Título do gráfico</div>
  <!-- bar-chart ou outro componente visual aqui -->
</div>
```
- Usar sempre que houver dois gráficos lado a lado no `.two-col`
- Permite alinhar títulos e conteúdo consistentemente entre colunas

### 8. STAT GRID — Mini cards de estatística
```html
<div class="stat-grid">
  <div class="stat-card">
    <div class="val" style="color: var(--accent);">R$ 1,3bi</div>
    <div class="lbl">LABEL<br>DA MÉTRICA</div>
  </div>
</div>
```

### 9. TWO-COL / THREE-COL — Layout em colunas
```html
<!-- Sempre usar align-items: stretch para colunas de mesma altura -->
<div class="two-col" style="align-items: stretch;">
  <div class="chart-container" style="display:flex; flex-direction:column;">
    <!-- conteúdo esquerda -->
  </div>
  <div class="chart-container" style="display:flex; flex-direction:column;">
    <!-- conteúdo direita -->
  </div>
</div>
```
- Para colunas com alturas diferentes, usar `align-items: stretch` + `display:flex; flex-direction:column` nos filhos
- Callouts e elementos abaixo do two-col ficam **fora** do grid, com largura total

### 10. REC GRID — Grid de recomendações
```html
<div class="rec-grid">
  <div class="rec-card">
    <div class="rec-num">REC 01</div>
    <div class="rec-title">Título da recomendação</div>
    <div class="rec-text">Descrição da ação, responsável e prazo esperado.</div>
  </div>
</div>
```

### 11. FUNNEL — Funil de etapas
```html
<div class="funnel">
  <div class="funnel-step">
    <div class="funnel-bar" style="width:100%; background: var(--accent2);">Etapa 1</div>
    <div class="funnel-desc">2.660 registros totais</div>
  </div>
  <div class="funnel-step">
    <div class="funnel-bar" style="width:75%; background: var(--accent);">Etapa 2</div>
    <div class="funnel-desc">1.995 · −25%</div>
  </div>
</div>
```

### 12. TIMELINE — Linha do tempo
```html
<div class="timeline">
  <div class="tl-item red">
    <div class="tl-label">Tipo de Sinal · Descrição curta</div>
    <div class="tl-text">Explicação detalhada do evento.</div>
  </div>
</div>
```

### 13. VERBATIM — Citação
```html
<div class="verbatim">"Texto de citação direta ou feedback de cliente."</div>
```

### 14. REPORT FOOTER — Rodapé
```html
<div class="report-footer">
  <span>EMPRESA · TÍTULO DO RELATÓRIO · MÊS ANO</span>
  <span>BASE: X REGISTROS · FONTE DOS DADOS</span>
</div>
```

---

## CSS Completo (Boilerplate)

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  font-family: 'IBM Plex Sans', sans-serif;
  color: var(--ink);
  font-size: 14px;
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
}

.page { max-width: 860px; margin: 0 auto; padding: 0 2rem 6rem; }

/* COVER */
.cover { border-bottom: 3px solid var(--ink); padding: 3.5rem 0 2rem; margin-bottom: 3rem; }
.cover-eyebrow { font-family: 'IBM Plex Mono', monospace; font-size: 10px; letter-spacing: .18em; text-transform: uppercase; color: var(--ink3); margin-bottom: 1rem; display: flex; gap: 2rem; }
.cover-eyebrow span { color: var(--accent); }
.cover h1 { font-family: 'Playfair Display', serif; font-size: 48px; line-height: 1.1; letter-spacing: -.5px; font-weight: 700; max-width: 600px; margin-bottom: .75rem; }
.cover h1 em { font-style: italic; color: var(--accent); }
.cover-sub { font-size: 16px; color: var(--ink3); font-weight: 300; max-width: 560px; margin-bottom: 2rem; }
.cover-meta { display: flex; gap: .75rem; flex-wrap: wrap; }
.meta-pill { background: var(--ink); color: #fff; font-family: 'IBM Plex Mono', monospace; font-size: 10px; letter-spacing: .08em; padding: 4px 12px; border-radius: 2px; }
.meta-pill.outline { background: transparent; color: var(--ink3); border: 1px solid var(--rule2); }

/* KPI STRIP */
.kpi-strip { display: grid; grid-template-columns: repeat(5, 1fr); gap: 1px; background: var(--rule2); border: 1px solid var(--rule2); margin-bottom: 3.5rem; }
.kpi { background: var(--card); padding: 1.25rem 1rem; text-align: center; }
.kpi-val { font-family: 'Playfair Display', serif; font-size: 28px; font-weight: 700; line-height: 1; margin-bottom: .3rem; }
.kpi-val.red { color: var(--accent); }
.kpi-val.blue { color: var(--accent2); }
.kpi-val.green { color: var(--accent3); }
.kpi-val.gold { color: var(--gold); }
.kpi-label { font-family: 'IBM Plex Mono', monospace; font-size: 9px; letter-spacing: .1em; text-transform: uppercase; color: var(--ink3); }
.kpi-sub { font-size: 10px; color: var(--ink3); margin-top: 2px; }

/* SECTION */
.section { margin-bottom: 4rem; }
.section-header { display: flex; align-items: baseline; gap: 1rem; border-top: 2px solid var(--ink); padding-top: .75rem; margin-bottom: 1.75rem; }
.section-num { font-family: 'IBM Plex Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: .05em; flex-shrink: 0; }
.section-title { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 700; line-height: 1.2; }
.section-title em { font-style: italic; color: var(--accent2); }

/* BODY TEXT */
p { margin-bottom: 1rem; color: var(--ink2); }
p:last-child { margin-bottom: 0; }
strong { color: var(--ink); font-weight: 600; }

/* CALLOUT */
.callout { border-left: 4px solid var(--accent); background: var(--red-light); padding: 1rem 1.25rem; margin: 1.5rem 0; border-radius: 0 4px 4px 0; }
.callout.blue { border-color: var(--accent2); background: var(--blue-light); }
.callout.green { border-color: var(--accent3); background: var(--green-light); }
.callout.gold { border-color: var(--gold); background: var(--highlight); }
.callout-label { font-family: 'IBM Plex Mono', monospace; font-size: 9px; letter-spacing: .15em; text-transform: uppercase; color: var(--accent); margin-bottom: .4rem; }
.callout.blue .callout-label { color: var(--accent2); }
.callout.green .callout-label { color: var(--accent3); }
.callout.gold .callout-label { color: var(--gold); }
.callout p { margin-bottom: .5rem; font-size: 13.5px; }

/* LAYOUTS */
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin: 1.5rem 0; }
.three-col { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1.25rem; margin: 1.5rem 0; }

/* CHART CONTAINER */
.chart-container { background: var(--card); border: 1px solid var(--rule); border-radius: 4px; padding: 1.25rem; }
.chart-title { font-family: 'IBM Plex Mono', monospace; font-size: 9px; letter-spacing: .12em; text-transform: uppercase; color: var(--ink3); margin-bottom: 1rem; }

/* DATA TABLE */
.data-table { width: 100%; border-collapse: collapse; font-size: 12.5px; margin: 1.5rem 0; }
.data-table th { font-family: 'IBM Plex Mono', monospace; font-size: 9px; letter-spacing: .1em; text-transform: uppercase; color: var(--ink3); text-align: left; padding: .5rem .75rem; border-bottom: 2px solid var(--ink); white-space: nowrap; }
.data-table td { padding: .55rem .75rem; border-bottom: 1px solid var(--rule); color: var(--ink2); vertical-align: middle; }
.data-table tr:last-child td { border-bottom: none; }
.data-table tr:hover td { background: #f7f9fc; }
.data-table .num { text-align: right; font-family: 'IBM Plex Mono', monospace; font-size: 12px; }
.data-table .tag { display: inline-block; font-family: 'IBM Plex Mono', monospace; font-size: 9px; padding: 2px 7px; border-radius: 2px; letter-spacing: .05em; }
.tag-red { background: #fed7d7; color: #c53030; }
.tag-amber { background: #fefcbf; color: #744210; }
.tag-green { background: #c6f6d5; color: #276749; }
.tag-blue { background: #bee3f8; color: #2a69ac; }
.tag-gray { background: #e2e8f0; color: #4a5568; }

/* BAR CHART */
.bar-chart { margin: 1.25rem 0; }
.bar-row { display: flex; align-items: center; gap: .75rem; margin-bottom: .55rem; }
.bar-label { font-size: 12px; color: var(--ink2); flex: 0 0 220px; text-align: right; line-height: 1.3; }
.bar-label.wide { flex: 0 0 260px; }
.bar-track { flex: 1; background: var(--rule); height: 10px; border-radius: 2px; overflow: hidden; }
.bar-fill { height: 100%; border-radius: 2px; }
.bar-val { font-family: 'IBM Plex Mono', monospace; font-size: 11px; color: var(--ink3); flex: 0 0 70px; min-width: 70px; flex-shrink: 0; text-align: right; }

/* STAT GRID */
.stat-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: var(--rule2); border: 1px solid var(--rule2); margin: 1.5rem 0; }
.stat-card { background: var(--card); padding: 1rem; }
.stat-card .val { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 700; line-height: 1; margin-bottom: .25rem; }
.stat-card .lbl { font-family: 'IBM Plex Mono', monospace; font-size: 9px; letter-spacing: .1em; text-transform: uppercase; color: var(--ink3); line-height: 1.4; }

/* VERBATIM */
.verbatim { font-style: italic; color: var(--ink3); font-size: 13px; border-left: 3px solid var(--rule2); padding: .5rem 1rem; margin: .75rem 0; line-height: 1.6; }

/* DIVIDER */
.divider { height: 1px; background: var(--rule); margin: 3rem 0; }

/* FUNNEL */
.funnel { display: flex; flex-direction: column; gap: .5rem; margin: 1.5rem 0; }
.funnel-step { display: flex; align-items: center; gap: 1rem; }
.funnel-bar { height: 32px; border-radius: 2px; display: flex; align-items: center; padding: 0 .75rem; font-size: 11px; font-weight: 500; color: #fff; min-width: 60px; }
.funnel-desc { font-size: 12px; color: var(--ink3); }

/* TIMELINE */
.timeline { position: relative; padding-left: 2rem; margin: 1.5rem 0; }
.timeline::before { content: ''; position: absolute; left: 7px; top: 8px; bottom: 8px; width: 2px; background: var(--rule2); }
.tl-item { position: relative; margin-bottom: 1.25rem; }
.tl-item::before { content: ''; position: absolute; left: -1.65rem; top: 6px; width: 10px; height: 10px; border-radius: 50%; background: var(--rule2); border: 2px solid var(--card); box-shadow: 0 0 0 2px var(--rule2); }
.tl-item.red::before { background: var(--accent); box-shadow: 0 0 0 2px #fc8181; }
.tl-item.amber::before { background: var(--gold); box-shadow: 0 0 0 2px #f6e05e; }
.tl-item.green::before { background: var(--accent3); box-shadow: 0 0 0 2px #68d391; }
.tl-label { font-family: 'IBM Plex Mono', monospace; font-size: 10px; color: var(--accent); letter-spacing: .05em; margin-bottom: .15rem; }
.tl-item.amber .tl-label { color: var(--gold); }
.tl-item.green .tl-label { color: var(--accent3); }
.tl-text { font-size: 13px; color: var(--ink2); }

/* REC GRID */
.rec-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1px; background: var(--rule2); border: 1px solid var(--rule2); margin: 1.5rem 0; }
.rec-card { background: var(--card); padding: 1.25rem; }
.rec-num { font-family: 'IBM Plex Mono', monospace; font-size: 10px; color: var(--accent); letter-spacing: .08em; margin-bottom: .5rem; display: flex; align-items: center; gap: .5rem; }
.rec-num::after { content: ''; flex: 1; height: 1px; background: var(--rule); }
.rec-title { font-family: 'Playfair Display', serif; font-size: 15px; font-weight: 700; margin-bottom: .5rem; }
.rec-text { font-size: 12.5px; color: var(--ink2); line-height: 1.6; }

/* FOOTER */
.report-footer { border-top: 1px solid var(--rule2); padding-top: 1.5rem; margin-top: 4rem; display: flex; justify-content: space-between; align-items: center; font-family: 'IBM Plex Mono', monospace; font-size: 9px; color: var(--ink3); letter-spacing: .08em; }

/* PRINT */
@media print {
  .page { padding: 0 2rem 2rem; max-width: 100%; }
  .cover { padding: 2rem 0 1.5rem; }
  body { font-size: 12px; }
  .kpi-strip, .callout, .two-col, .chart-container,
  .rec-grid, .rec-card, .data-table, .funnel, .bar-chart { page-break-inside: avoid; }
  .section-header, h2 { page-break-after: avoid; }
}
```

---

## Diretrizes Editoriais

### Fluxo de cada seção
1. **Parágrafo de abertura** — contexto e hipótese
2. **Componente visual** — tabela, gráfico ou stat grid com os dados
3. **Callout** — síntese do insight mais importante daquele bloco
4. **Parágrafo de fechamento** — conclusão ou ponte para a próxima seção

### Hierarquia de ênfase no texto
- `<strong>` para métricas e termos-chave dentro de parágrafos
- Callout para insights que mudam a leitura do relatório
- Itálico (`<em>`) nos títulos para a palavra que resume o tema da seção

### Uso das cores semânticas
| Cor | Quando usar |
|-----|-------------|
| `var(--accent)` vermelho | Alertas, problemas críticos, queda, risco |
| `var(--accent2)` azul | Dados neutros, volume, informação analítica |
| `var(--accent3)` verde | Metas atingidas, positivo, retenção, crescimento |
| `var(--gold)` âmbar | Atenção, misto, intermediário, tombamento |

### Densidade e ritmo
- Seções longas: intercale pelo menos um componente visual a cada 2 parágrafos
- Nunca empilhe dois callouts sem parágrafo entre eles
- Tabelas com mais de 8 colunas: reduzir font-size para `11.5px`
- KPI Strip: 4 a 6 itens é o ideal; ajuste `grid-template-columns` conforme a quantidade
- Callouts que seguem um `.two-col` ficam **fora** do grid, com largura total

### Nomenclatura das seções
Use o padrão `01 · Título — subtítulo em itálico`. Seções típicas:
1. Contexto e escopo
2. Visão geral dos dados (volume, distribuição)
3. Análise por segmento / corte principal
4. Análise temporal / cohorts
5. Fatores causais / correlações
6. Sinais preditivos e recomendações

---

## Checklist antes de entregar

- [ ] Fontes Google importadas corretamente
- [ ] CSS variables declaradas no `:root`
- [ ] Cover com eyebrow, h1 com `<em>`, subtítulo e meta-pills
- [ ] KPI strip com `grid-template-columns` igual ao número exato de KPIs e `background: var(--card)` em cada `.kpi`
- [ ] Nenhum `.kpi-val` quebrando linha — reduzir font-size individualmente se necessário
- [ ] Nenhum `.bar-row` com valor fora da linha — `.bar-val` com `min-width: 70px; flex-shrink: 0`
- [ ] Seções com `section-num` em dois dígitos (01, 02...)
- [ ] Pelo menos um callout por seção
- [ ] Tabelas com `.num` para colunas numéricas
- [ ] Two-col com `align-items: stretch` e callouts fora do grid quando necessário
- [ ] Footer com nome da empresa, título e fonte dos dados
- [ ] `@media print` incluído
- [ ] Arquivo é um único `.html` auto-contido (sem dependências externas além das fontes)
