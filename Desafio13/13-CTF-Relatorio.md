# 🎄 Advent of Cyber 2026 — Dia 13: Neighbourhood Watch

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 16/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** SOC / Blue Team
> **Nível:** Fácil
> **Tempo Estimado:** 35 min

---

## 1. Resumo Executivo

![Banner de tarefa para o dia 13](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/5e8dd9a4a45e18443162feab-1795529941758.png)

As luzes piscam uma, duas vezes, e então Wareville desaparece na escuridão.

O **Centro de Operações de Segurança (SOC)** de McSkidy volta a ficar online com o gerador de backup. Nos monitores, o banco, o hospital e a escola pararam de reportar, enquanto o Centro de Treinamento da Rede Elétrica (*Grid Training Center*) exibe um único alerta.

Sem condições de visitar cada computador da cidade pessoalmente — e sem precisar fazer isso —, McSkidy recorre ao fato de que cada dispositivo, aplicativo e ferramenta de segurança registra suas próprias ações. O SOC centraliza esses registros em um único lugar (**SIEM**), permitindo que um analista monitore toda a infraestrutura a partir de uma única estação de trabalho.

![Diagrama mostrando fluxo da esquerda para a direita: um laptop da escola é a origem que iniciou a conexão, o firewall no meio verificou as regras e permitiu, e o site da escola à direita é o destino atingido.](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/5e8dd9a4a45e18443162feab-1795808457612.png)

### Objetivos de Aprendizagem

- Explicar o papel de um **Centro de Operações de Segurança (SOC)**.
- Descrever como um **SIEM (*Security Information and Event Management*)** coleta logs da rede e os transforma em alertas.
- Diferenciar fontes de log de **host** e de **rede**.
- Distinguir **evento**, **log**, **alerta** e **incidente**.
- Identificar origem (*source*) e destino (*destination*) em um registro de rede simples.
- Avaliar um alerta considerando o contexto de apoio antes de concluir o veredicto.
- Decidir quando atividades suspeitas devem ser escaladas e redigir uma passagem de caso (*hand-off*) clara.
- **Alvo / Sistema:** Infraestrutura monitorada pelo SOC de Wareville (logs de rede, hosts e painel SIEM)
- **Principais Ferramentas / Técnicas:** Análise de logs em SIEM, correlação de fontes de host e rede, avaliação contextual de alertas e escalonamento (*hand-off*)
- **Conceitos-Chave:** `SOC`, `SIEM`, `Logs de Host vs. Rede`, `Detection Rules`, `Evento vs. Log vs. Alerta vs. Incidente`, `Triagem`, `Hand-off`

---

## 2. Investigação e Análise de Evidências

### Análise de Conexão e Fluxo de Rede

- Na análise do fluxo inicial de rede, identificou-se **`SCHOOL-LAPTOP-03`** como a **origem** (*source*) da conexão e **`school.wareville.local`** como o **destino** (*destination*), com a comunicação avaliada e permitida pelo firewall.

### Funcionamento do SIEM e Avaliação de Alertas

- O **SIEM** centraliza os registros coletados de fontes de **host** (como `SCHOOL-LAPTOP-03` e `BANK-SERVER-01`) e de **rede** (como `TOWN-DNS-01`), aplicando **regras de detecção (*detection rules*)** para gerar alertas a partir de eventos suspeitos.
- Durante a triagem de um alerta, a avaliação do contexto mostrou que nem todo alerta representa um ataque confirmado — por exemplo, atividades alinhadas a uma **manutenção programada (*scheduled maintenance*)** devem ser descartadas como incidente real.

### Investigação do Apagão e Escalonamento (*Hand-off*)

- Na investigação do incidente do apagão em Wareville, o endereço IP **`10.10.24.19`** foi identificado como ponto central de atenção nos registros analisados.
- Como os indícios levantados ainda exigiam validação adicional antes de uma conclusão definitiva, o registro foi tratado como uma **pista (`Lead`)**, não um veredicto — reforçando o princípio de evidências antes de afirmações (**`THM{EV1DENCE_B4_CL41MS}`**).

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — The Town Goes Dark**

   - **Pergunta 1:** `SCHOOL-LAPTOP-03`
   - **Pergunta 2:** `school.wareville.local`
2. **Tarefa 2 — How a SIEM Works**

   - **Pergunta 1:** `SIEM`
   - **Pergunta 2:** `host`
   - **Pergunta 3:** `detection rules`
   - **Pergunta 4:** `log`
3. **Tarefa 3 — From Events to Alerts**

   - **Pergunta 1:** `event`
   - **Pergunta 2:** `scheduled maintenance`
   - **Pergunta 3:** `no`
4. **Tarefa 4 — Investigating the Blackout**

   - **Pergunta 1:** `10.10.24.19`
   - **Pergunta 2:** `one`
5. **Tarefa 5 — From Lead to Hand-off**

   - **Pergunta 1:** `Lead`
   - **Pergunta 2:** `No`
   - **Pergunta 3 (Flag Final):** `THM{EV1DENCE_B4_CL41MS}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Centralização e Redundância de Logs:** Garantir que todos os ativos críticos (bancos, hospitais, escolas e rede elétrica) enviem logs continuamente para o SIEM, com energia de backup e retenção segura para evitar pontos cegos durante falhas ou apagões.
  - **Regras de Detecção Contextualizadas:** Calibrar *detection rules* e registrar janelas de **manutenção programada** (*scheduled maintenance*) para reduzir falsos positivos e focar a atenção da equipe no que realmente exige investigação.
  - **Padronização de Passagem de Caso (*Hand-off*):** Exigir documentação objetiva ao escalar uma pista (`Lead`), separando fatos confirmados por logs de hipóteses ainda não verificadas.
- **Detecção:**
  - **Correlação entre Host e Rede:** Combinar registros de dispositivos finais (autenticações, processos e acesso a arquivos) com telemetria de rede (DNS, firewall e proxy) para reconstruir a linha do tempo completa de uma atividade suspeita.
  - **Alertas de Perda de Telemetria:** Configurar alertas específicos para quando hosts ou setores críticos pararem de enviar logs repentinamente (*heartbeat* ausente).

---

## 5. Lições Aprendidas e Notas Pessoais

### Hierarquia da Investigação no SOC

| Conceito                           | Definição                                                                                    | Exemplo Prático                                                                          |
| :--------------------------------- | :--------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- |
| **Evento (*Event*)**       | Uma única ocorrência em um dispositivo ou rede.                                              | Um login, um arquivo aberto ou uma conexão iniciada.                                     |
| **Log**                      | Um registro armazenado de um ou mais eventos.                                                  | A linha salva pelo firewall ou pelo servidor DNS.                                         |
| **Alerta (*Alert*)**       | Aviso gerado pelo SIEM quando uma *detection rule* detecta algo que merece atenção humana. | Pode vir de um único evento ou de vários; **é uma pergunta, não um veredicto**. |
| **Incidente (*Incident*)** | Um problema de segurança **confirmado** após análise e evidências.                   | Acesso indevido ou impacto real validado pelos logs.                                      |

### Fontes de Log: Host vs. Rede

Um bom SOC monitora dois grandes grupos de fontes:

- **Fontes de Host (*Host sources*):** Os próprios dispositivos — laptops, estações de trabalho e servidores. Exemplos: `SCHOOL-LAPTOP-03` registrando um login ou `BANK-SERVER-01` registrando acesso a um arquivo.
- **Fontes de Rede (*Network sources*):** Equipamentos posicionados entre os dispositivos que observam o tráfego em trânsito — firewalls, proxies e servidores DNS. Exemplo: `TOWN-DNS-01` registrando quais domínios foram consultados.

### Regra de Ouro da Triagem

Nunca tratar um alerta isolado como prova definitiva. Avalie o contexto (como janelas de manutenção programada), diferencie pistas (**`Lead`**) de incidentes confirmados e baseie qualquer escalonamento ou relatório em **evidências verificáveis** (`EV1DENCE_B4_CL41MS`).

---

### Anexos / Capturas de Tela (Opcional)

- `![Painel do SIEM e análise de logs do apagão](./prints/neighbourhood_watch_evidencia1.png)`
