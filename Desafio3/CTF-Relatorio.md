# Advent of Cyber 2026 — Dia 3: Gone Phishing

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 12/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Phishing / Engenharia Social / Blue Team
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

McSkidy dirige o Centro de Operações de Segurança (SOC) da **TBFC**, sediada em `wareville.thm`. Normalmente ela atua como a única linha de defesa cibernética da cidade, mas desta vez está completamente sozinha: todos os monitores do SOC dispararam alertas de tráfego malicioso simultaneamente e não restou ninguém na cidade para ajudar.

O motivo estava nas caixas de entrada de todos os moradores no dia anterior: um e-mail personalizado, aparentemente enviado pelo empregador, oferecendo uma folga remunerada durante todo o mês de dezembro. Todos os residentes — de caixas de banco e equipes hospitalares até a polícia local — acreditaram na mensagem, fizeram as malas e deixaram Wareville. Todos, exceto McSkidy.

- **Alvo / Sistema:** Infraestrutura de E-mail e SOC da TBFC (`wareville.thm`)
- **Principais Ferramentas / Técnicas:** Inspeção de Remetente e Links (`Hover`), Análise de Domínios (`Lookalike Domains`), Verificação em Segundo Canal (*Out-of-Band*)
- **Conceitos-Chave:** `Phishing`, `Engenharia Social`, `Gatilhos Psicológicos`, `Typosquatting`, `Second Channel`

---

## 2. Investigação e Análise de Evidências

### Vetor de Ataque e Cenário

- **Campanha de Spear Phishing em Massa:** Os atacantes enviaram e-mails personalizados para cada habitante de Wareville simulando um comunicado oficial do empregador.
- **Impacto Operacional:** Sem explorar nenhuma falha técnica em firewalls ou servidores, o ataque esvaziou serviços essenciais da cidade (saúde, finanças e segurança pública), neutralizando a resposta humana enquanto o tráfego malicioso atingia os sistemas da TBFC.

### Indicadores e Bandeiras Vermelhas (*Red Flags*) Identificados

1. **Gatilhos de Engenharia Social:**
   - **Autoridade:** O e-mail fingia vir diretamente do empregador do destinatário.
   - **Oferta Irrecusável:** Promessa de férias totalmente pagas durante todo o mês de dezembro.
   - **Urgência:** Pressão psicológica para agir imediatamente antes de perder o benefício.
2. **Análise Técnica do E-mail:**
   - **Nome de exibição vs. remetente real:** Uso de *Display Name* legítimo para mascarar o endereço de origem real.
   - **Domínios sósias (*Lookalike Domains*):** Registro de domínios visualmente parecidos com `wareville.thm` (alterando caracteres, letras maiúsculas/minúsculas ou adicionando termos).
   - **Links mascarados:** Botões e textos âncora que apontavam para URLs maliciosas ao passar o cursor (*Hover*).

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — Why Phishing Works**

   - **Pergunta 1:** `Social Engineering`
   - **Pergunta 2:** `Urgency`
   - **Pergunta 3:** `people`
2. **Tarefa 2 — Reading the Red Flags**

   - **Pergunta 1:** `Hover`
   - **Pergunta 2:** `Lookalike domains`
   - **Pergunta 3:** `second channel`
3. **Tarefa 3 — The Verdict**

   - **Flag Final:** `THM{wareville_mcskidy_last_line_of_defense}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Autenticação de E-mail (SPF, DKIM e DMARC):** Configurar registros DNS com política restritiva (`p=reject`) para impedir a falsificação (*spoofing*) do domínio `wareville.thm`.
  - **Sinalização de E-mails Externos e Filtros Anti-Phishing:** Adicionar banners de aviso automático em mensagens originadas fora da organização e bloquear domínios recém-registrados ou parecidos com o institucional.
  - **MFA Resistente a Phishing (FIDO2 / Passkeys):** Impede que credenciais digitadas em páginas clonadas sejam reutilizadas pelo invasor.
  - **Verificação em Segundo Canal (*Out-of-Band*):** Estabelecer política interna exigindo confirmação por telefone, chat corporativo ou portal oficial antes de executar ações críticas, alterar senhas ou aprovar pagamentos.
- **Detecção:**
  - Monitorar registros de domínios similares (*typosquatting* / *Certificate Transparency Logs*) próximos ao domínio da empresa.
  - Disponibilizar botão de reporte rápido de phishing integrado ao SOC para análise e quarentena automática nas caixas de entrada.

---

## 5. Lições Aprendidas e Notas Pessoais

### Phishing é Persuasão, Não Hacking

O phishing é um golpe entregue eletronicamente (geralmente por e-mail) que manipula uma **pessoa** para executar uma ação desejada pelo atacante — clicar em um link, digitar uma senha ou aprovar um pagamento. Ele não quebra firewalls nem decifra criptografia; explora a confiança e a pressa humana por meio da **Engenharia Social**.

### Bandeiras Vermelhas (*Red Flags*) para Identificar Phishing

- **Remetente real vs. nome de exibição:** O nome exibido é apenas um rótulo livre; o endereço de e-mail completo atrás dele é o que deve ser auditado.
- **Domínios sósias (*Lookalike Domains*):** Domínios registrados com pequenas variações gráficas (troca de letras, caracteres parecidos ou palavras extras) para passar despercebidos em uma leitura rápida.
- **Links mascarados:** O texto clicável (como *"Confirmar minhas férias"*) pode redirecionar para qualquer destino; sempre utilize o recurso de passar o cursor (**Hover**) para inspecionar a URL real antes de clicar.
- **Urgência e pressão:** Prazos curtos (*"Aja hoje ou perca o benefício"*) são projetados para induzir reação impulsiva e impedir a análise crítica.
- **Saudações genéricas:** Mensagens impessoais (*"Prezado colaborador"*) costumam indicar disparos em massa.
- **Verificação em segundo canal (*Second Channel*):** Sempre validar solicitações incomuns por outro meio de comunicação independente (telefone, aplicativo oficial ou mensagem direta interna), nunca respondendo ao próprio e-mail suspeito.

### Estudos de Caso Reais (Por que o Phishing Funciona)

- **Golpe contra Google e Facebook (2013–2015):** Um atacante na Lituânia registrou uma empresa na Letônia com o mesmo nome da *Quanta Computer* (fornecedora real de hardware das duas empresas) e enviou faturas por e-mail acompanhadas de contratos e selos forjados. Como eram cobranças esperadas de um fornecedor conhecido, as equipes financeiras transferiram mais de **US$ 120 milhões** sem violação técnica de sistemas.
- **Campanha Presidencial dos EUA (Março de 2016):** Um assessor sênior recebeu um falso alerta de segurança do Google pedindo troca imediata de senha. A equipe encaminhou o e-mail internamente para o *help desk*, que respondeu que o e-mail era *"legítimo"* (quando pretendia digitar *"ilegítimo"*). Com base nessa resposta, a senha foi inserida em uma página clonada, expondo toda a caixa de entrada do Gmail.

### Salas Recomendadas no TryHackMe

- [Phishing Basics](https://tryhackme.com/room/phishingbasics)
- [The Fundamentals of Phishing Analysis](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Emails In Action](https://tryhackme.com/room/phishingemails2rytmuv)

---

### Anexos / Capturas de Tela (Opcional)

![1797621950512](image/CTF-Relatorio/1797621950512.png)![1797621958062](image/CTF-Relatorio/1797621958062.png)

![1797622080397](image/CTF-Relatorio/1797622080397.png)![1797621977192](image/CTF-Relatorio/1797621977192.png)
