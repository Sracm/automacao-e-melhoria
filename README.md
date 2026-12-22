# Projeto: Automação e Melhoria — Expresso Planalto

Repositório central do levantamento de processos, diagnóstico de gargalos e propostas funcionais de automação e evolução da **Plataforma i9 (CRM Evoluído)** da **Expresso Planalto**, integrada ao **Transnet (ERP Central — Folha & Ponto)** com arquitetura **100% Supabase**.

- **Responsável:** Antonio — Analista de Dados
- **Diretoria / Patrocínio:** Guilherme Máximo
- **Ciclo de Imersão:** 21/12/2026 a 08/01/2027

## Links Online (Acesso 24h para Diretoria)

- **Apresentação Online Interativa (15 slides + alertas piscantes):** https://sracm.github.io/automacao-e-melhoria/
- **Download Direto do PDF (15 slides):** https://sracm.github.io/automacao-e-melhoria/apresentacao/Apresentacao_Automacao_e_Melhoria_Expresso_Planalto.pdf
- **Repositório GitHub:** https://github.com/Sracm/automacao-e-melhoria

## Processos de Automação Salvos (Onda 1 — Adm-Fin / DP)

1. **Conferência Automática de Folha (Simoni — 21/12):**
   - Novo módulo na Plataforma i9 conectado ao Transnet (via Supabase Edge Function) para leitura automática dos dois resumos da folha (**PDF × CSV**), comparação linha a linha por evento e coluna automática de diferenças.
2. **Gestão de Atestados & Advertências/Suspensões no i9 (Gabi — 22/12):**
   - **Base Unificada (Supabase Postgres + RLS):** Motoristas + Administrativos sincronizados com o Transnet.
   - **Atestados Médicos:** Captura WhatsApp (Meta Cloud API) + Supabase Edge Functions/Storage + IA Multimodal → Match de Matrícula no Transnet → Tabela oficial (6 colunas: `Matrícula`, `Nome Funcionário`, `Data Início`, `Data Fim`, `CID`, `Qtd. Dias`) → 3 Alertas (`>15d` piscante vermelho/branco, soma `>15d` em CID diferente piscante vermelho/branco, e `D-7` para ligar avisando retorno) → **Trava do Analista** → Input automático no ERP Transnet (`pgmq`).
   - **Novo Módulo de Advertências e Suspensões (a montar no i9):** Upload obrigatório de foto (Supabase Storage — bloqueia sem foto), preenchimento de `Matrícula`, `Nome`, `Motivo` e `Data Inicial/Final` para suspensão → **Módulo de Aprovação (Gabi)** → Input automático no ERP Transnet (`pgmq`) + **Painel Gerencial Realtime para Gestores** (por funcionário, mês, ano e motivos).

## Estrutura do Projeto

- `index.html` — Versão online publicada no GitHub Pages (com botão de download do PDF).
- `apresentacao/`
  - `Apresentacao_Automacao_e_Melhoria_Expresso_Planalto.pdf` — Apresentação executiva widescreen (16:9, 15 slides).
  - `apresentacao.html` / `index.html` — Código-fonte visual dos slides.
- `mapeamentos/`
  - `01-adm-fin-folha-ponto.md` — Registro estruturado das entrevistas de 21/12 (Simoni) e 22/12 (Gabi).
