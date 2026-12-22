# Advent of Cyber 2026 — Dia 7: Home (Page) Alone

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 16/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Web
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

![Banner da tarefa Home (Page) Alone](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1795444273784.png)

Sozinha em uma Wareville vazia, McSkidy avança na investigação do golpe que esvaziou a cidade. Após analisar o e-mail de *phishing*, o foco agora é dissecar a URL suspeita contida nele (`https://tbfc-holiday-2026.thm/confirm`).

O ataque cumpriu um duplo propósito: atrair os moradores para clicar no link malicioso e deixar a infraestrutura da cidade indefesa. Embora o site fraudulento já tenha sido tirado do ar, McSkidy conseguiu salvar uma cópia local antes da desativação. Ao desmontar a estrutura da página (HTML, CSS e JavaScript) e analisar os registros de tráfego HTTP, é possível entender como a armadilha funcionava e identificar os responsáveis por trás da operação.

### Objetivos de Aprendizagem

- Compreender os blocos de construção de uma página web: **HTML**, **CSS** e **JavaScript**.
- Entender como a World Wide Web funciona nos bastidores (resolução DNS, requisições e respostas HTTP).
- Investigar a URL e os artefatos da página de *phishing* para identificar os atacantes.
- **Alvo / Sistema:** Cópia salva da página de phishing (`https://tbfc-holiday-2026.thm/confirm` / IP `10.10.87.42`)
- **Principais Ferramentas / Técnicas:** Navegador Web, DevTools (Inspeção de Código-Fonte, Estilos e Rede), Análise de Tráfego HTTP
- **Conceitos-Chave:** `Web`, `HTML`, `CSS`, `JavaScript`, `DevTools`, `DNS`, `HTTP (GET / POST / Status Codes)`

---

## 2. Investigação e Análise de Evidências

### Análise da Estrutura da Página (*Front-end*)

- **Inspeção de Código e Estilos:** Ao analisar a cópia salva da página falsa de resgate de férias, verificou-se a estrutura construída em **HTML**, estilizada com **CSS** (incluindo a cor de fundo `#fdf6e3` utilizada para simular um visual acolhedor e confiável) e comportamentos controlados via **JavaScript**.
- **Fluxo de Captura:** A página exibia um botão de ação (*"Claim My Gift"*) projetado para induzir a vítima a submeter seus dados.

### Análise de Rede e Tráfego HTTP

- **Resolução e Conexão:** O domínio falso `tbfc-holiday-2026.thm` resolvia para o endereço IP **`10.10.87.42`**.
- **Requisições e Cabeçalhos:**
  - Ao acessar a URL, o navegador enviava uma requisição **`GET`** para `/confirm` identificando-se com o cabeçalho `User-Agent: Mozilla/5.0`, recebendo o código de status **`200`** (*OK*) com o conteúdo da página.
  - Ao clicar no botão de confirmação, o navegador disparava uma requisição **`POST`** enviando os dados preenchidos pelo morador ao servidor dos atacantes.

### Atribuição de Ameaça (*Threat Actors*)

- A investigação dos artefatos do site apontou para o grupo **GET Bandits**, formado pelos invasores **Echo Green** e **Techno Red**.

![Echo Green e Techno Red, duas figuras com capuz escondidas em um beco escuro ao lado de um cofre dourado, uma delas verificando um tablet brilhante.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1795443461189.png)

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — How a Web Page Is Made**

   - **Pergunta 1:** `HTML`
   - **Pergunta 2:** `#fdf6e3`
   - **Pergunta 3:** `JavaScript`
2. **Tarefa 2 — GET Bandits and Their Site**

   - **Pergunta 1:** `10.10.87.42`
   - **Pergunta 2:** `Mozilla/5.0`
   - **Pergunta 3:** `200`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Bloqueio de IOCs (Indicadores de Comprometimento):** Adicionar o domínio malicioso (`tbfc-holiday-2026.thm`) e o endereço IP (`10.10.87.42`) nas listas de bloqueio do firewall, proxy web e resolvedor DNS corporativo (*DNS Sinkholing*).
  - **Filtragem e Proteção de Links em E-mails:** Implementar soluções de *Secure Email Gateway* com reescrita e análise dinâmica de URLs (*Time-of-Click Protection*) para bloquear redirecionamentos a páginas recém-criadas ou suspeitas.
  - **Solicitação de Takedown:** Reportar o domínio e o servidor de hospedagem aos provedores responsáveis para remoção rápida da infraestrutura fraudulenta.
- **Detecção:**
  - **Monitoramento de Logs de Proxy e DNS:** Consultar os registros de rede em busca de requisições `GET` ou `POST` destinadas a `10.10.87.42` ou `tbfc-holiday-2026.thm` para identificar quais estações acessaram o link e submeteram credenciais/dados.
  - **Alertas para Domínios Recém-Registrados (NRDs):** Configurar regras no SIEM/proxy para monitorar ou bloquear acessos a domínios criados recentemente que contenham termos institucionais (como `tbfc`).

---

## 5. Lições Aprendidas e Notas Pessoais

> **Nota Pessoal:** Como já possuía base prévia sobre desenvolvimento web por estudos autodidatas e pela faculdade, esta foi uma das salas mais tranquilas até aqui. Deixo os conceitos fundamentais documentados abaixo para servir de guia rápido a quem estiver começando na área.

### Os 3 Pilares de uma Página Web

1. **HTML (*HyperText Markup Language*):**
   Define a **estrutura** da página: títulos, blocos de texto, botões, formulários e imagens, utilizando tags como `<h1>` e `<p>` para indicar ao navegador o papel de cada elemento.
   Exemplo mínimo que pode ser salvo como `webpage.html` e aberto no navegador:
   ```html
   <!DOCTYPE html>
   <html>
     <head>
       <title>Minha Página</title>
     </head>
     <body>
       <h1>Olá, Wareville!</h1>
       <p>Esta é uma página HTML básica.</p>
     </body>
   </html>
   ```
