
# 🎄 Advent of Cyber 2026 — Dia 14: /home Alone

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 14/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Linux / Infraestrutura
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

Com Wareville vazia, McSkidy aproveita o tempo livre para executar uma das tarefas mais essenciais — e menos glamourosas — da segurança cibernética: o **inventário de ativos**. Atuando como a única linha de defesa do SOC, ela precisa mapear tudo o que está ligado no Centro de Dados da cidade.

Durante a catalogação, ela encontra uma máquina de testes antiga e empoeirada que não era acessada há muito tempo, mas que permanece ligada na rede e ainda aceita suas credenciais legadas. O objetivo do desafio é explorar esse ambiente Linux via terminal, inspecionar o estado do sistema e analisar scripts locais para identificar o que ficou armazenado ali.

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

- **Prevenção / Correção:**
  - **Gestão e Descomissionamento de Ativos Legados:** Manter um inventário atualizado (CMDB) e desligar ou isolar em VLAN restrita servidores de teste antigos que não têm mais função operacional (*Shadow IT* / servidores esquecidos).
  - **Rotação e Revogação de Credenciais:** Auditar periodicamente contas locais e revogar ou rotacionar senhas antigas que permanecem válidas por longos períodos sem uso.
  - **Proteção de Arquivos e Scripts Sensíveis:** Evitar armazenar credenciais, tokens ou informações sensíveis em texto claro dentro de scripts `.sh` ou diretórios `/home`, aplicando permissões restritivas (`chmod 700` / `600`).
- **Detecção:**
  - **Varredura Contínua de Rede:** Executar descoberta periódica de hosts e portas ativas na infraestrutura para detectar máquinas não catalogadas ligadas no Data Center.
  - **Monitoramento de Logs de Autenticação (`/var/log/auth.log` ou `journalctl`):** Configurar alertas no SIEM para logons realizados em servidores legados ou contas inativas há muito tempo.

---

## 5. Lições Aprendidas e Notas Pessoais

### Comandos Essenciais de Linux (CLI)

| Comando                  | Função                                                | Observações Práticas                                                                                                                       |
| :----------------------- | :------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| `pwd`                  | Exibe o diretório atual (*Print Working Directory*). | Mostra o caminho absoluto de onde você está no sistema de arquivos.                                                                         |
| `ls`                   | Lista arquivos e diretórios na pasta atual.            | Use `ls -la` para ver arquivos ocultos (iniciados por `.`) e permissões.                                                                 |
| `cd <dir>` / `cd ..` | Alterna de diretório / volta um nível acima.          | `cd ~` ou apenas `cd` retorna direto para o seu `/home`.                                                                                |
| `whoami`               | Exibe o **usuário** atual da sessão.            | Para ver o nome da máquina (*host*), o comando é `hostname`.                                                                            |
| `uptime -p`            | Mostra há quanto tempo o sistema está ligado.         | A flag `-p` (*pretty*) exibe o tempo em formato legível.                                                                                 |
| `lsb_release -a`       | Exibe detalhes da distribuição Linux instalada.       | A flag `-a` mostra todas as informações disponíveis (versão, codinome, ID).                                                             |
| `free -h`              | Exibe o uso de memória RAM e Swap.                     | A flag `-h` (*human-readable*) converte bytes para MB/GB.                                                                                 |
| `df -h`                | Exibe o espaço livre e usado nos discos/partições.   | Também utiliza `-h` para facilitar a leitura humana.                                                                                       |
| `systemctl status`     | Lista e verifica o estado dos serviços do sistema.     | Pode ser seguido pelo nome de um serviço específico (ex.: `systemctl status ssh`).                                                        |
| `cat <arquivo>`        | Imprime todo o conteúdo do arquivo direto no terminal. | Ideal para arquivos curtos e scripts pequenos.                                                                                                |
| `less <arquivo>`       | Abre o arquivo em modo de leitura paginada.             | Ideal para arquivos grandes; permite navegar com as setas, buscar texto com `/` e sair com `q` (não altera o arquivo, apenas visualiza). |
| `\|` (*Pipe*)         | Conecta a saída de um comando à entrada de outro.     | Exemplo: `systemctl status \| less` para paginar uma saída longa.                                                                           |

---

### Anexos / Capturas de Tela (Opcional)

- `![Evidência da análise no terminal Linux](./prints/dia14_evidencia1.png)`
