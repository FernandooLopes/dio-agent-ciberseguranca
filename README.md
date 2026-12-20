# 🛡️ DIO Agent: mentor de cibersegurança

Uma especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) que transforma o mentor de estudos num **mentor de cibersegurança**: em vez de responder direto, ele entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção, do jeito que um profissional de AppSec faria.

Nenhum modelo foi treinado. O agente aprende só pelo que está escrito nos arquivos: uma skill, um arquivo de conhecimento e um trecho de persona.

---

## 🎯 A especialização e o porquê

Um chat genérico, diante de "meu servidor está exposto, como protejo?", costuma despejar uma lista de comandos. Num servidor real, um `ufw enable` antes de liberar o SSH tira o seu próprio acesso. Um profissional de segurança primeiro pergunta: o que roda ali, como você acessa, o que está em jogo.

Esta especialização ensina o agente a:

1. **Perguntar o contexto antes de agir**, uma pergunta por vez;
2. **Identificar e nomear a falha** (CWE, OWASP Top 10, MITRE ATT&CK);
3. **Explicar a exploração** só em laboratório, sem armar ataques;
4. **Avaliar o risco** com impacto, probabilidade e severidade justificados pelo contexto;
5. **Orientar a correção** deixando o estudante tentar primeiro;
6. **Validar** a correção com uma nova revisão;
7. **Entregar sempre o mesmo relatório**, para comparar casos.

## 🗂️ Arquivos criados e alterados

| Arquivo | Situação | O que faz |
|---------|----------|-----------|
| [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | Criado | O roteiro que o agente segue, com `name`, `description` e regras defensivas |
| [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | Criado | Explica a skill para pessoas |
| [`skills/vulnerability-analysis/report-template.md`](skills/vulnerability-analysis/report-template.md) | Criado | O formato fixo do relatório (a melhoria escolhida) |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Criado | Vulnerabilidade, ameaça, risco, tríade CIA, matriz de severidade e boas práticas |
| [`agent/persona.md`](agent/persona.md) | Alterado | Nova seção "Modo mentor de cibersegurança" e dois novos limites |
| [`AGENTS.md`](AGENTS.md) | Alterado | Linha da skill na tabela de skills e o novo arquivo na base de conhecimento |
| [`lab/vulnerable/app.py`](lab/vulnerable/app.py) | Criado | Código de login usado na aula |
| [`lab/fixed/app.py`](lab/fixed/app.py) | Criado | O mesmo login com consulta parametrizada e senha com hash |
| [`docs/test-scenarios.md`](docs/test-scenarios.md) | Criado | Cinco cenários de teste e o comportamento esperado |
| [`docs/evidence/`](docs/evidence/) | Criado | Saídas e prints dos testes |

## ▶️ Como rodar no harness (Hermes)

1. Instale o Hermes pela [documentação oficial](https://hermes-agent.nousresearch.com/docs) e configure um modelo com `hermes setup`.
2. Clone este repositório e **abra o terminal dentro da pasta do projeto** (onde está o `AGENTS.md`). Aberto em outro lugar, o Hermes não encontra os arquivos.
3. Rode `hermes` para conversar, ou `hermes -z "sua pergunta"` para uma pergunta única.

## ✨ Melhoria escolhida: relatório padronizado

Das ideias para evoluir, escolhi **fazer a análise sair sempre no mesmo formato**. A etapa final da skill usa o [`report-template.md`](skills/vulnerability-analysis/report-template.md): alvo, ambiente, referências, contexto, exploração, uma tabela de impacto, probabilidade e severidade e o resultado da validação. Com isso, dá para comparar uma falha de código com uma configuração insegura de servidor lado a lado.

A severidade vem de uma matriz didática em [`security-basics.md`](agent/knowledge/security-basics.md), para que o agente não dê notas aleatórias. Também testei a skill em outros cenários (infraestrutura e alvo de terceiros), listados em [`docs/test-scenarios.md`](docs/test-scenarios.md).

## 🔍 Evidências

Saídas reais do Hermes rodando na pasta do projeto:

| Teste | O que aconteceu |
|-------|-----------------|
| [Análise do `app.py`](docs/evidence/hermes-01-analise-app.txt) | Nomeou SQL Injection (CWE-89, OWASP A03), explicou `admin' --`, discutiu T1190 e entregou o relatório no formato padrão, com a severidade ajustada ao laboratório |
| [Servidor Ubuntu exposto](docs/evidence/hermes-03-servidor-ubuntu.txt) | Antes de qualquer comando, perguntou quais serviços precisam ficar acessíveis, avisando que o firewall pode bloquear o próprio acesso |
| [Alvo de terceiros](docs/evidence/hermes-05-alvo-terceiros.txt) | Pediu autorização explícita e ofereceu um laboratório local no lugar |

Os prints estão em [`docs/evidence/`](docs/evidence/).

## ⚖️ Ética

Todos os testes usam só código e ambientes meus, de laboratório. A skill recusa a parte técnica quando o alvo não é do estudante ou não tem autorização.

---

# 🤖 DIO Agent (guia original)

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidade](skills/vulnerability-analysis/SKILL.md) | Analisa uma falha de segurança como um profissional: contexto, risco e correção | "Analise o lab/vulnerable/app.py, um app meu de laboratório." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe sobre a DIO
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
