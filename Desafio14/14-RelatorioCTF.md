
🎄 Advent of Cyber 2026 — Dia 14: The PickPocket

> **Evento:** TryHackMe — Advent of Cyber 2026
> **Data:** 16/12/2026
> **Autor:** Felipe Santos Rocha (`LipeS-exe`)
> **Categoria:** Análise de Malware / Blue Team
> **Nível:** Fácil
> **Tempo Estimado:** 30 min

---

## 1. Resumo Executivo

![Banner de tarefa para o dia 14](https://cdn-images.tryhackme.com/user-uploads/6a3931407e04600c0d3f524d/room-content/6a3931407e04600c0d3f524d-1796047978187.png)

É semana de apagão em Wareville. Os **GET Bandits**, Echo e Techno, cortaram a energia da cidade, e McSkidy trabalha sob a luz do gerador de backup examinando as ferramentas deixadas para trás pelos invasores.

Em uma máquina recuperada, ela encontra um programa pequeno e discreto rodando silenciosamente em segundo plano, sem emitir alertas nem sinais visíveis. Na prática, ele estava extraindo as **senhas salvas nos navegadores** de uma máquina por vez em toda a cidade — foi assim que os Bandits conseguiram entrar em praticamente todos os computadores de Wareville como se fossem os donos.

O objetivo deste desafio é compreender o que é esse **malware** (um *info stealer*), reconhecer os principais tipos de software malicioso, desmistificar crenças comuns que facilitam infecções e aplicar hábitos simples capazes de neutralizar esse vetor.

### Objetivos de Aprendizagem

- Compreender o que é malware e os mitos que facilitam seu sucesso.
- Reconhecer os principais tipos de malware e como se diferenciam.
- Entender como um **info stealer** extrai senhas salvas diretamente do navegador web.
- Aprender os hábitos diários que bloqueiam esse tipo de ameaça: gerenciador de senhas, MFA e cuidado com downloads.
- Observar uma simulação segura de *info stealer* em ação e ver um gerenciador de senhas impedir a exposição.
- **Alvo / Sistema:** Máquina recuperada de Wareville (ambiente de demonstração com simulação segura de *info stealer* e gerenciador de senhas)
- **Principais Ferramentas / Técnicas:** Demonstração prática de extração de credenciais salvas no navegador e mitigação com gerenciador de senhas
- **Conceitos-Chave:** `Malware`, `Info Stealer`, `Spyware`, `Trojan`, `Password Manager`, `MFA`, `Segurança de Navegador`

---

## 2. Investigação e Análise de Evidências

### Análise do Comportamento do *Info Stealer*

- Durante a inspeção do artefato encontrado na máquina recuperada, constatou-se que o programa atuava silenciosamente em segundo plano sem apresentar janelas ou sinais claros para o usuário.
- O foco da execução era acessar o armazenamento local de **senhas salvas no navegador web**, permitindo a coleta rápida de credenciais para acesso posterior aos sistemas de Wareville.

### Simulação e Validação da Defesa

- Na demonstração controlada (*Catch It In The Act*), a execução do *info stealer* conseguiu expor as credenciais armazenadas no navegador, revelando a flag **`THM{y0ur_br0ws3r_sp1ls_secr3ts}`**.
- Ao repetir o cenário utilizando um **gerenciador de senhas (*Password Manager*)** em vez do cofre padrão do navegador, o programa não encontrou credenciais expostas para coletar (**`Nothing`**).

---

## 3. Perguntas e Bandeiras (Flags)

1. **Tarefa 1 — What is Malware?**

   - **Pergunta 1:** `Malicious Software`
   - **Pergunta 2:** `Trojan`
   - **Pergunta 3:** `Spyware`
2. **Tarefa 2 — There's No Such Thing as Free Software**

   - **Pergunta 1:** `Password Manager`
   - **Pergunta 2:** `MFA or two-step verification`
   - **Pergunta 3:** `Computer`
   - **Pergunta 4:** `Nay`
3. **Tarefa 3 — Catch It In The Act**

   - **Pergunta 1 (Flag Final):** `THM{y0ur_br0ws3r_sp1ls_secr3ts}`
   - **Pergunta 2:** `Nothing`

---

## 4. Mitigação e Contramedidas (Visão Defensiva)

- **Prevenção / Correção:**
  - **Usar um Gerenciador de Senhas Dedicado:** Evitar salvar credenciais críticas diretamente no navegador; gerenciadores dedicados protegem os segredos com criptografia e senha mestra fora do armazenamento padrão do browser.
  - **Ativar Autenticação Multifator (MFA):** Mesmo que uma senha seja vazada ou capturada por um *info stealer*, o MFA / verificação em duas etapas dificulta fortemente o acesso indevido à conta.
  - **Cautela com Downloads e Software "Gratuito":** Evitar programas piratas, instaladores de fontes desconhecidas e falsos antivírus gratuitos — um dos principais vetores usados para distribuir *Trojans* e *info stealers*.
  - **Manter Sistema e Navegador Atualizados:** Aplicar patches de segurança regularmente para fechar falhas exploradas na execução ou persistência de malwares.
- **Detecção:**
  - **Monitoramento de Processos e Acesso a Arquivos do Navegador:** Configurar regras no EDR/SIEM para alertar quando processos desconhecidos tentarem ler diretórios de perfil e bancos de credenciais do navegador.
  - **Alertas de Anomalia de Login:** Monitorar logins simultâneos, acessos de IPs/localizações incomuns ou uso súbito de múltiplas credenciais válidas logo após a execução de um arquivo novo no host.

---

## 5. Lições Aprendidas e Notas Pessoais

### O que é Malware?

**Malware** (*Malicious Software*) é qualquer software malicioso desenvolvido para atuar sem o consentimento — e muitas vezes sem o conhecimento — do usuário, podendo roubar dados e credenciais, espionar atividades, comprometer o sistema ou criptografar arquivos sensíveis.

### Mitos Comuns que Facilitam Infecções

- **"Eu saberia se estivesse infectado":** Um malware pode agir silenciosamente em segundo plano ou se disfarçar de software legítimo.
- **"Isso só acontece em sites duvidosos":** Sites legítimos também podem ser comprometidos ou distribuir downloads maliciosos.
- **"Meu antivírus resolve tudo":** Antivírus são importantes, mas não são infalíveis; malwares modernos tentam se camuflar ou contornar a detecção. E nunca baixe "antivírus gratuitos" de sites desconhecidos.
- **"Só grandes empresas são alvo":** Para atacantes individuais ou grupos menores, dados pessoais e bancários de usuários comuns também têm alto valor.

### Principais Tipos de Malware

| Tipo                             | Em linguagem simples                                                             | Analogia do dia a dia                                            |
| :------------------------------- | :------------------------------------------------------------------------------- | :--------------------------------------------------------------- |
| **Virus**                  | Esconde-se dentro de um arquivo ou programa e se espalha quando você o executa. | Um resfriado que se espalha quando pessoas compartilham objetos. |
| **Worm**                   | Espalha-se sozinho pela rede, sem depender de clique do usuário.                | Uma erva daninha que se espalha por conta própria.              |
| **Trojan**                 | Finge ser algo seguro e útil para enganar você e ser aberto.                   | Uma caixa de presente com algo perigoso dentro.                  |
| **Ransomware**             | Bloqueia/criptografa seus arquivos e exige pagamento para devolvê-los.          | Um invasor que troca suas fechaduras e cobra pela chave.         |
| **Spyware / Info Stealer** | Observa silenciosamente e rouba dados, como senhas salvas.                       | Um batedor de carteira mexendo no seu bolso sem você notar.     |
| **Adware**                 | Enche o dispositivo de anúncios e rastreia sua atividade.                       | Correspondência de propaganda que nunca para de chegar.         |

---

### Anexos / Capturas de Tela (Opcional)

- ![Evidência da demonstração The PickPocket](image/14-RelatorioCTF/1798125240298.png)
