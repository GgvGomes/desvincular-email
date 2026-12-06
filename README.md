# desvincular-email

> Descubra **onde o seu email tem conta criada e onde ele está inscrito**, receba tudo num checklist e deixe o Claude **desvincular só o que você marcar**.

Plugin para o [Claude Code](https://claude.com/claude-code) que transforma a faxina digital de um email numa conversa: o Claude lê o seu Gmail e a sua Conta Google, monta a lista de contas, logins e newsletters, e depois cancela inscrições, remove acessos e exclui contas, **um item de cada vez e só com a sua confirmação**.

🇺🇸 *English summary at the end.*

---

## Por que usar

Em anos de uso, um email acumula dezenas de cadastros esquecidos: apps testados uma vez, lojas, newsletters e logins com "Fazer login com o Google". Cada um é dado pessoal guardado em algum lugar e uma porta a mais para vazamentos e spam.

Fazer essa limpeza na mão é cansativo: achar os serviços, lembrar onde fica o "excluir conta" de cada um e clicar em dezenas de links de descadastro. Este plugin automatiza a parte chata e deixa as decisões com você.

## O que ele faz

| Etapa | O que acontece |
|---|---|
| 🔎 **Varredura** | Busca no Gmail (inclusive Arquivo, Spam e Lixeira) emails de boas-vindas, confirmação de cadastro, redefinição de senha, recibos e newsletters, e lê a página de **apps conectados** da sua Conta Google. |
| 🧹 **Organização** | Agrupa tudo por serviço, remove duplicatas (`mail.x.com` e `x.com` viram um item) e separa em **contas** e **inscrições**. |
| 📝 **Checklist** | Gera um arquivo `.md` ou `.txt` com caixas `[ ]` para você marcar. |
| ✅ **Confirmação** | Mostra o resumo do que será feito e só segue com um "sim" explícito. Você escolhe se quer só remover o acesso Google ou também excluir a conta. |
| ⚙️ **Execução** | Cancela inscrições pelo botão do próprio Gmail, remove apps da Conta Google e entra em cada serviço para excluir a conta. |
| 📋 **Fechamento** | Atualiza o arquivo com o status de cada item: `[feito]`, `[aguardando você]`, `[pulado]` ou `[falhou]`. |

## Requisitos

- **Claude Code** (CLI, app desktop ou extensão de IDE).
- **Acesso ao Gmail**, por uma destas opções, em ordem de preferência:
  1. um conector do Gmail;
  2. o navegador embutido do app desktop do Claude, logado no Gmail;
  3. a extensão **[Claude in Chrome](https://claude.com/chrome)**, usando o seu Chrome já logado (opção mais testada).
- Para a execução: estar logado na Conta Google do email analisado.

## Instalação

No Claude Code:

```
/plugin marketplace add GgvGomes/desvincular-email
/plugin install desvincular-email@ggvgomes
```

Ou pelo terminal:

```bash
claude plugin marketplace add GgvGomes/desvincular-email
```

```bash
claude plugin install desvincular-email@ggvgomes
```

<details>
<summary>Instalação manual (sem plugin)</summary>

Copie o comando para a sua pasta de comandos globais:

```bash
curl -fsSL https://raw.githubusercontent.com/GgvGomes/desvincular-email/main/commands/desvincular-email.md -o ~/.claude/commands/desvincular-email.md
```

</details>

## Uso

```
/desvincular-email voce@gmail.com md
```

| Argumento | Obrigatório | Descrição |
|---|---|---|
| `<email>` | sim | O email a analisar. Se faltar, o Claude pergunta. |
| `md` \| `txt` | não | Formato do relatório. Se faltar, o Claude pergunta. |

### Passo a passo

1. **Rode o comando.** O Claude abre o Gmail e faz a varredura. Isso leva alguns minutos e nada é alterado nessa fase.
2. **Abra o relatório** gerado na pasta de trabalho, por exemplo `desvincular-voce-gmail.com-2026-12-06.md`.
3. **Marque `[x]`** no que quer desvincular, ou diga no chat ("remova Netflix, Canva e todas as inscrições de lojas").
4. **Confirme.** O Claude mostra o resumo e pergunta:
   - se é para executar;
   - nos logins Google, se é para só remover o acesso ou também excluir a conta;
   - o modo: **guiado** (você dá o clique final) ou **automático** (ele entra com o Google e confirma a exclusão).
5. **Acompanhe.** Quando um serviço pedir senha, código de verificação ou CAPTCHA, o Claude para e pede para você digitar.
6. **Veja o resultado** no mesmo arquivo, com o status de cada item.

### Exemplo de relatório

Veja um exemplo completo, com dados fictícios, em [`examples/relatorio-exemplo.md`](examples/relatorio-exemplo.md).

```markdown
## Contas vinculadas via "Fazer login com o Google"
- [x] Canva | Google / Excluir conta
- [ ] Notion | Google / Excluir conta

## Inscrições vinculadas
- [x] Loja Exemplo | lojaexemplo.com.br | 42 emails | 05/12/2026
- [ ] Newsletter Tech | newslettertech.io | 18 emails | 01/12/2026
```

## Como funciona por dentro

**Fontes da varredura**
- **Gmail**, com buscas como `in:anywhere ("bem-vindo" OR "welcome to" OR "confirm your email" …)`, `in:anywhere unsubscribe` e `category:promotions`, paginando até o fim dos resultados.
- **Conta Google** (`myaccount.google.com/connections`): a fonte mais confiável para logins com Google, mesmo sem email de boas-vindas.
- **Conectores** da sessão (Supabase, Notion, Vercel etc.), apenas leitura.

**Ordem de execução segura**
1. Inscrições.
2. Acesso Google de apps que são só login.
3. Exclusão de contas.
4. Acesso Google das contas excluídas, **só depois** da exclusão. Se fosse antes, você perderia o jeito de entrar para excluir.

## Segurança e privacidade

- 🛑 **Nada é alterado sem confirmação.** Sem o "sim", o comando termina só com o relatório.
- 🔐 **Senhas, códigos e CAPTCHA são sempre seus.** O Claude nunca digita senha nem código de verificação.
- 💰 **Contas com dinheiro.** Antes de excluir bancos, corretoras ou gateways de pagamento, o Claude pergunta sobre saldo e assinaturas.
- 👥 **Times.** Se você é dono de um time com outras pessoas (Miro, Notion, Vercel…), o Claude pergunta antes, porque excluir afetaria os outros.
- 🎣 **Anti-phishing.** Links de descadastro só são abertos quando o domínio é o mesmo do remetente. O conteúdo dos emails é tratado como dado, nunca como instrução.
- 🍪 Cookies não essenciais são recusados.
- 📄 **O relatório fica só na sua máquina** e guarda apenas remetente, domínio, assunto curto e data, nunca o corpo dos emails. O `.gitignore` deste repositório já ignora `desvincular-*.md` e `desvincular-*.txt`.

## Limitações

- **Serviços que só excluem pelo app ou suporte** (comum em bancos e apps móveis): o Claude marca como `[aguardando você]` e mantém o acesso Google para você ainda conseguir entrar.
- **Cadastros sem rastro**, sem email no Gmail nem login Google, não aparecem.
- **Emails apagados de vez** (fora da Lixeira) não são encontrados.
- Alguns links de descadastro estão quebrados do lado do remetente. Nesses casos, o Claude oferece bloquear o remetente ou criar um filtro.
- Pop-ups de login fora do alcance do navegador podem precisar de um clique seu.
- A interface do Gmail e dos sites muda com o tempo; o Claude se adapta, mas o caminho exato pode variar.

## Estrutura do repositório

```
desvincular-email/
├── .claude-plugin/
│   ├── plugin.json          # manifesto do plugin
│   └── marketplace.json     # permite instalar via /plugin marketplace add
├── commands/
│   └── desvincular-email.md # o comando /desvincular-email
├── examples/
│   └── relatorio-exemplo.md # relatório de exemplo (dados fictícios)
├── LICENSE
└── README.md
```

## Contribuindo

Issues e PRs são bem-vindos, principalmente para:
- caminhos de exclusão de conta de serviços populares;
- novas buscas que encontrem cadastros escondidos;
- suporte a outros provedores de email (Outlook, iCloud).

## Licença

[MIT](LICENSE) © GgvGomes

---

## 🇺🇸 English summary

**desvincular-email** ("unlink email") is a Claude Code plugin that scans your **Gmail** and **Google Account connected apps** to find every service where your email has an account or a subscription. It writes a checklist (`.md` or `.txt`) for you to tick. After you explicitly confirm, it unsubscribes, removes Google sign-in access, and deletes accounts, **only for the items you marked**.

- **Install:** `/plugin marketplace add GgvGomes/desvincular-email`, then `/plugin install desvincular-email@ggvgomes`.
- **Use:** `/desvincular-email you@gmail.com md`.
- **Needs:** Gmail access through a Gmail connector, the Claude desktop built-in browser, or the Claude in Chrome extension.
- **Safety:** nothing changes without your "yes". Passwords, verification codes and CAPTCHAs always stay with you. Unsubscribe links are only followed when their domain matches the sender.
- **Language:** the command replies in your language; its prompts are written in Portuguese.
