
# Advent of Cyber 2026 — Dia 12: Last Cookie Standing

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 16/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Web / Red Team
> **Nível:** Fácil
> **Tempo Estimado:** 60 min

---

## 1. Resumo Executivo

![Banner de tarefa para o dia 12](https://cdn-images.tryhackme.com/user-uploads/5f5ed9259575d24307292950/room-content/5f5ed9259575d24307292950-1795180588932.png)

A temporada de Natal de McSkidy não está indo como planejado. Em vez de luzes, música e movimentação festiva, as ruas de Wareville seguem silenciosas enquanto o tráfego web suspeito continua aparecendo nos monitores do SOC Hall.

No início, os alertas pareciam aleatórios: páginas ocultas, controles de acesso quebrados, tentativas de login suspeitas e requisições incomuns. Porém, um padrão claro começa a surgir: os **GET Bandits** estão testando sistematicamente as aplicações web de Wareville endpoint por endpoint. O objetivo agora é investigar uma vulnerabilidade de **condição de corrida (*Race Condition*)** capaz de emitir tokens indevidos quando requisições simultâneas atingem o mesmo endpoint.

### Objetivos de Aprendizagem

- Explicar como as **condições de corrida (*Race Conditions*)** ocorrem quando solicitações simultâneas acessam e modificam o mesmo estado no back-end.
- Identificar a solicitação web sensível responsável pela emissão de um token de investigação.
- Utilizar um script em **Python** para enviar solicitações simultâneas a um endpoint e confirmar o comportamento vulnerável.
- **Alvo / Sistema:** Aplicação Web de Wareville — endpoint de emissão de token (Lab TryHackMe)
- **Principais Ferramentas / Técnicas:** Navegador Web / DevTools, script Python com requisições simultâneas (`POST`), análise de concorrência
- **Conceitos-Chave:** `Race Conditions`, `TOCTOU (Time-of-Check to Time-of-Use)`, `Requisições Simultâneas`, `Método POST`, `Concorrência`, `Emissão de Token`

---

## 2. Investigação e Análise de Evidências

### Identificação do Endpoint Sensível

- Durante a inspeção do fluxo da aplicação, identificou-se a requisição responsável pela emissão do token de investigação, disparada via método HTTP **`POST`**.
- Pela regra de negócio esperada, cada solicitação deveria resultar na emissão de apenas **um (`one`)** token válido antes de atualizar o estado no servidor.

### Exploração com Requisições Simultâneas (Python)

- Utilizando um script em **Python** para disparar múltiplas requisições `POST` ao mesmo tempo (*timing* sincronizado), foi possível atingir o intervalo crítico entre a verificação de disponibilidade e a gravação do estado no back-end.
- Como o servidor não aplicava bloqueio ou controle atômico nessa operação, duas ou mais requisições simultâneas passaram na verificação inicial antes que o estado fosse atualizado, confirmando a falha (**Race Condition**) e revelando a flag **`THM{one_token_too_many}`**.

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — Race Conditions**
   - **Pergunta 1:** `Race Conditions`
   - **Pergunta 2:** `Timing`
   - **Pergunta 3:** `one`
   - **Pergunta 4:** `POST`
   - **Pergunta 5:** `Nay`
   - **Pergunta 6 (Flag Final):** `THM{one_token_too_many}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Operações Atômicas e Bloqueios no Banco de Dados:** Executar a verificação e a atualização de estado em uma única transação atômica com *locking* adequado (ex.: `SELECT ... FOR UPDATE`, `UPDATE ... WHERE usado = false` verificando linhas afetadas ou *optimistic locking* com coluna de versão/concorrência).
  - **Restrições de Unicidade (*Unique Constraints*):** Impor chaves únicas no banco de dados para impedir que mais de um token ou registro seja emitido para a mesma sessão, usuário ou solicitação.
  - **Chaves de Idempotência (*Idempotency Keys*):** Exigir um identificador único por ação sensível (`POST`), garantindo que requisições repetidas ou simultâneas retornem o mesmo resultado sem duplicar efeitos colaterais.
  - **Mutex / Lock Distribuído:** Em aplicações distribuídas ou com múltiplos workers, utilizar travas sincronizadas (como locks no Redis) ao redor de seções críticas.
- **Detecção:**
  - **Alertas de Anomalia de Concorrência:** Monitorar logs da aplicação e do banco em busca de múltiplas requisições `POST` idênticas originadas do mesmo usuário/IP em intervalos de milissegundos.
  - **Auditoria de Estado:** Criar regras para sinalizar inconsistências, como mais de um token ativo ou resgate duplicado vinculado ao mesmo identificador.

---

## 5. Lições Aprendidas e Notas Pessoais

### O que é uma Condição de Corrida (*Race Condition*)?

Com base no exemplo do Dia 12, imagine que um único cookie foi assado, mas duas pessoas tentam pegá-lo ao mesmo tempo. Se fosse um doce comum, bastaria dividir — mas no contexto web, um cookie ou token carrega credenciais e privilégios de acesso, então **duplicar ou compartilhar essa emissão quebra a segurança**.

Uma **Race Condition** acontece quando o back-end recebe duas ou mais requisições **simultâneas** e executa a lógica em duas etapas separadas (conhecido como **TOCTOU** — *Time-of-Check to Time-of-Use*):

1. **Verificação (*Check*):** A requisição A pergunta *"ainda posso emitir o token?"* → o servidor responde **sim**. Antes que A termine de salvar, a requisição B faz a mesma pergunta → como o estado ainda não foi atualizado, o servidor também responde **sim**.
2. **Uso (*Use*):** Ambas as requisições concluem a ação e recebem respostas válidas, violando o limite de **um (`one`)** token.

O fator decisivo nesse tipo de ataque é o **tempo (`Timing`)**: basta alinhar os envios `POST` na mesma janela de milissegundos para explorar a brecha.

---
