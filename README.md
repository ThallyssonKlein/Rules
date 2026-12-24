# Rules

Regras de código (Java, Kotlin mobile, Go, TypeScript, React e React Native) para usar com o [Claude Code](https://claude.com/claude-code). Um CLI instala o pacote escolhido no seu projeto como [skills](https://code.claude.com/docs/en/skills), que o Claude Code carrega pela descrição, só quando precisa.

## Requisitos

- Node.js >= 18

## Instalação das rules

Na raiz do projeto onde você quer usar as regras, rode:

```bash
npx @thallyssonklein/rules install <pacote>
```

Exemplo:

```bash
npx @thallyssonklein/rules install typescript-hexagonal
```

Para ver os pacotes disponíveis:

```bash
npx @thallyssonklein/rules list
```

Se preferir, instale o CLI globalmente e use o comando `rules`:

```bash
npm install -g @thallyssonklein/rules

rules list
rules install typescript-hexagonal
```

O prefixo `rules-` do nome do pacote é opcional (`typescript-hexagonal` e `rules-typescript-hexagonal` funcionam igual).

## O que acontece na instalação

| Conteúdo | Destino padrão |
| --- | --- |
| Cada regra do pacote | `.claude/skills/rule-<nome>/SKILL.md` |
| `design-patterns/overview.md` | `.claude/skills/rule-design-patterns/SKILL.md` |
| Demais design patterns | `.claude/patterns/` |

No início da sessão, só o nome e a descrição de cada skill entram no contexto. O texto da regra é carregado quando o Claude julga que a descrição bate com a tarefa. Os arquivos de patterns são lidos apenas quando a skill de design patterns manda.

Como a escolha é do Claude, uma regra pode não ser carregada quando deveria. Se alguma precisar valer sempre (a de verificação após editar, por exemplo), cite-a no `CLAUDE.md` do projeto.

As descrições de todas as skills dividem um espaço limitado do contexto. Se você tiver muitas skills instaladas, o Claude Code pode omitir algumas descrições; nesse caso, aumente `skillListingBudgetFraction` no `settings.json` (por exemplo, `0.02`).

Arquivos que já existem no destino **não são sobrescritos**, a menos que você use `--force`.

### Vindo da versão 0.8.0 ou anterior

Essas versões copiavam as regras para `.claude/rules/`, que é carregada inteira em toda sessão. Depois de instalar de novo, apague de lá os arquivos que o instalador listar.

## Opções

| Opção | Descrição | Padrão |
| --- | --- | --- |
| `--dest <dir>` | Diretório de destino das skills | `.claude/skills` |
| `--patterns-dest <dir>` | Diretório de destino dos design patterns | `.claude/patterns` |
| `--force` | Sobrescreve arquivos existentes | desligado |

Exemplo com opções:

```bash
npx @thallyssonklein/rules install react-native-full --force
```

A skill de design patterns aponta para `.claude/patterns/`. Se mudar `--patterns-dest`, ajuste o caminho nela.

## Pacotes disponíveis

| Pacote | Descrição |
| --- | --- |
| `golang` | Go |
| `java-no-hexagonal` | Java sem arquitetura hexagonal |
| `java-legacy-no-hexagonal` | Java legado sem arquitetura hexagonal |
| `java-legacy-no-hexagonal-design-patterns` | Java legado sem hexagonal, com design patterns |
| `kotlin-mobile` | Kotlin mobile |
| `kotlin-mobile-design-patterns` | Kotlin mobile com design patterns |
| `typescript-hexagonal` | TypeScript com arquitetura hexagonal |
| `typescript-no-hexagonal` | TypeScript sem arquitetura hexagonal |
| `typescript-design-patterns` | TypeScript com design patterns |
| `reactjs-base` | React (base) |
| `reactjs-base-design-patterns` | React (base) com design patterns |
| `reactjs-full` | React (completo) |
| `reactjs-full-design-patterns` | React (completo) com design patterns |
| `react-native-base` | React Native (base) |
| `react-native-base-design-patterns` | React Native (base) com design patterns |
| `react-native-full` | React Native (completo) |
| `react-native-full-design-patterns` | React Native (completo) com design patterns |

A lista sempre atualizada está em `rules list`.

## Instalação a partir do clone

Para instalar sem o npm, rode o instalador de dentro do seu projeto:

```bash
git clone https://github.com/thallyssonklein/Rules.git
cd meu-projeto
node ../Rules/bin/install.js install golang
```

Copiar a pasta de um pacote direto para `.claude/` não gera as skills.

## Licença

[MIT](LICENSE)
