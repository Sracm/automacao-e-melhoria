# Mapeamento 01 — Adm-Fin / Departamento Pessoal (Folha e Ponto)

## 1. Reunião 21/12/2026 — Simoni (Folha: Horas Extras e Adicionais)

### Cenário Atual (AS-IS)
- Acessa o **Transnet** e exporta dois arquivos de resumo da folha: um em **PDF** e outro em **CSV**.
- Compara os valores totais para validar se os dois relatórios estão batendo.
- Quando os totais **não batem**, realiza conferência **manual evento por evento** da folha até identificar qual evento gerou a divergência, para só então realizar as correções.

### Proposta Funcional (TO-BE — Plano de Ação de Automação)
- Tela de conferência automática conectada ao **Transnet** que lê os dois arquivos (PDF + CSV).
- Cruzamento automático **linha a linha por evento da folha** exibindo: Código do Evento, Descrição, Valor PDF, Valor CSV, **Diferença (R$)** e Status (OK / Divergente).
- Filtro imediato para exibir apenas divergências, acelerando a correção e reduzindo risco humano.
- **Escopo atual:** Plano de ação e especificação funcional (sem desenvolvimento de sistema nesta fase).

---

## 2. Reunião 22/12/2026 — Gabi (Folha Ponto, Horas Extras e Plataforma i9)

### Contexto & Lacuna Estrutural
- Utiliza o CRM criado com IA chamado **i9**.
- **Gargalo de escopo:** Atualmente o **i9 contempla somente motoristas**, deixando de fora o **pessoal interno/administrativo**.

### 2A. Fluxo de Atestados Médicos
- **Cenário Atual (AS-IS — Triplo Retrabalho):**
  - Existe um **grupo de WhatsApp** onde os gestores enviam os atestados dos funcionários (no i9 hoje constam apenas motoristas; falta incluir os funcionários administrativos).
  - Gabi entra no grupo, baixa a foto/imagem do atestado e lê manualmente Nome, Matrícula, CID e dias de afastamento.
  - Realiza **3 lançamentos manuais**: (1) tela de atestados do **Transnet**, (2) sistema **i9** e (3) **planilha Excel** de controle.
- **Proposta Funcional (TO-BE — Arquitetura 100% Supabase):**
  - **Captura & Leitura por IA:** WhatsApp Business Cloud API conectado às **Supabase Edge Functions** + **Supabase Storage (bucket privado LGPD)** + IA Multimodal (Gemini Vision / Azure AI Document Intelligence) lê automaticamente Nome, CID, Data Início e Dias.
  - **Match de Matrícula no Transnet:** Como o atestado não traz matrícula, a Edge Function consulta a tabela de funcionários sincronizada do Transnet no **Supabase Postgres** (Motoristas + Administrativos), faz o "bate" do nome e preenche a matrícula automaticamente.
  - **Tabela Estruturada (6 Colunas no Postgres — elimina o Excel):** `Matrícula`, `Nome Funcionário`, `Data Início Atestado`, `Data Fim Atestado`, `CID`, `Quantidade de Dias Afastado`.
  - **3 Alertas Visuais Obrigatórios (`pg_cron` + Supabase Realtime):**
    1. **Atestado > 15 dias:** Alerta piscante em texto branco com fundo vermelho (*ultrapassa 15 dias permitidos — afastamento*).
    2. **Mesmo funcionário com CID diferente ultrapassando 15 dias acumulados:** Mesmo alerta piscante em texto branco com fundo vermelho.
    3. **7 dias antes do término (D-7):** Alerta visual para ligar para o funcionário e avisá-lo sobre a volta ao trabalho.
  - **Trava do Analista (Auth + RLS) → Input Automático no Transnet (`pgmq`):** Analista confere foto × dados e clica em **Aprovar**; pós-aprovação, fila **Supabase Queues (`pgmq`)** + **Edge Function** executam o input automático sem interferência humana no **ERP Transnet**.

### 2B. Fluxo de Advertências e Suspensões
- **Cenário Atual (AS-IS):**
  - **Módulo não está ativo no i9** (precisa ser montado do zero).
  - Solicitações chegam por um **grupo específico de WhatsApp** e Gabi digita manualmente nome, matrícula, tipo de advertência e dias no **Transnet**.
- **Proposta Funcional (TO-BE — Novo Módulo Completo no i9):**
  1. **Gestor aplica e lança no i9 (Trava de Foto Obrigatória):** Faz o upload/anexo da **foto da advertência ou suspensão** (o sistema **não permite dar sequência sem o anexo da foto**), preenche `Matrícula`, `Nome Funcionário`, `Motivo` e — quando for **Suspensão** — informa obrigatoriamente `Data Inicial` e `Data Final`.
  2. **Módulo de Aprovação (Analista Gabi):** Gabi confere a foto anexada e os dados preenchidos e aprova (ou devolve para ajuste).
  3. **Input Automático no ERP Transnet:** Pós-aprovação, o sistema faz o **input automático no Transnet sem interferência humana**.
  4. **Painel Gerencial para os Gestores:** Nova tela de acompanhamento com quantidade de advertências e suspensões **por funcionário, por mês, por ano e por motivos**.
