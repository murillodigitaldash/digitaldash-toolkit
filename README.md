# digitaldash-toolkit

Plugin do Claude Code com o protocolo de performance e proteção de sistemas
da Digital Dash: um núcleo único de 44 checks, executado sobre dois eixos —
**Release** e **Postura** — com cinco agentes auditores, cinco comandos e
três skills. `v0.1`: sem hooks, sem CI do projeto auditado — o CI deste
repositório cobre só o plugin em si.

## Instalação

Pré-requisito: [Claude Code](https://code.claude.com/docs) instalado. O
repositório é público, então não é preciso autenticar no GitHub. (Se ele
voltar a ser privado, rode `gh auth login` antes, no mesmo terminal.)

**1. Instale.** Dentro do Claude Code:

```
/plugin marketplace add murillodigitaldash/digitaldash-toolkit
/plugin install dd@digitaldash
```

O primeiro comando registra o marketplace `digitaldash`
(`.claude-plugin/marketplace.json`, na raiz deste repositório); o segundo
instala o plugin `dd` que esse marketplace publica
(`plugins/dd/.claude-plugin/plugin.json`). Se os comandos `/dd` não
aparecerem, abra uma sessão nova.

Pelo terminal, o equivalente é:

```bash
claude plugin marketplace add murillodigitaldash/digitaldash-toolkit
claude plugin install dd@digitaldash
```

**2. Configure o projeto.** Na raiz do projeto que será auditado, rode
`/dd:setup`. Ele detecta a stack e propõe um `.dd/config.yml`; só escreve
depois da sua aprovação.

**3. Rode.** `/dd` propõe o eixo e o modo; veja a tabela de comandos abaixo.

**Ferramentas externas.** Os checks com detecção por comando usam `git`,
`npm`, `jq` e [`gitleaks`](https://github.com/gitleaks/gitleaks). A etapa 11
do eixo Release usa também `semgrep` e `osv-scanner`. O plugin não instala
nenhuma delas.

**Atualizar.** Para buscar uma versão nova do plugin:

```bash
claude plugin marketplace update digitaldash
claude plugin update dd@digitaldash
```

## Comandos

| Comando | O que faz |
|---|---|
| `/dd` | Lê o diff e o histórico e propõe eixo e modo; não executa nada |
| `/dd:setup` | Detecta a stack e propõe `.dd/config.yml` |
| `/dd:release <modo>` | Roda o eixo Release: `release`, `auto`, `hotfix`, `feature` ou `auditoria` |
| `/dd:postura` | Roda o eixo Postura (trimestral) |
| `/dd:status` | Mostra últimos runs, achados que bloqueiam e exceções vencendo |

## O que o plugin faz

Todo julgamento sobre "o que verificar" vem de um único núcleo de checks —
`plugins/dd/checks/registry.yaml`, com o critério humano de cada check no
guia de domínio correspondente em `plugins/dd/checks/*.md`. Dois eixos
consultam esse mesmo núcleo por cadência diferente; nenhum dos dois mantém
lista própria de critérios.

### Eixo Release

Roda a cada PR ou release. Doze etapas agnósticas a stack, em cinco modos
(`release`, `auto`, `hotfix`, `feature`, `auditoria`) despachados para cinco
agentes auditores independentes. Descrito por completo em
`plugins/dd/skills/release/SKILL.md`, com a lógica de cada modo em
`plugins/dd/references/modos.md`.

### Eixo Postura

Roda em cadência trimestral (~90 dias), fora do ciclo de PR — auditoria de
saúde do sistema (IAM, infraestrutura, disaster recovery, supply chain) que
alimenta backlog e planejamento, não uma decisão de go/no-go. Descrito por
completo em `plugins/dd/skills/postura/SKILL.md`.

### Por que dois eixos, e não um só

A separação é de **cadência**, não de tema. `tsc --noEmit` faz sentido a
cada commit; "restore de backup testado nos últimos 90 dias" não muda a
cada PR. Cobrar as duas coisas no mesmo gate produz um gate permanentemente
amarelo — e um gate permanentemente amarelo é um gate que o time aprende a
ignorar, porque nunca fica limpo o suficiente para significar algo. Rodar o
eixo errado na cadência errada (Postura a cada PR, ou Release só a cada
trimestre) recria exatamente o problema que a separação existe para evitar:
ou o PR trava por débito que não é dele, ou a saúde do sistema só é olhada
quando já é tarde.

O roteador `/dd` lê o diff contra a base e a última execução de Postura em
`.protocolo/` para propor qual eixo — e, se Release, qual modo — rodar; ele
nunca executa sozinho, só propõe e espera confirmação
(`plugins/dd/commands/dd.md`).

## Principais checks

Resumo do núcleo. A fonte de verdade é `plugins/dd/checks/registry.yaml`; se
esta seção divergir dele, vale o registry.

| Domínio | Checks | O que verifica |
|---|---|---|
| Secrets (`SEC`) | 8 | Credencial no código, no histórico do git, em log ou em variável pública; `.env` versionado; rotação e cofre |
| Dependências (`DEP`) | 7 | CVEs, lockfile, pacotes abandonados ou suspeitos, SBOM, `npm ci` no pipeline |
| Logs (`LOG`) | 6 | Eventos de autenticação, PII em log, logs estruturados, trace id, retenção, trilha de auditoria |
| LGPD (`LGPD`) | 7 | Mapeamento de PII, retenção, exclusão e acesso do titular, sub-processadores, resposta a incidente |
| LGPD, dado sensível (`LGPD-S`) | 5 | Base legal do art. 11, consentimento, minimização, compartilhamento, retenção |
| Isolamento de clientes (`TEN`) | 6 | Filtro de tenant por rota, política de acesso por linha, acesso cruzado, teste de regressão |
| IA (`AI`) | 5 | Inventário de MCP, versão de plugins, permissões do agente, secrets ao alcance do agente |

Além do núcleo, o eixo Release percorre 12 etapas: higiene e código morto,
tipos, separação de responsabilidades, DRY, erros, testes, observabilidade,
dados, performance, acessibilidade, segurança (com checklist OWASP Top 10) e
o gate final.

### O cinturão de bloqueio

Do núcleo de 44 checks, exatamente **7** têm `bloqueia: true` — a lista
mínima que impede um release de seguir quando falha:

| Check | Bloqueia quando encontra |
|---|---|
| `SEC-001` | Secret hardcoded em código-fonte |
| `SEC-002` | Arquivo `.env` versionado ou fora do `.gitignore` |
| `SEC-003` | Chave privada no repositório |
| `SEC-004` | Secret presente no histórico do git |
| `SEC-005` | Valor sensível em variável de prefixo público (`NEXT_PUBLIC_`, `VITE_` etc.) |
| `DEP-001` | Dependência com CVE crítico ou alto com correção disponível |
| `DEP-002` | Lockfile ausente ou dessincronizado do manifest |

O critério de cada um está nos guias de domínio em `plugins/dd/checks/*.md`.

Esse número é verificado no CI (`.github/workflows/ci.yml`) como gate sobre
o próprio design, não sobre o código: crescer o cinturão exige editar o
workflow no mesmo commit que adiciona o check. Essa fricção é proposital —
um cinturão que cresce silenciosamente deixa de ser cinturão.

## Como adicionar um check

1. Edite `plugins/dd/checks/registry.yaml` — nova entrada com todos os
   campos obrigatórios (schema validado por `scripts/validate-checks.mjs`).
2. Edite o guia de domínio correspondente em `plugins/dd/checks/*.md` com o
   julgamento humano: por que existe, falsos positivos conhecidos, como
   remediar, o que não conta como resolvido.
3. Rode `npm run validate` — confere schema, âncoras e toda referência
   cruzada do repositório.
4. Se o check novo tiver `bloqueia: true`, atualize o gate de contagem em
   `.github/workflows/ci.yml` no mesmo commit.
5. Atualize as contagens e as tabelas de "Principais checks" neste README.

Nenhuma dessas etapas é opcional: um check sem entrada no `registry.yaml`
não é lido por nenhum eixo; um check sem guia de domínio não tem critério
de julgamento; e sem `npm run validate` verde, referência quebrada ou
schema inválido passam despercebidos até alguém tropeçar neles em produção.

## Desenvolvimento

```bash
npm ci
npm test        # 40 testes, node --test
npm run validate # schema do nucleo + referencias cruzadas do repositorio
```

`npm run validate` roda dois validadores em sequência
(`scripts/validate-checks.mjs`, `scripts/validate-refs.mjs`) — o que cada
um cobre está documentado no cabeçalho do próprio arquivo, não aqui.

## Licença

[MIT](LICENSE). Pode usar, adaptar e redistribuir, mantendo o aviso de
copyright.
