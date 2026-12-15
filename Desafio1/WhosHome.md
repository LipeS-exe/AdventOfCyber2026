# Advent of Cyber 2026 — Dia 10: Who's Home?

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 10/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Windows / Blue Team / Forensics
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

Após recuperar o acesso ao SOC (Centro de Operações de Segurança) de Wareville, McSkidy percebe que a cidade foi esvaziada, mas os sistemas continuam registrando atividade. O objetivo deste desafio é auditar o sistema operacional Windows para identificar quem permaneceu ativo ou criou acessos indevidos durante a ausência da equipe, analisando contas locais, permissões de grupos e registros de autenticação.

- **Alvo / Sistema:** Estação Windows — Wareville SOC (Lab TryHackMe)
- **Principais Ferramentas:** `Local Users and Groups (lusrmgr.msc)`, `Event Viewer (eventvwr.msc)`
- **Conceitos-Chave:** `Sistemas Operacionais`, `Contas de Usuário e Grupos`, `Privilégios Administrativos`, `Event IDs 4624 e 4720`

---

## 2. Investigação e Análise de Evidências

### Linha do Tempo e Janela de Anomalia

- **30/11 às 18:00:** Esvaziamento oficial de Wareville (nenhum colaborador deveria realizar login interativo após esse horário).
- **01/12 às 02:00:** Horário programado para a rotina automatizada de backup (`svc_backup`).
- **01/12 às 08:00:** Retorno e login legítimo de `McSkidy_Admin` no SOC.
- **Conclusão temporal:** Qualquer criação de conta ou logon registrado entre **30/11 (18:00)** e **01/12 (08:00)** fora da execução automática do backup indica atividade não autorizada.

### Triagem de Contas e Suspeitos

Ao inspecionar as contas locais e os eventos recentes do sistema, identificou-se que as **três últimas contas criadas** foram `buzz`, `holly` e `betti_user`:

| Conta                       | Perfil / Contexto                         | Avaliação na Investigação                                                                                                             |
| :-------------------------- | :---------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **`McSkidy_Admin`** | Administradora do SOC                     | Legítima — acesso esperado a partir das 08:00 de 01/12.                                                                                 |
| **`svc_backup`**    | Conta de serviço                         | Legítima — utilizada para rotinas automáticas de backup às 02:00.                                                                     |
| **`buzz`**          | Novo estagiário                          | Conta recente, mas dentro do contexto esperado de integração.                                                                           |
| **`holly`**         | Colaboradora em viagem (retorno em 02/01) | Conta recente; deve permanecer desativada durante o período de ausência.                                                                |
| **`betti_user`**    | **Principal suspeita**              | Conta recente com atividade/logons na janela crítica em que apenas backups automáticos deveriam ocorrer, confirmando o acesso indevido. |

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — Setting the Scene**

   - **Resposta:** `operating_system`
2. **Tarefa 2 — Keys to the Workshop**

   - **Pergunta 1:** `Administrators`
   - **Pergunta 2:** `Event_Viewer`
   - **Pergunta 3:** `4624`
3. **Tarefa 3 — Investigação (Who's Home?)**

   - **Pergunta 1:** `Vihari`
   - **Pergunta 2:** `buzz`
   - **Flag Final:** `THM{b3tt1_d4ngs_l0ck3d_Out}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Princípio do Menor Privilégio (PoLP):** Restringir o grupo `Administrators` apenas às contas estritamente necessárias, mantendo usuários comuns no grupo padrão `Users`.
  - **Gestão do Ciclo de Vida de Contas:** Desativar imediatamente contas não autorizadas (`betti_user`) e contas de colaboradores ausentes (`holly`) via *Local Users and Groups* antes de excluí-las, preservando o SID para auditoria forense.
  - **Proteção de Contas de Serviço:** Bloquear logon interativo local e remoto para contas de automação (`svc_backup`) por meio de políticas locais (*Deny log on locally*).
- **Detecção:**
  - Configurar alertas no SIEM e monitorar os logs de **Segurança** no *Event Viewer* para criação de contas (**Event ID 4720**) e alteração de membros em grupos privilegiados (**Event ID 4732**).
  - Auditar eventos de logon bem-sucedido (**Event ID 4624**) ocorridos fora do horário comercial ou durante períodos de recesso.

---

## 5. Lições Aprendidas e Notas Pessoais

- **Segregação de Privilégios no Windows:**
  - **`Users`:** Permissões padrão; permite executar softwares e gerenciar apenas os próprios arquivos.
  - **`Administrators`:** Controle total do sistema ("chave mestra"); permite instalar programas, alterar configurações globais e criar, modificar ou **desativar** outras contas.
- **Ferramentas Nativas de Auditoria e Gestão:**
  - **Local Users and Groups (`lusrmgr.msc`):** Gerencia contas e grupos locais da máquina.
    - *Aba Geral:* Exibe detalhes da conta e a opção **Conta desativada**, que bloqueia o acesso imediatamente sem apagar o histórico ou o identificador (SID) do usuário.
    - *Aba Membro de:* Mostra a quais grupos a conta pertence, permitindo verificar rapidamente se possui privilégios administrativos.
  - **Visualizador de Eventos (`Event Viewer`):** Funciona como o diário de auditoria do Windows, registrando ações críticas por meio de identificadores numéricos (*Event IDs*):
    - **`4720`:** Uma nova conta de usuário foi criada.
    - **`4624`:** Uma conta realizou logon com sucesso.

---

### Anexos / Capturas de Tela 

![1797023493866](image/WhosHome/1797023493866.png)

![1797023476665](image/WhosHome/1797023476665.png)
