---
version: "alpha"
name: "Scandinavian Design"
description: "北欧设计：，主色 #000000，标题字体 Inter Variable。"
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
typography:
  h1:
    fontFamily: Inter Variable
    fontSize: 2.5rem
    fontWeight: 600
  body-md:
    fontFamily: Inter Variable
    fontSize: 1.0625rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    color: "#FFFFFF"
    borderRadius: "8px"
    padding: "12px 24px"
---

# 北欧设计 · Scandinavian Design

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #FFFFFF |  |

## 字体

字体族：Inter Variable

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 600 |  |  |  |
| body-md | 1.0625rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: max-width ~1200px, margens 24px mobile / 40–64px desktop.
- Spacing rhythm: base 8px (ajustes de 4px). Transições entre capítulos: 96–144px desktop / 64–96px mobile.
- Capítulos, não cards: páginas longas como sequência de capítulos espaçosos com uma ideia cada — heading conciso, explicação curta, 3–4 resumos de features, uma visual dominante. Alternar fills rgb(0 0 0 / 4%) para ritmo.
- Divisórias raras: espaço antes de linha; ~1 regra por viewport; nunca dividir par imagem-legenda ou label-campo; linhas verticais de grid multi-coluna são mantidas.
- Radii: 6–12px, consistentes por tipo de componente; pills só como família distinta de tags/filtros.

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 |  |  |  | 12px 24px |  |  |

## 特效

- Transições quietas < 300ms; ease-out em entradas, ease-in-out em movimento on-screen, ease em cor/hover.
- Sem animação de entrada a partir de scale(0); usar scale(0.95–0.98) + opacidade.
- Respeitar prefers-reduced-motion; hover-motion apenas com (hover: hover) and (pointer: fine).
- Proibidos: gradientes decorativos, texturas, glows, sombras grandes, emoji como iconografia.

## 其他参数

- rgb(0 0 0 / 64%) — Tinta secundária (texto de apoio)
- rgb(0 0 0 / 44–56%) — Tinta terciária (metadados opcionais
- rgb(0 0 0 / 10%) — Bordas e separadores
- rgb(0 0 0 / 5%) — Hover; rgb(0 0 0 / 9%) — Pressed/selected
- rgb(0 0 0 / 44%) — Scrim sobre conteúdo
- Body: Inter Variable — 16–18px, weight 400, line-height 1.5–1.6, tracking neutro, medida 55–68 caracteres.
- Máximo 3–4 estilos de texto por tela editorial (6 em telas densas)
