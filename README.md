# 🥤 Copiloto FYS — Vendas em Padarias com IA

> **Desafio DIO:** Copiloto de Vendas com IA para Atendimento em Loja  
> **Autor:** Leandro Péricles Fabrício  
> **Data:** Junho/2026

---

## 🎯 Tema Escolhido

**Ativação do refrigerante FYS (Heineken Brasil) no canal padarias**, com foco em escalar a presença do produto sem depender da visita ativa do vendedor.

O FYS é um refrigerante com 50% menos açúcar, posicionado como alternativa diferenciada no mercado de bebidas não alcoólicas. Apesar do mercado de Refrigerantes s/Cola em padarias representar **245,8 mil HL no Brasil**, o FYS captura apenas **0,9%** desse volume — uma oportunidade enorme, subexplorada.

---

## 🔥 Problema que o Copiloto Resolve

```
Como aumentar a presença de FYS em padarias
sem depender da visita ativa do vendedor?
```

**Tensão central identificada:**
- Vendedores tendem a priorizar contas com alto volume de cervejas
- Padarias ficam subatendidas na rotina comercial
- São Paulo concentra 21% das padarias brasileiras — alta densidade, baixa cobertura

**O Copiloto FYS existe para:**
- Apoiar o vendedor em cada fase do atendimento (prospecção → pitch → objeção → follow-up)
- Reduzir o tempo de preparo antes de cada visita
- Aumentar a taxa de conversão em padarias com respostas mais assertivas
- Escalar o atendimento sem escalar o custo da equipe de campo

---

## 🧠 Abordagem: Copiloto + Agente

O projeto adota uma arquitetura híbrida:

| Camada | Função |
|--------|--------|
| **Chatbot** | Interface de conversa para o vendedor digitar o contexto do atendimento |
| **Copiloto** | Apoio ativo ao vendedor — sugere pitchs, respostas e próximos passos |
| **Agente** | Comportamento orientado a fase do funil — identifica o estágio e age de forma contextual |

O agente detecta automaticamente em qual fase da venda o vendedor está (prospecção, pitch, objeção, follow-up ou pedido) e adapta a resposta ao contexto.

---

## 📁 Estrutura do Projeto

```
copiloto-fys-padarias/
│
├── README.md                          ← Este arquivo
├── AGENTS.md                          ← System Instructions do agente
│
├── prompts/
│   └── prompt-principal.md            ← Prompt completo com contexto, exemplos e estrutura de resposta
│
└── knowledge/
    ├── produtos.md                    ← Linha FYS, embalagens, diferenciais, HeiShop
    ├── perguntas-frequentes.md        ← FAQs de donos de padaria
    └── objecoes.md                    ← 8 objeções mapeadas com respostas e viradas estratégicas
```

---

## 💡 Como o Copiloto Funciona

O vendedor descreve a situação em linguagem natural. O agente identifica a fase do atendimento e devolve uma resposta estruturada em 4 blocos:

```
💡 LEITURA DA SITUAÇÃO
   Diagnóstico rápido do contexto

🎯 SUGESTÃO DE ABORDAGEM
   O que fazer e como agir

💬 EXEMPLO DE FALA OU MENSAGEM
   Texto pronto para usar ou adaptar

➡️ PRÓXIMO PASSO
   Ação concreta e imediata
```

---

## 💬 Exemplos de Conversa

---

### Exemplo 1 — Pitch em padaria cold

**Vendedor:**
> "Vou entrar em uma padaria que nunca comprou FYS. Como apresento o produto?"

**Copiloto FYS:**

💡 **LEITURA DA SITUAÇÃO**
Prospecção em padaria cold. Objetivo: despertar interesse e garantir espaço na geladeira.

🎯 **SUGESTÃO DE ABORDAGEM**
Comece pelo consumidor, não pelo produto. Pergunte o que o cliente da padaria pede em bebidas não alcoólicas — depois posicione o FYS como resposta a uma demanda que o dono já reconhece.

💬 **EXEMPLO DE FALA**
> "Aquele cliente de balcão que toma café e pede uma bebida pra acompanhar — o que ele costuma pedir? [...] Entendo. O FYS cobre exatamente esse público: quer algo diferente da Coca, com menos açúcar e mais sabor de verdade. Está crescendo muito em padarias porque agrega ao mix sem canibalizar cerveja."

➡️ **PRÓXIMO PASSO**
Pergunte quantas portas de geladeira ele tem e mostre a disposição sugerida de gôndola.

---

### Exemplo 2 — Respondendo objeção de desconhecimento

**Vendedor:**
> "O dono disse que seus clientes não conhecem FYS e tem medo de ficar com estoque parado."

**Copiloto FYS:**

💡 **LEITURA DA SITUAÇÃO**
Objeção de risco percebido. Não é rejeição ao produto — é aversão ao novo.

🎯 **SUGESTÃO DE ABORDAGEM**
Transforme o desconhecimento em oportunidade de diferenciação regional. Proponha pedido-teste pequeno para eliminar o risco.

💬 **EXEMPLO DE FALA**
> "Faz sentido — é um produto em expansão. Mas aqui tem uma oportunidade: você vai ser um dos primeiros da região a oferecer essa alternativa. O pedido inicial é pequeno, sem risco, e a gente acompanha a saída juntos nos primeiros 15 dias."

➡️ **PRÓXIMO PASSO**
Propor 1 fardinho de Laranja + 1 de Limão Siciliano como pedido-teste. Combinar check-in em 15 dias.

---

### Exemplo 3 — Follow-up pós-visita sem retorno

**Vendedor:**
> "Visitei ontem, ele ficou de pensar. Como retomo sem parecer insistente?"

**Copiloto FYS:**

💡 **LEITURA DA SITUAÇÃO**
Follow-up de decisão pendente. O objetivo é manter o interesse aquecido sem pressionar.

🎯 **SUGESTÃO DE ABORDAGEM**
Envie uma mensagem curta com uma informação útil — não uma pergunta de fechamento direta. Demonstra valor, não desespero.

💬 **MENSAGEM SUGERIDA (WhatsApp)**
> "Oi [nome], tudo bem? Lembrei que você mencionou o movimento do fim de semana — os sabores FYS Laranja e Limão têm tido saída forte em padarias da região. Quando quiser, posso montar um mix inicial pra você testar sem comprometer espaço. Abraço!"

➡️ **PRÓXIMO PASSO**
Aguardar 24h. Se não houver resposta, ligar no 3º dia propondo uma visita rápida de 10 minutos.

---

## 🗂️ Base de Conhecimento Utilizada

| Arquivo | Conteúdo |
|---------|----------|
| `knowledge/produtos.md` | Linha FYS completa: sabores, embalagens, diferenciais, rentabilidade, como pedir via HeiShop e materiais de PDV |
| `knowledge/perguntas-frequentes.md` | 15 perguntas reais de donos de padaria sobre produto, pedido, entrega, pagamento e exposição |
| `knowledge/objecoes.md` | 8 objeções mapeadas com diagnóstico, resposta estruturada, virada estratégica e sinais de compra |

---

## 🔗 Conexão com Estratégia de RevOps

Este copiloto é a camada operacional de uma estratégia mais ampla de **Revenue Operations (RevOps)** e **Data-Driven Marketing** para o FYS. Ele está alinhado com os seguintes objetivos estratégicos:

- **Reduzir dependência da visita ativa** → Copiloto escala o atendimento via canal digital
- **Aumentar taxa de conversão em padarias** → Respostas a objeções estruturadas por dados
- **Alimentar o CRM (HeiShop)** → Cada interação gera registro de interesse e follow-up
- **Base para agentes autônomos futuros** → Este copiloto é o ponto de partida para um sistema multiagente completo

---

## 🚀 Melhorias Futuras

| Prioridade | Melhoria |
|------------|---------|
| Alta | Integração com HeiShop via API — copiloto puxa histórico real do PDV antes de sugerir abordagem |
| Alta | Score de priorização de padarias — agente ranqueia PDVs por potencial com base em dados geográficos e de mercado |
| Média | Geração automática de mensagem de follow-up por WhatsApp — vendedor aprova com um clique |
| Média | Painel de desempenho por vendedor — taxa de conversão por tipo de objeção respondida |
| Baixa | Versão de voz — copiloto acessível por áudio para vendedores em campo sem tempo de digitar |
| Baixa | Módulo de treinamento — casos simulados para novos vendedores praticarem com o copiloto |

---

## 🛠️ Stack e Ferramentas

- **Modelo de linguagem:** Claude (Anthropic) via Google AI Studio
- **Framework de instrução:** FAII v2.0 (Leandro Péricles Fabrício / Edifício Consulting)
- **Plataforma B2B de referência:** HeiShop (Heineken Brasil)
- **Formato de entrega:** Repositório GitHub com arquivos Markdown estruturados

---

## 📌 Sobre o Autor

**Leandro Péricles Fabrício**  
AI Systems Architect & Digital Transformation Strategist  
Fundador da Edifício Consulting | DIO Campus Expert — Turma 16  

🌐 [leandropericles.com.br](https://leandropericles.com.br)  
💼 [linkedin.com/in/leandropericles](https://linkedin.com/in/leandropericles)  
🐙 [github.com/leandropericles](https://github.com/leandropericles)

---

> *"O copiloto não substitui o vendedor — amplifica o que ele já sabe fazer bem."*
