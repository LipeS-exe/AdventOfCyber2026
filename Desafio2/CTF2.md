
# Advent of Cyber 2026 — Dia 11: Key Under The Mat

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 11/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Windows / Blue Team / Forensics
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

Painel Soc estava piscando sem parar desde o amanhecer, varios alertas chegaram durante a noite, mas algo fez McSkidy ficar perplexa, acesso não autorizado confirmado no SleighTrack, o sistema de rastreamento de presentes , alguém tinha violado as contas do  elfos em três regiões...após uma breve pesquisa a verdade veio atona, varias senhas fracas como: snowflake123 , santa e wareville1

- **Alvo / Sistema:** Estação Windows — Wareville SOC (Lab TryHackMe)
- **Principais Ferramentas:** `Local Users and Groups (lusrmgr.msc)`, `Event Viewer (eventvwr.msc)`
- **Conceitos-Chave:** `Sistemas Operacionais`, `Contas de Usuário e Grupos`, `Privilégios Administrativos`, `Event IDs 4624 e 4720`

---

## 2. Investigação e Análise de Evidências

### 3. Perguntas e Bandeiras (Flags)


**Tarefa 1 — What Makes a Password Weak**

- **Resposta1 :** `Credential Stuffing`
- **Resposta 2: Keyboard walk pattern**


**Tarefa 2 —  A Password Nobody Can Guess**

- **Resposta 1:** `Length`


**Tarefa 3 — Managing and Protecting Passwords**

1. **Resposta 1:** `Master Password`

   **Tarefa 4 — PassSEC**

**Ativade 1 - The Break-In:** `THM{Ch3ckl1st_B34ts_H4ck3rs}`

**Ativade 2- The Stalker's Notebook:** `THM{Y0ur_P0st5_4r3_Clu35}`

**Ativade 3 - The Spare Key:** `THM{MFA_St0ps_Br34ch3s}`



---

## 4. Mitigação e Contramedidas (Visão Defensiva)

---

## 5. Lições Aprendidas e Notas Pessoais

- Senhas francas = qualquer invasor não tenham dificuldade de adivinhar, quebrar ou encontrar com o mínimo ed esforço, exemplo 'Senha123' ou nome de um animal de estimação 'Caramelo0157', ela é porque um invasor/atacante que fizer um pesquisa sobre seu alvo vai ter informações pessoais e ou frase como iloveyou, frase comum, aparece no top 20 senhas vazadas todos os anos.
- Senhas Fortes =
  - min. 16 characters(Quanto maior...melhor!)
  - complexidade(A-Z@%#@$), mistura de characters
  - Única senha, não tenham um chave "Mestra" que abre tudo, tente utilizar um senha para cada aplicação
  - Dica para guarda senha utilize BitWarden
- Gerenciador de Senhas = Local onde vc salva suas senhas que possui a funcionalide de preenchimento automatico, eles possuir um senha mestra que serve para acessa todas a senhas
- Autenticação Multi-Fator(MFA): Além de utilização da senha(Algo que você sabe), vai pedir um segunda identificação que po ser,  Telefone ou um Aplicativo autenticador(Algo que você tem) e também pode ser uma impressão digital ou rosto(Algo que você é )



- | Tipos de ataques    | Como Funciona                                                                | O que ele explora                                                      |
  | ------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
  | Brute Force         | Tenta todas as combinações de personagens possíveis de forma sistemática | Senhas curtas com variedade de caracteres limitadas                    |
  | Dictionary Attack   | Testa uma lista pré-construída de palavras, frases e senhas vazadas comuns | Palavras de dicionário, substituições comuns, padrões previsíveis |
  | Credential Stuffing | Reutiliza pares de nomes de usuários/ senha roubados em vários serviços   | Reutilização de senhas entre contas                                  |

---

### Anexos / Capturas de Tela
