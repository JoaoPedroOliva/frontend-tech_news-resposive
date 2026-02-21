# Tech News Responsive

Projeto front-end de uma página de notícias de tecnologia, desenvolvido com **HTML + CSS**, com foco em **layout responsivo** para mobile e desktop.

## 📸 Visão geral

A interface contém:

- Header com navegação por categorias
- Seção de destaques principais
- Seção “Mais lidas da semana”
- Seção de destaques de IA com coluna lateral (`ads` e “Viu isso aqui?”)

## 🧰 Tecnologias

- HTML5
- CSS3
- Google Fonts (Archivo / Archivo Black)

## 📁 Estrutura do projeto

```text
.
├── index.html
├── assets/
│   ├── icons/
│   └── images/
└── styles/
    ├── global.css
    ├── utility.css
    ├── header.css
    ├── highlights.css
    ├── most-read.css
    ├── distintic.css
    └── index.css
```

## ▶️ Como executar

Como é um projeto estático, basta abrir o `index.html` no navegador.

### Opção recomendada (VS Code)

1. Instale a extensão **Live Server**.
2. Clique com o botão direito em `index.html`.
3. Selecione **Open with Live Server**.

## 📱 Responsividade

- O projeto usa breakpoint principal em `80em`.
- A base mobile é priorizada, com ajustes para desktop via media query.
- Utilitários globais ficam em `utility.css` e estilos por bloco em arquivos separados.

## 🎨 Organização de estilos

O arquivo `styles/index.css` centraliza os imports na ordem:

1. `global.css`
2. `utility.css`
3. `header.css`
4. `highlights.css`
5. `most-read.css`
6. `distintic.css`

## ✅ Status

Projeto em desenvolvimento e refinamento visual responsivo.

---
