
# Advent of Cyber 2026 — Dia 8: Behind Every Door

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 16/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Web
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

![Banner de tarefas para o dia 8](https://cdn-images.tryhackme.com/user-uploads/62a7685ca6e7ce005d3f3afe/room-content/62a7685ca6e7ce005d3f3afe-1795411872907.svg)

McSkidy vem acompanhando o padrão de atuação do grupo **GET Bandits** há alguns dias e percebeu um elemento em comum em todos os alvos: um site. Echo e Techno não derrubam portas à força; eles exploram aplicações web até encontrar a única porta que alguém esqueceu de trancar.

O próximo alvo provável é o **The Wareville Gazette**, o jornal local da cidade. Antes que os invasores cheguem até lá, McSkidy traz você para o SOC com a missão de inspecionar o site e descobrir o que está escondido atrás da página inicial — aprendendo a técnica usada por atacantes para localizar páginas que não deveriam ficar expostas.

### Objetivos de Aprendizagem

- Explicar o que realmente é uma página ou pasta "escondida" em um servidor web.
- Compreender o conceito de força bruta de diretórios (*Directory Brute-Forcing*).
- Utilizar uma ferramenta de força bruta de diretórios para descobrir rotas ocultas em um site.
- Encontrar um arquivo de configuração exposto e utilizá-lo para fazer login em um painel de administração.
- **Alvo / Sistema:** Site do jornal local *The Wareville Gazette* (Lab TryHackMe)
- **Principais Ferramentas / Técnicas:** Terminal, ferramenta de *Directory Brute-Forcing* com *wordlist*, navegador web
- **Conceitos-Chave:** `Directory Brute-Forcing`, `Enumeração Web`, `Security by Obscurity`, `Arquivos de Configuração Expostos`, `Códigos de Status HTTP`, `Painel Administrativo`

---

## 2. Investigação e Análise de Evidências

### Enumeração de Diretórios e Rotas Ocultas

- A partir da página inicial do *The Wareville Gazette*, foi aplicada a técnica de **Directory Brute-Forcing** para testar automaticamente caminhos comuns de pastas e arquivos no servidor web.
- A varredura revelou rotas que não possuíam links visíveis no menu do site, incluindo o diretório administrativo **`/admin`** e um arquivo de configuração exposto.

### Credenciais Expostas e Acesso ao Painel Administrativo

- Ao acessar e inspecionar o arquivo de configuração deixado público no servidor, foi localizada a senha administrativa **`Gazette2026!`**.
- Utilizando essa credencial na interface de autenticação em **`/admin`**, foi obtido acesso ao painel administrativo e recuperada a flag **`THM{WEBSITE_HACKED001}`**.

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — What Is a Hidden Folder Really?**

   - **Pergunta 1:** `Directory Brute-Forcing`
2. **Tarefa 2 — Brute-Forcing the Wareville Gazette**

   - **Pergunta 1:** `/admin`
   - **Pergunta 2:** `Gazette2026!`
   - **Pergunta 3:** `THM{WEBSITE_HACKED001}`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Evitar *Security by Obscurity*:** Apenas remover links da página inicial não protege uma rota. Painéis administrativos (`/admin`) exigem autenticação forte (preferencialmente com MFA), controle de autorização no servidor e, quando viável, restrição de acesso por rede interna, VPN ou lista de IPs permitidos.
  - **Isolar Arquivos de Configuração:** Manter credenciais, chaves de API e configurações sensíveis fora da raiz pública do servidor web (*webroot*) ou em variáveis de ambiente protegidas; configurar o servidor web (Nginx/Apache) para bloquear o download direto de arquivos ocultos, de configuração e backups.
  - **Desativar Listagem de Diretórios:** Desabilitar o *directory listing* no servidor para evitar que pastas sem página índice exibam todo o seu conteúdo.
  - **Senhas Fortes e Gestão de Credenciais:** Evitar senhas previsíveis baseadas no nome e ano da organização (como `Gazette2026!`) e adotar políticas de complexidade e rotação periódica.
- **Detecção:**
  - **Monitoramento de Rajadas `404` e *Rate Limiting*:** Configurar regras no WAF, proxy reverso ou firewall para identificar e limitar um grande volume de requisições consecutivas que retornam `404 Not Found` a partir do mesmo IP — comportamento característico de varreduras de diretórios.
  - **Alertas em Rotas Críticas:** Registrar e alertar no SIEM sobre requisições diretas a arquivos de configuração conhecidos e tentativas de acesso ou login em painéis administrativos (`/admin`).

---

## 5. Lições Aprendidas e Notas Pessoais

### O que é uma página ou pasta "escondida" de verdade?

Na prática, uma página "escondida" geralmente é apenas uma rota **sem link visível** na página inicial (*unlinked page*), mas que continua hospedada na pasta pública do servidor web e acessível para qualquer pessoa que digite o endereço exato. Pense como um cômodo destrancado que simplesmente não foi desenhado no mapa do prédio.

Confiar apenas no fato de ninguém conhecer o endereço para proteger um recurso é uma prática fraca conhecida como **Segurança por Obscuridade (*Security by Obscurity*)**.

### Como funciona o *Directory Brute-Forcing*?

É uma técnica automatizada de descoberta de conteúdo web. Em vez de adivinhar URLs manualmente, uma ferramenta lê um arquivo de texto cheio de nomes comuns de pastas e arquivos (uma ***wordlist***, com entradas como `admin`, `login`, `backup`, `config`, `uploads`) e envia centenas ou milhares de requisições HTTP ao servidor alvo em sequência, observando quais caminhos respondem.

Exemplos de ferramentas amplamente usadas para essa tarefa em laboratórios e testes autorizados incluem `Gobuster`, `ffuf`, `Feroxbuster` e `Dirb`.

### Códigos de Status HTTP Úteis na Enumeração

| Código                        | Significado      | O que costuma indicar na varredura                                                                               |
| :----------------------------- | :--------------- | :--------------------------------------------------------------------------------------------------------------- |
| **`200 OK`**           | Sucesso          | A página ou arquivo existe e está acessível diretamente.                                                      |
| **`301` / `302`**    | Redirecionamento | A rota provavelmente existe e redireciona para outro caminho (ex.: `/admin` $\rightarrow$ `/admin/login`). |
| **`401 Unauthorized`** | Não autorizado  | O recurso existe, mas solicita autenticação.                                                                   |
| **`403 Forbidden`**    | Proibido         | O recurso ou pasta geralmente existe, mas o servidor nega o acesso direto.                                       |
| **`404 Not Found`**    | Não encontrado  | O caminho testado não existe no servidor (normalmente filtrado na saída da ferramenta).                        |

### Por que arquivos de configuração expostos são críticos?

Arquivos de configuração (como `.env`, `config.php`, `settings.py` ou backups esquecidos) costumam armazenar senhas administrativas, credenciais de banco de dados e chaves secretas em texto claro. Quando ficam acessíveis na pasta pública do site, o invasor consegue lê-los diretamente e usar as credenciais reais para entrar no painel administrativo sem precisar explorar falhas complexas de código.

---

### Anexos / Capturas de Tela (Opcional)

- `![Evidência da enumeração de diretórios e acesso ao painel /admin](./prints/behind_every_door_evidencia1.png)`
