# Mods — biblioteca por finalidade

> Mudanças na interface e no comportamento do próprio Claude (tema, painel, faixa, linha de status, aviso,
> comando de barra, gancho em chamada de ferramenta), genéricas e configuráveis
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

**Estado atual: nenhum mod publicado ainda.** O repositório já nasce com a estrutura por finalidade.

| Pasta | Para quê |
| --- | --- |
| `temas/` | Temas e aparência da interface do Claude. |
| `paineis/` | Painéis e faixas ao lado da conversa que se atualizam. |
| `barra-de-status/` | Linha de status. |
| `comandos/` | Comandos de barra entregues como mod. |
| `ganchos/` | Ganchos em chamadas de ferramenta (módulo de hooks do mod). |
| `avisos/` | Toasts e avisos. |
| `_modelo/` | README-modelo que todo mod novo copia. |

## Como usar

1. Escolha a pasta da finalidade (`temas/`, `paineis/`, `barra-de-status/`, `comandos/`, `ganchos/`, `avisos/`).
2. Cada mod tem um README com configuração, instalação, como conferir e como desfazer: siga-o.
3. Para criar um mod novo, parta de `_modelo/README.md` e da seção **Como criar um mod**.

## Exemplo

**Pedido ao agente (app Claude, aba Code):**

> Cria um mod de barra de status que mostra o branch do git, o modelo em uso e quantos arquivos mudaram.

**O que você recebe:** o mod funcionando na sua interface; depois de testado, você copia a pasta para
`barra-de-status/status-do-projeto/`, preenche o README a partir de `_modelo/` (o que muda, configuração,
instalação, como conferir, como desfazer) e faz o commit.

## Regras para entrar aqui

- O mod funciona em qualquer projeto: nome de marca, domínio, caminho e conta vêm de configuração.
- Nenhum segredo no repositório.
- README com configuração, instalação, como conferir e como desfazer (modelo em `_modelo/`).

## Como criar um mod

No app Claude (aba Code), peça para criar o mod: a skill `plugin-authoring` conduz a criação, o teste e a
depuração. Quando funcionar, copie a pasta para `<categoria>/<nome-do-mod>/`, preencha o README e faça o commit.

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
