# Rules

Regras de código (Java, Kotlin mobile, Go, TypeScript, React e React Native) para usar com o [Claude Code](https://claude.com/claude-code). Um CLI copia o pacote escolhido para dentro do seu projeto.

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
| Regras do pacote | `.claude/rules/` |
| Design patterns (lidos sob demanda), exceto o `overview.md` | `.claude/patterns/` |

O `design-patterns/overview.md` fica junto das regras em `.claude/rules/`. Os demais arquivos de patterns vão para `.claude/patterns/` e são consultados pelo Claude apenas quando necessário.

Arquivos que já existem no destino **não são sobrescritos**, a menos que você use `--force`.

## Opções

| Opção | Descrição | Padrão |
| --- | --- | --- |
| `--dest <dir>` | Diretório de destino das regras | `.claude/rules` |
| `--patterns-dest <dir>` | Diretório de destino dos design patterns | `.claude/patterns` |
| `--force` | Sobrescreve arquivos existentes | desligado |

Exemplo com opções:

```bash
npx @thallyssonklein/rules install react-native-full --dest .claude/rules --force
```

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

## Instalação manual

Também é possível clonar o repositório e copiar a pasta de um pacote para `.claude/rules/` do seu projeto:

```bash
git clone https://github.com/thallyssonklein/Rules.git
cp -r Rules/rules-golang/* meu-projeto/.claude/rules/
```

## Licença

[MIT](LICENSE)
