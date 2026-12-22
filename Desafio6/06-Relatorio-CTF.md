
# Advent of Cyber 2026 — Dia 6: hLLM Alone

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 15/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** AI / Red Team AI
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

McSkidy está convencida de que um ser humano não escreveu manualmente o e-mail de *phishing* que esvaziou Wareville: o nível de personalização (nome, cargo e gerente de cada morador) era preciso demais, e o volume de envios rápido demais para execução manual. A pergunta central é direta: **como uma campanha tão personalizada conseguiu esvaziar a cidade inteira em uma única manhã?**

Para descobrir o mecanismo por trás do ataque — e usar a mesma tecnologia de forma defensiva —, ela investiga o funcionamento de **LLMs (*Large Language Models*)** e utiliza a assistente de IA do próprio SOC de Wareville, o **AIDE**, para analisar o e-mail suspeito e reforçar a segurança do porto da cidade.

### Objetivos de Aprendizagem

- Explicar como um modelo de linguagem grande (LLM) gera texto.
- Definir o conceito de previsão do próximo token (*next-token prediction*).
- Utilizar um LLM para pesquisa de segurança, análise de e-mail e apoio à defesa.
- **Alvo / Sistema:** AIDE (*AI Investigation and Detection Engine*) — Assistente de IA do SOC de Wareville e artefatos de e-mail/porto (Lab TryHackMe)
- **Principais Ferramentas / Técnicas:** Assistente LLM (AIDE), análise de e-mail e URLs assistida por IA, revisão de segurança
- **Conceitos-Chave:** `LLM`, `Next-Token Prediction`, `Transformer`, `Alucinação (Hallucination)`, `AIDE`, `Typosquatting`, `Spear Phishing`

---

## 2. Investigação e Análise de Evidências

### Hipótese de Geração Automatizada

- A consistência de contexto (nome, função e gerente de cada destinatário) aliada à velocidade do disparo indicou o uso provável de um **LLM** para gerar mensagens de *spear phishing* personalizadas em escala, superando limitações de campanhas manuais tradicionais.

### Análise com o AIDE (*AI Investigation and Detection Engine*)

- **Triagem do E-mail de Phishing:** O AIDE foi utilizado para inspecionar o conteúdo suspeito, destacando a URL maliciosa presente na mensagem (`https://tbfc-holiday-2026.thm/confirm`) e identificando a técnica de domínio falso como **Typosquatting**.
- **Proteção do Porto de Wareville:** Como o porto foi avaliado como o provável próximo alvo dos atacantes, o assistente apoiou as tarefas de verificação e proteção da infraestrutura, resultando na captura da flag `THM{lighthouse_secured!}`.

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — The Machine Behind the Message**

   - **Pergunta 1:** `next-token`
   - **Pergunta 2:** `hallucination`
   - **Pergunta 3:** `one token at a time`
2. **Tarefa 2 — Helping McSkidy With LLMs**

   - **Pergunta 1:** `https://tbfc-holiday-2026.thm/confirm`
   - **Pergunta 2:** `Typosquatting`
   - **Pergunta 3:** `THM{lighthouse_secured!}`
   - **Pergunta 4:** `No answer needed`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Superar a Dica Clássica de "Erros de Português":** Como LLMs geram textos fluentes, coerentes e sem erros gramaticais, campanhas de conscientização precisam focar em remetente real, domínios similares (*typosquatting*), gatilhos de urgência e verificação em segundo canal (*out-of-band*).
  - **Controles Técnicos de E-mail e Autenticação:** Aplicar políticas rígidas de SPF, DKIM e DMARC, filtros anti-phishing/anti-typosquatting e MFA resistente a phishing (FIDO2 / Passkeys).
  - **Revisão Humana (*Human-in-the-Loop*) no Uso de LLMs:** Nunca executar comandos, aplicar regras de firewall ou tomar decisões críticas de resposta a incidentes com base apenas na saída da IA; validar tecnicamente todas as afirmações para mitigar **alucinações**.
  - **Higiene de Dados em Assistentes de IA:** Restringir o envio de credenciais, chaves de API, dados pessoais (PII) ou logs confidenciais não anonimizados para serviços de LLM externos.
- **Detecção:**
  - **Monitoramento de Infraestrutura e Comportamento:** Rastrear registros de domínios similares (*lookalike/typosquatting*) e anomalias no tráfego de e-mail (picos de envio, novos remetentes e links suspeitos) em vez de depender apenas de assinaturas textuais fixas.
  - **Triagem Assistida no SOC:** Usar assistentes como o AIDE para acelerar a extração de IOCs, leitura inicial de e-mails suspeitos e priorização de alertas, mantendo revisão final do analista.

---

## 5. Lições Aprendidas e Notas Pessoais

### Como os LLMs Geram Texto

Modelos de linguagem grandes são treinados em bilhões de frases para aprender padrões estatísticos da linguagem: quais palavras tendem a seguir outras, como soa um e-mail profissional de RH ou como uma empresa redige comunicados internos.

### Previsão do Próximo Token (*Next-Token Prediction*)

- Um **token** corresponde aproximadamente a uma palavra (embora palavras curtas comuns possam compartilhar um token e palavras mais longas possam ser divididas em dois ou três).
- O funcionamento é sequencial (*one token at a time*): o modelo lê todo o contexto até aquele momento, calcula e escolhe o próximo token mais provável, adiciona esse token à mensagem, relê tudo novamente e repete o ciclo até concluir o texto.

### A Arquitetura Transformer

Diferente de modelos antigos que processavam o texto apenas palavra por palavra da esquerda para a direita, a arquitetura **Transformer** analisa toda a entrada simultaneamente, relacionando cada palavra com todas as outras ao mesmo tempo. É isso que permite manter um e-mail de *phishing* coerente do início ao fim, preservando consistentemente o nome, o papel e o gerente de cada vítima.

### Alucinações (*Hallucinations*)

Como o LLM prevê **texto provável** em vez de consultar uma base factual verificada, ele pode gerar informações falsas com tom totalmente convincente — um telefone inexistente, uma política inventada ou uma estatística fabricada. Esse comportamento se chama **alucinação**: não é um simples bug pontual, mas uma consequência estrutural de como o modelo funciona. **Fluência e confiança não significam precisão.**

### AIDE e LLMs na Análise de E-mail

O **AIDE (*AI Investigation and Detection Engine*)** é a assistente de IA integrada ao SOC de Wareville, voltada para apoiar a análise de ameaças, investigação de incidentes e identificação de vulnerabilidades. Em equipes de segurança maduras, LLMs são usados para apoiar pesquisas e automatizar tarefas rotineiras — sendo a triagem inicial de e-mails suspeitos uma das aplicações mais diretas e práticas.

---

### Anexos / Capturas de Tela (Opcional)
