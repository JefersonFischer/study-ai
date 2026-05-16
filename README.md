# study-ai

> Projeto de estudos sobre processos de desenvolvimento com Inteligência Artificial.

O objetivo deste repositório é explorar e documentar como a IA pode ser integrada ao fluxo de desenvolvimento de software — desde a concepção de funcionalidades até a escrita de código, testes e revisões. Cada decisão técnica tomada ao longo do projeto é registrada na pasta [`docs/`](./docs/).

---

## 🚀 Tecnologias

| Tecnologia | Versão | Propósito |
|---|---|---|
| [Node.js](https://nodejs.org/) | 18+ | Runtime JavaScript |
| [TypeScript](https://www.typescriptlang.org/) | ^6.0 | Tipagem estática |
| [tsx](https://github.com/privatenumber/tsx) | ^4.0 | Execução de TS em desenvolvimento |
| [ESLint](https://eslint.org/) | ^10.0 | Análise estática de código |
| [typescript-eslint](https://typescript-eslint.io/) | ^8.0 | Suporte TypeScript no ESLint |
| [Prettier](https://prettier.io/) | ^3.0 | Formatação de código |

---

## 📋 Pré-requisitos

- [Node.js](https://nodejs.org/) **v18 ou superior**
- **npm v9 ou superior** (já incluído com o Node.js)

---

## ⚙️ Como rodar

### 1. Clone o repositório

```bash
git clone git@github.com:JefersonFischer/study-ai.git
cd study-ai
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Rode em modo desenvolvimento

```bash
npm run dev
```

### 4. Compile para produção

```bash
npm run build
```

O output compilado ficará em `dist/`.

---

## 📜 Scripts disponíveis

| Script | Comando | Descrição |
|---|---|---|
| `dev` | `tsx src/index.ts` | Executa o projeto em modo desenvolvimento (sem compilar) |
| `build` | `tsc` | Compila o TypeScript para JavaScript em `dist/` |
| `lint` | `eslint src/` | Analisa o código em busca de problemas |
| `lint:fix` | `eslint src/ --fix` | Corrige automaticamente os problemas encontrados |
| `format` | `prettier --write .` | Formata todos os arquivos do projeto |
| `format:check` | `prettier --check .` | Verifica a formatação sem alterar arquivos |

---

## 📁 Estrutura de pastas

```
study-ai/
├── docs/               # Documentações de decisões técnicas e arquitetura
├── src/                # Código-fonte TypeScript
│   └── index.ts        # Entry point da aplicação
├── dist/               # Output compilado (gerado pelo tsc, não versionado)
├── .prettierrc         # Configuração do Prettier
├── .prettierignore     # Arquivos ignorados pelo Prettier
├── .gitignore          # Arquivos ignorados pelo Git
├── eslint.config.js    # Configuração do ESLint (flat config)
├── tsconfig.json       # Configuração do TypeScript
└── package.json        # Dependências e scripts do projeto
```

---

## 🌿 Padrões de Branch

As branches devem seguir o formato:

```
{type}/{user}/{description}
```

### Tipos válidos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Alterações em documentação |
| `refactor` | Refatoração sem mudança de comportamento |
| `test` | Adição ou correção de testes |
| `chore` | Tarefas de manutenção, configs, dependências |
| `style` | Formatação, espaços em branco (sem lógica) |
| `ci` | Alterações em pipelines de CI/CD |

### Exemplos

```bash
feat/jeferson/add-authentication
fix/jeferson/resolve-login-redirect
docs/jeferson/update-readme
refactor/jeferson/extract-user-service
```

---

## 📝 Padrões de Commit

Os commits seguem a especificação [Conventional Commits](https://www.conventionalcommits.org/), compatível com [commitlint](https://commitlint.js.org/).

### Formato

```
{type}(scope?): {description}

[body opcional]

[footer opcional]
```

### Tipos válidos

| Tipo | Quando usar |
|---|---|
| `feat` | Introduz uma nova funcionalidade |
| `fix` | Corrige um bug |
| `docs` | Alterações apenas em documentação |
| `refactor` | Refatoração que não adiciona feature nem corrige bug |
| `test` | Adição ou correção de testes |
| `chore` | Manutenção, atualização de dependências, configs |
| `style` | Formatação sem impacto em lógica |
| `ci` | Alterações em arquivos de CI/CD |
| `perf` | Melhoria de performance |
| `revert` | Reverte um commit anterior |

### Exemplos

```bash
feat(auth): add JWT authentication module
fix(api): resolve 500 error on user creation
docs: update README with setup instructions
chore: update typescript to v6
refactor(user): extract validation to separate service
test(auth): add unit tests for login flow
```

### Regras

- A descrição deve estar em **inglês**, no **imperativo presente** ("add", não "added" ou "adds")
- Máximo de **72 caracteres** na primeira linha
- Use o `scope` (opcional) para indicar o módulo afetado: `feat(auth):`, `fix(api):`
- Commits com breaking changes devem incluir `BREAKING CHANGE:` no footer

---

## 🤝 Como contribuir

1. Crie uma branch seguindo o padrão de branch definido acima
2. Implemente suas alterações, seguindo os padrões de código do projeto
3. Certifique-se de que lint e formatação estão passando:
   ```bash
   npm run lint
   npm run format:check
   ```
4. Faça commits seguindo o padrão de commit definido acima
5. Abra um Pull Request para a branch `main`, descrevendo claramente as mudanças

---

## 📄 Licença

Este projeto está licenciado sob a licença **ISC**. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
