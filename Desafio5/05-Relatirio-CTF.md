# Advent of Cyber 2026 — Dia 15: Open House

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 14/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** OSINT
> **Nível:** Fácil
> **Tempo Estimado:** 60 min

---

## 1. Resumo Executivo



*Algo sobre isso phishing O e-mail tem incomodado McSkidy durante toda a manhã. Não foi um golpe genérico. Cada pessoa em Wareville tem um, e cada um era diferente. A padeira mencionou a sua padaria pelo nome. O mestre do porto sabia qual barco ele possuía. Toda a cidade clicou porque cada e-mail lido como se tivesse sido escrito por alguém que realmente os conhecia.*

*Ninguém invadiu nada para aprender tudo isso, e McSkidy tem certeza de que os bandidos nunca tiveram que fazer isso. Ela acha que a cidade simplesmente entregou, uma página e um post de cada vez, e ninguém notou. Há uma maneira de descobrir, então ela abre um navegador e começa a olhar para Wareville da maneira que um atacante faria.*

## Objetivos de Aprendizagem

* Entenda o que OSINT é e por que os atacantes começam por aí
* Encontrar páginas um site não pretendia que você visitasse
* Leia os detalhes ocultos armazenados dentro de um arquivo
* Siga um nome de usuário para a pessoa por trás dele

- **Alvo / Sistema:** Servidor de testes legado — Centro de Dados de Wareville (`User: Mcskidy` | `Senha: gh05t3d@ut`)
- **Principais Ferramentas / Técnicas:** Navegação via CLI Linux, auditoria básica de sistema/serviços e análise de script Shell (`.sh`)
- **Conceitos-Chave:** `Linux`, `Terminal / CLI`, `Inventário de Ativos`, `Gerenciamento de Serviços`, `Shell Script (.sh)`

---

## 2. Investigação e Análise de Evidências

### Acesso e Triagem Inicial do Sistema

- **Autenticação Legada:** Acesso realizado diretamente via terminal utilizando a conta antiga `Mcskidy`, confirmando que a máquina permanecia ativa e acessível sem revisão recente.
- **Identificação do Ambiente:** Validação do usuário ativo na sessão (`whoami`), tempo contínuo de atividade desde a última inicialização (`uptime -p`) e versão/distribuição do sistema operacional (`lsb_release -a`).

### Levantamento de Recursos e Serviços

- **Capacidade e Armazenamento:** Verificação do consumo de memória RAM (`free -h`) e espaço em disco (`df -h`) para registro no inventário do SOC.
- **Serviços Ativos:** Inspeção dos daemons e serviços em execução (`systemctl status`) para identificar processos rodando em segundo plano no servidor legado.

### Exploração de Diretórios e Análise de Script (`.sh`)

- Navegação pela estrutura de pastas a partir do diretório pessoal (`/home`) utilizando `pwd`, `ls` e `cd`.
- Leitura de arquivos de texto e inspeção de um script Shell (`.sh`) com `cat` e `less`, revelando a mensagem e a flag deixadas na máquina.

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — Old Ghost**
   - **Flag Final:** `THM{m3rry_chr1stm4s_mcsk1dy}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

## 5. Lições Aprendidas e Notas Pessoais

`OSINT`significa Inteligência de Código Aberto. "Open source" aqui não tem nada a ver com software; significa apenas que a informação está em aberto e livre para qualquer pessoa acessar. Ler o perfil público de alguém é OSINT. Procurar a página da equipe de uma empresa é OSINT. Sem hacking, sem senhas, sem leis quebradas. Isso é exatamente o que o torna tão útil para os atacantes, e tão difícil de detectar: o alvo nunca sabe que você estava olhando.


---

### Anexos / Capturas de Tela (Opcional)

- `![Evidência da análise no terminal Linux](./prints/dia14_evidencia1.png)`
