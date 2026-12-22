# Advent of Cyber 2026 — Dia 5: Open House

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 15/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** OSINT
> **Nível:** Fácil
> **Tempo Estimado:** 60 min

---

## 1. Resumo Executivo

Algo sobre a campanha de *phishing* que esvaziou Wareville continuava incomodando McSkidy: não se tratava de um golpe genérico enviado em massa. Cada morador recebeu um e-mail altamente personalizado — a mensagem da padeira mencionava sua padaria pelo nome, e a do mestre do porto citava exatamente qual barco ele possuía. Toda a cidade caiu na armadilha porque os textos pareciam escritos por alguém que realmente os conhecia.

Percebendo que os atacantes não precisaram invadir nenhum sistema para obter esses detalhes — a própria cidade expôs essas informações página por página e postagem por postagem —, McSkidy abre o navegador para investigar o site do jornal local de Wareville sob a ótica de um atacante usando técnicas de **OSINT**.

### Objetivos de Aprendizagem

- Compreender o que é **OSINT** e por que atacantes iniciam suas operações por essa etapa.
- Localizar páginas que um site não pretendia tornar visíveis nos mecanismos de busca.
- Extrair detalhes ocultos (metadados) armazenados dentro de arquivos publicados.
- Rastrear um nome de usuário (*username*) até identificar a pessoa real por trás dele.
- **Alvo / Sistema:** Servidor Web que hospeda o Jornal Local de Wareville (Ambiente Kali Linux / Lab TryHackMe)
- **Principais Ferramentas / Técnicas:** Navegador Web, inspeção de `robots.txt`, `ExifTool` via terminal Linux e correlação de nomes de usuário
- **Conceitos-Chave:** `OSINT`, `Robots.txt`, `Metadados (EXIF)`, `ExifTool`, `Username Enumeration`, `Spear Phishing`

---

## 2. Investigação e Análise de Evidências

### Descoberta de Páginas Não Indexadas (`robots.txt`)

- Ao inspecionar a raiz do servidor web do jornal local de Wareville, foi analisado o arquivo público `/robots.txt`.
- O arquivo revelou caminhos e páginas que os administradores solicitaram aos motores de busca para não indexar, mas que permaneciam acessíveis diretamente pelo navegador.

### Extração de Metadados de Arquivos (`ExifTool`)

- Nas páginas descobertas, foram identificados arquivos de mídia/documentos publicados pela equipe do jornal.
- Utilizando a ferramenta `exiftool` no terminal do Kali Linux para ler os metadados embutidos nos arquivos, foi possível extrair o identificador do autor/criador (`jfrostwood`).

### Correlação de Identidade (*Username OSINT*)

- A partir do nome de usuário `jfrostwood` encontrado nos metadados, realizou-se a busca e correlação em fontes públicas disponíveis na rede de Wareville.
- O rastreamento permitiu vincular o *username* à identidade real da pessoa por trás da conta (**Jamie Frostwood**), comprovando como os invasores mapearam os moradores sem explorar vulnerabilidades técnicas.

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — Looking Old WareVille**
   - **Pergunta 1:** `Robots.txt`
   - **Pergunta 2:** `jfrostwood`
   - **Pergunta 3:** `Jamie Frostwood`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Sanitização de Metadados (*Metadata Stripping*):** Remover informações ocultas (autor, software utilizado, data de criação e coordenadas GPS) de imagens e documentos antes de publicá-los na internet (por exemplo, com `exiftool -all= arquivo.jpg`).
  - **Controle de Acesso Real (Não Confiar em *Security by Obscurity*):** Nunca utilizar o `robots.txt` para "esconder" páginas sensíveis ou administrativas; aplicar autenticação adequada e regras de controle de acesso no servidor web.
  - **Conscientização e Redução de Exposição Pública (OPSEC):** Orientar colaboradores e moradores a limitar a exposição de detalhes pessoais, rotinas e vínculos profissionais em fontes públicas que possam alimentar ataques de *spear phishing*.
- **Detecção:**
  - **Monitoramento de Logs Web:** Acompanhar requisições repetidas a arquivos como `/robots.txt`, sitemaps e diretórios não vinculados no menu principal do site.
  - **Auditorias Periódicas de Exposição Externa:** Executar buscas OSINT defensivas regularmente nos domínios e publicações da organização para identificar vazamentos acidentais de metadados ou páginas expostas.

---

## 5. Lições Aprendidas e Notas Pessoais

### O que é OSINT (*Open Source Intelligence*)

**OSINT** significa **Inteligência de Fontes Abertas**. Neste contexto, *open source* não tem relação com código aberto de software, mas sim com informações que estão públicas e livremente acessíveis para qualquer pessoa consultar.

- Ler o perfil público de alguém ou consultar a página da equipe de uma empresa são exemplos de OSINT.
- Não envolve invasão, quebra de senhas ou violação de sistemas — exatamente por isso é o ponto de partida favorito dos atacantes e extremamente difícil de detectar, já que o alvo nunca percebe que está sendo observado.

### `robots.txt`

Arquivo de texto presente na raiz da maioria dos sites (`exemplo.com/robots.txt`) que funciona como um aviso para robôs de mecanismos de busca (como o Google):

1. **É totalmente público:** Qualquer visitante pode abrir a URL e ler seu conteúdo.
2. **Não é uma barreira de segurança:** Ele apenas pede aos buscadores *"não indexem estas rotas"*, mas não bloqueia o acesso de usuários ou atacantes às páginas listadas ali.

### `ExifTool`

Ferramenta de linha de comando amplamente utilizada em **OSINT** e **Análise Forense** para ler, editar e remover metadados ocultos em imagens, PDFs e outros arquivos (como nome do autor, programa usado, modelo da câmera e localização).

- **Ler metadados de um arquivo:** `exiftool arquivo.jpg`
- **Limpar todos os metadados antes de publicar:** `exiftool -all= arquivo.jpg`

---

### Anexos / Capturas de Tela (Opcional)
