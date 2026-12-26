# Agência Criativa Web — Refatoração com SASS & BEM

Projeto do módulo de pré-processadores CSS (EBAC), convertendo os estilos do site **Agência Criativa Web** para **SASS modular** utilizando partials, `@use`, variáveis, mixins, operadores e aninhamento moderado com metodologia **BEM**.

## Estrutura de Pastas

```text
├── css/
│   └── estilos.css        # CSS compilado a partir do SASS
├── scss/
│   ├── _variaveis.scss    # Cores, fontes, espaçamentos e breakpoints
│   ├── _mixins.scss       # Mixins reutilizáveis (botão, flex, responsividade, container)
│   ├── _base.scss         # Reset, tipografia e estilos globais
│   ├── _layout.scss       # Header, grid de seções e footer
│   ├── _componentes.scss  # Botões, cards, formulário e navegação (BEM)
│   └── estilos.scss       # Arquivo principal que importa os partials com @use
├── .gitignore             # Ignora node_modules e arquivos temporários
├── index.html             # Página principal referenciando css/estilos.css
└── package.json           # Scripts de compilação SASS
```

## Como rodar e compilar o SASS

1. Instale as dependências:
   ```bash
   npm install
   ```

2. Compile o SASS para CSS:
   ```bash
   npm run sass
   ```

3. Ou deixe em modo observação (watch) durante o desenvolvimento:
   ```bash
   npm run sass:watch
   ```

4. Para gerar a versão minificada de produção:
   ```bash
   npm run build
   ```
