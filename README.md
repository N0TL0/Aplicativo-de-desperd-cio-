# 🥗 Desperdício Zero na Escola

Aplicativo web escolar alinhado ao **ODS 12 – Consumo e Produção Responsáveis**.
Os alunos pesam as sobras do refeitório, acompanham metas semanais e mensais,
aprendem a montar um prato consciente e descobrem receitas "aproveita tudo"
com alimentos das escolas públicas do Paraná.

## ✨ Funcionalidades

- ⚖️ **Placar de desperdício**: pesagem diária (kg), refeições equivalentes perdidas, dia mais consciente e gráfico comparativo.
- 📅 **Relatório e calendário**: 12 meses × 4 semanas, com meta semanal e meta própria para cada mês.
- 🍽️ **Guia do Prato Consciente**: 4 passos para servir a quantidade certa.
- 🌿 **Receitas Aproveita Tudo**: 12 receitas com ingredientes e modo de preparo.
- ♿ **Acessibilidade**: Libras (VLibras), tema escuro, alto contraste, tamanho de texto, fonte para dislexia, reduzir animações, leitura em voz alta e navegação por teclado.
- 💾 Dados salvos no próprio navegador (`localStorage`), sem servidor nem cadastro.

## 📁 Estrutura

```
.
├── .github/workflows/pages.yml   # valida e publica no GitHub Pages
├── public/                       # o site (é isto que vai ao ar)
│   ├── index.html
│   ├── css/styles.css            # estilos, tema escuro e alto contraste
│   └── js/
│       ├── tailwind-config.js    # cores e fontes do Tailwind
│       ├── a11y-init.js          # aplica preferências antes de desenhar a página
│       ├── script.js             # dados, receitas, placar e calendário
│       └── acessibilidade.js     # painel de acessibilidade e VLibras
├── LICENSE
└── README.md
```

## 🚀 Rodar localmente

Não há build nem dependências. Basta servir a pasta `public`:

```bash
cd public
python3 -m http.server 8080
# abra http://localhost:8080
```

(ou `npx serve public`). Abrir o `index.html` direto no navegador também funciona,
mas o ideal é usar um servidor local.

## 🌐 Publicar no GitHub Pages

1. Crie o repositório e envie o código:

   ```bash
   git init
   git add .
   git commit -m "Primeira versão do Desperdício Zero na Escola"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/desperdicio-zero-escola.git
   git push -u origin main
   ```

   Com o GitHub CLI, dá para criar e enviar de uma vez:

   ```bash
   gh repo create desperdicio-zero-escola --public --source=. --push
   ```

2. No GitHub, abra **Settings → Pages** e, em **Source**, escolha **GitHub Actions**.
3. A cada `push` na branch `main`, o workflow valida os arquivos JS e publica o site em:
   `https://SEU-USUARIO.github.io/desperdicio-zero-escola/`

## 🛠️ Personalizar

- **Receitas**: edite a lista `RECIPES` em `public/js/script.js`.
- **Metas e dados de exemplo**: veja `createSampleState()` em `public/js/script.js`.
- **Cores e fontes**: `public/js/tailwind-config.js`.
- **Peso de uma refeição** (350 g): constante `MEAL_WEIGHT_KG` em `public/js/script.js`.

## ♿ Sobre a acessibilidade

- **Libras**: usa o [VLibras](https://vlibras.gov.br/), tradutor gratuito do Governo Federal. Requer internet.
- **Preferências** ficam salvas no navegador e respeitam `prefers-color-scheme` e `prefers-reduced-motion`.
- Navegação completa por teclado (Tab, Enter, Espaço, Esc) e uso de ARIA para leitores de tela.

## ⚠️ Observações

- O Tailwind é carregado pelo CDN (`cdn.tailwindcss.com`), prático para projetos escolares. Para produção em larga escala, considere compilar o Tailwind com a CLI.
- Os dados ficam apenas no navegador de cada dispositivo; limpar os dados do navegador apaga os registros.
- Confira as receitas e as quantidades com a nutricionista da escola antes de usar no refeitório.

## 📄 Licença

[MIT](LICENSE)
