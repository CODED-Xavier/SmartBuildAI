# 🏗️ SmartBuild AI — Centro Comunitário Nova Praça

Sistema multiagente local para estudo de viabilidade técnica, arquitetônica, sustentável e orçamentária aplicado à construção pública, desenvolvido com **n8n** e **LM Studio (`qwen2.5-7b-instruct-1m`)**.

## 📋 Visão Geral do Projeto

Projetos de arquitetura e engenharia envolvem restrições urbanísticas, normativas e financeiras interdependentes. Em vez de depender de um único prompt monolítico — que tende a estourar a janela de contexto e gerar alucinações numéricas em modelos compactos —, o **SmartBuild AI** organiza o fluxo em uma **linha de montagem sequencial com 8 agentes especialistas e 16 skills**, além de ferramentas determinísticas de cálculo.

### Condicionantes do Caso (*Centro Comunitário Nova Praça*)

* **Terreno:** Lote urbano plano de `1.800 m²` (zona mista)
* **Taxa de Ocupação Máxima:** `60%` (até `1.080 m²` de área edificável)
* **Permeabilidade Mínima do Solo:** `25%` (`450 m²`)
* **Teto Orçamentário Rígido:** `R$ 2.800.000,00` (incluindo obra civil, instalações, sistemas sustentáveis e praça externa)
* **Normas Aplicadas:** NBR 9050 (Acessibilidade), NBR 5410 (Elétrica), NBR 5626 (Água Fria), PPCI e referenciais CUB/SINAPI

## 🗂️ Estrutura Recomendada do Repositório

```text
smartbuild-ai/
├── README.md
├── workflow/
│   └── SmartBuild_AI_workflow.json   # Fluxo sanitizado exportado do n8n (8 agentes + Calculator Tool)
├── docs/
│   ├── Dossie_Parte_I_Documentacao.pdf
│   └── Dossie_Parte_II_Analise_Critica.pdf
└── briefing/
    └── input_nova_praca.txt          # Briefing inicial utilizado no Chat Trigger
```

## ⚙️ Arquitetura do Pipeline Multiagente

O workflow (`workflow/SmartBuild_AI_workflow.json`) é disparado pelo nó **`When chat message received`** e conduz a reunião técnica em 8 etapas sequenciais, onde cada agente encerra sua resposta com uma tag estruturada de auditoria:

| Etapa | Agente | Integrante | Skills Aplicadas | Tag de Saída / Handoff |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Orquestrador** | Danilo | `WBS Scope Decomposition` • `Rigid Constraint Lock` | `PARÂMETROS` |
| **02** | **Analista de Viabilidade Urbana** | Italo | `Urban Parameter Audit` • `NBR 9050 Accessibility Compliance` | `LIMITES URBANOS` |
| **03** | **Arquiteto-Chefe** | Taynara | `Acoustic & Flow Zoning` • `Passive Bioclimatic Design` | `PROPOSTA ARQUITETÔNICA` |
| **04** | **Engenheiro Estrutural** | Thayna | `Modular Grid Coordination` • `Long-Span Roof Optimization` | `ESTRUTURA` |
| **05** | **Especialista em Sustentabilidade** | Mariana | `Green ROI & Payback Focus` • `Low-Carbon Material Selection` + *Calculator* | `SUSTENTABILIDADE` |
| **06** | **Engenheiro de Instalações (MEP)** | Leonardo | `Demand-Based Sizing` • `Maintainability & Code Rigor` | `INSTALAÇÕES` |
| **07** | **Orçamentista e Planejador** | Elizabeth | `CUB/SINAPI Cost Parametrization` • `Value Engineering Cuts` + *Calculator* | `ORÇAMENTO` |
| **08** | **Redator Executivo / Consolidador** | Edivaldo | `Decision-Oriented Synthesis` • `Cross-Discipline Data Traceability` | *Proposta Executiva Consolidada* |

### Destaques Técnicos

* **Execução 100% Local:** Roda offline via **n8n** + **LM Studio** (`qwen2.5-7b-instruct-1m`), garantindo privacidade dos dados e custo zero de API externa.
* **System Prompts em Inglês, Saída em Português:** Instruções otimizadas em inglês para maior obediência lógica do modelo 7B, com saída forçada em Português (Brasil) e teto de palavras por nó (`150` a `250` palavras).
* **Blindagem Matemática (`toolCalculator`):** Invocação obrigatória da calculadora determinística nos nós de **Sustentabilidade** e **Orçamento**, proibindo cálculos mentais pelo LLM.

## 🔒 Sanitização do Workflow e Como Configurar Credenciais ao Importar

Por boas práticas de segurança e privacidade antes da publicação no GitHub, o arquivo `workflow/SmartBuild_AI_workflow.json` foi **sanitizado**:
* Foram removidos o caminho local do sistema operacional (`C:/Users/...`), os identificadores internos da instância do n8n (`instanceId`, `versionId`, `webhookId`) e os **IDs internos das credenciais** (`credentials.openAiApi`) nos 8 nós de modelo de linguagem (`OpenAI Chat Model` a `OpenAI Chat Model7`).

### Como resolver o aviso de credencial após importar no n8n

Ao importar o JSON em uma nova instância do **n8n**, os 8 nós de modelo exibirão um alerta indicando que nenhuma credencial está selecionada. Para ativar o fluxo em menos de 1 minuto:

1. **Crie ou selecione a credencial local no n8n:**
   * Acesse **Credentials → Add Credential → OpenAI API**.
   * Em **API Key**, preencha qualquer texto fictício (ex.: `lm-studio` — o LM Studio local não exige chave real, mas o campo do n8n é obrigatório).
   * Em **Base URL**, informe o endereço do servidor local do **LM Studio** (padrão: `http://localhost:1234/v1` ou `http://host.docker.internal:1234/v1` caso o n8n esteja rodando em Docker).
2. **Vincule a credencial nos 8 nós de modelo:**
   * Abra cada um dos 8 nós **`OpenAI Chat Model`** (`OpenAI Chat Model` até `OpenAI Chat Model7`) e selecione a credencial criada no campo **Credential to connect with**.
   * Confirme que o campo **Model** está definido como `qwen2.5-7b-instruct-1m` (ou o ID exato do modelo carregado no seu LM Studio).

## 🚀 Como Executar Localmente

1. **Subir o Modelo Local no LM Studio:**
   * Carregue o modelo `qwen2.5-7b-instruct-1m`.
   * Inicie o servidor local compatível com a API da OpenAI (`http://localhost:1234/v1`).
2. **Importar e Configurar o Workflow no n8n:**
   * No painel do **n8n**, clique em **Create Workflow → Import from File** e selecione `workflow/SmartBuild_AI_workflow.json`.
   * Vincule a credencial do LM Studio nos 8 nós de modelo conforme explicado na seção anterior.
   * *(Opcional)* Ative os nós `Convert to File` e `Read/Write Files from Disk` ao final do fluxo para salvar automaticamente o arquivo `./Proposta_Centro_Comunitario_Nova_Praca.txt`.
3. **Disparar o Briefing:**
   * Abra o chat do nó **`When chat message received`** e envie o conteúdo de `briefing/input_nova_praca.txt`.

## 📝 Input Inicial (Briefing)

```text
Solicitação de Projeto: Centro Comunitário Nova Praça
Precisamos do estudo de viabilidade técnica, arquitetônica e orçamentária para a construção do Centro Comunitário Nova Praça.
Dados e Restrições Obrigatórias:
- Terreno: Lote urbano plano de 1.800 m², localizado em zona mista, com taxa de ocupação máxima de 60% (até 1.080 m² de área edificável) e permeabilidade mínima do solo de 25%.
- Teto Orçamentário Rígido: R$ 2.800.000,00 (dois milhões e oitocentos mil reais), já incluindo obra civil, instalações, sistemas sustentáveis e urbanização da praça externa.
- Programa de Necessidades:
  1. Auditório multiuso para 120 pessoas com tratamento acústico básico;
  2. 3 salas modulares para oficinas comunitárias e capacitação;
  3. Biblioteca comunitária com espaço de leitura;
  4. Cozinha experimental/didática;
  5. Bloco administrativo, recepção e sanitários acessíveis (NBR 9050);
  6. Praça aberta integrada ao edifício com bicicletário e áreas de convivência.
- Requisitos Adicionais: Conformidade integral com a NBR 9050, soluções passivas de conforto térmico/iluminação natural e sistemas de eficiência energética e reúso de água com bom custo-benefício.
Por favor, iniciem a reunião de projeto e entreguem a proposta executiva consolidada dentro do orçamento.
```

## 🔍 Resumo da Análise Crítica e Evoluções Futuras

* **Governança de Restrições:** O *Orquestrador* e o *Analista de Viabilidade Urbana* atuam como filtros rígidos no início do pipeline, garantindo que a concepção arquitetônica respeite os `1.080 m²` edificáveis, os `25%` de área permeável e a `NBR 9050` antes de qualquer especificação técnica.
* **Mitigação de Riscos:** O limite de palavras por agente evita estouro de contexto no Qwen 2.5 7B, enquanto a consolidação explícita no *Redator Executivo* (puxando individualmente os 7 pareceres anteriores) impede perda de dados ao longo da cadeia.
* **Próximos Passos:** Adoção de saída em JSON tipado (`Structured Output Parser`), injeção cumulativa de quantitativos direto no *Orçamentista* e criação de um laço condicional (`IF`) para engenharia de valor automática caso o orçamento ultrapasse `R$ 2.800.000,00`.

## 👥 Equipe — SmartBuild AI

* **Danilo** — Orquestrador
* **Italo** — Analista de Viabilidade Urbana
* **Taynara** — Arquiteta-Chefe
* **Thayna** — Engenheira Estrutural
* **Mariana** — Especialista em Sustentabilidade e Eficiência Energética
* **Leonardo** — Engenheiro de Instalações (MEP)
* **Elizabeth** — Orçamentista e Planejadora
* **Edivaldo** — Redator Executivo / Consolidador