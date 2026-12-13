# 🌍 LocalizationForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/localizationforge/actions/workflows/ci.yml/badge.svg)

**Editor de localização e tradução para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. Monte as **chaves de texto** do seu jogo (`menu.jogar`, `dialogo.saudacao`…) com **contexto para o tradutor**, texto-fonte em pt-BR e traduções por idioma (en, es, fr, de, ja + códigos customizados), com **variáveis** `{nome}`/`{quantidade}`, **pluralização** (formas one/other), **QA automático**, **cobertura por idioma**, **pseudo-localização** para testar layout e **pré-visualização em caixa de diálogo** com a Lia.

👉 **Use agora:** https://allyxzs.github.io/localizationforge/

![Demonstração: o exemplo Textos de Aurel — tabela de chaves, prévia em inglês, pseudo-localização com plural e o painel de cobertura/QA com os problemas do francês](assets/demo.gif)

## Capturas

![Tabela de chaves do exemplo: 18 chaves com fonte em pt-BR e selos por idioma — en/es ok, fr com problemas e faltando](assets/print-chaves.png)

![Cobertura e QA: pt/en/es 100%, fr 83,3% traduzido e 38,9% sem problemas, com a lista dos 11 problemas plantados](assets/print-qa.png)

![Pré-visualização em espanhol: caixa de diálogo da Lia com o plural aplicado — 5 cristales recogidos — e botões do menu em espanhol na HUD](assets/print-previa.png)

## Como usar

1. **Comece pelo exemplo** — a página abre com **“Textos de Aurel”**, um conjunto genérico de **18 chaves** (exemplo para brincar sem medo, **não é cânone** de nenhum jogo): pt-BR (fonte), inglês e espanhol completos e **francês parcial com 11 problemas plantados** para o QA mostrar o que sabe fazer.
2. **Edite as chaves** 🔑 — crie, edite, duplique e exclua chaves: nome, **contexto/nota**, fonte e uma tradução por idioma. Ligue o **plural** numa chave para editar as formas **one/other** de cada idioma. Adicione idiomas pelo código (**de**, **ja** ou qualquer código customizado). Busque por texto, filtre por **prefixo** (`menu.`), **só faltando** ou **só com problema**.
3. **Confira cobertura e QA** 📊 — barras de **% traduzido** e **% sem problemas** por idioma e a lista de problemas **clicável** (clique e o editor abre na chave certa).
4. **Veja na caixa de diálogo** 💬 — troque chave, idioma, valores das variáveis e quantidade: o **plural é aplicado na hora**, os botões do menu na HUD mudam junto e, se a tradução faltar, a prévia cai para a fonte e avisa. Teste também a **pseudo-localização** (`[!! Jógár ···· !!]`), que acentua e expande a fonte em ~40% para você descobrir onde o layout quebra antes do tradutor chegar.
5. **Exporte e importe** ⬇ — **JSON por idioma** (`{chave: texto}`), **CSV** (chave, contexto, fonte, idiomas…), **PO simples** (msgid/msgstr) e o **JSON do projeto** para guardar/compartilhar. Importar JSON de idioma **mescla** (atualiza as existentes, cria as novas). O conjunto fica salvo automaticamente no navegador e dá para guardar versões na **biblioteca**.

## Pluralização e QA

**Regras de plural (simplificadas, formas one/other):**

| Idiomas | `one` quando… | `other` quando… |
|---|---|---|
| pt, en, es, de e códigos customizados | quantidade = 1 | qualquer outra |
| fr | quantidade = 0 ou 1 | 2 ou mais |
| ja (e zh, ko, vi, th) | nunca | sempre |

**O QA automático confere**, para cada tradução contra a fonte: tradução **faltando/vazia**, forma de **plural faltando**, **variáveis divergentes** (faltando ou sobrando), **comprimento suspeito** (>180% ou <30% da fonte), **pontuação final divergente**, **espaços duplos ou nas pontas**, **placeholder malformado** (`{en bois`) e **chave duplicada**. No exemplo, o francês tem exatamente **11 problemas**: 2 faltando, 2 de espaços, 1 variável faltando, 1 sobrando, 1 plural faltando, 1 pontuação, 1 comprimento longo (319%), 1 curto (23%) e 1 placeholder malformado — cobertura fr: **15/18 (83,3%) traduzido, 7/18 (38,9%) sem problemas**.

API pública para usar/depurar no console: `window.LocalizationForge = { state(), getSet(), setSet(set), loadPreset(), qa(), coverage(), plural(codigo, n), pseudo(texto), exportLangJSON(codigo), exportCSV(), exportPO(codigo), exportProject(), importProject(texto), importLangJSON(codigo, texto), addLanguage(codigo, nome), selectKey(chave), setPreview({key, lang, qty, vars}), previewText(), version: "1.0.0" }`.

## Formatos de exportação

- **JSON do idioma**: `{ "menu.jogar": "Play", … }`. Chave com plural vira duas entradas: `missao.coletar.one` e `missao.coletar.other` (o import reconhece e mescla de volta).
- **CSV**: `chave,contexto,fonte (pt-BR),en,es,fr` — plural em duas linhas (`.one`/`.other`), com aspas escapadas.
- **PO simples**: `msgctxt` com a chave, comentário `#.` com o contexto, `msgid`/`msgstr`; plural com `msgid_plural` e `msgstr[0]`/`msgstr[1]`.
- **JSON do projeto** (formato próprio, validado no import):

```json
{ "app": "localizationforge", "version": 1, "name": "Textos de Aurel",
  "languages": [ { "code": "en", "label": "Inglês" } ],
  "entries": [ { "key": "menu.jogar", "context": "Botão principal", "plural": false,
                 "source": "Jogar", "translations": { "en": "Play" } } ] }
```

Importações inválidas são **recusadas sem trocar o conjunto atual**: JSON de outro app, arquivo que não é JSON, **chave duplicada** (no projeto ou no JSON de idioma), idioma duplicado e valores que não são texto.

## Limites honestos

- **Regras de plural simplificadas**: só as formas `one`/`other` com as regras da tabela acima — sem as categorias completas do CLDR (`few`, `many`… de russo, árabe etc.) e sem gênero/declinação.
- **Sem tradução automática**: o LocalizationForge organiza, confere e exporta — quem traduz é você (ou seu tradutor). A pseudo-localização é só um teste de layout, não uma tradução.
- **PO simples**: gera/lê o essencial (msgctxt/msgid/msgstr e plural de 2 formas), sem cabeçalhos completos de Plural-Forms nem comentários de referência de arquivo.
- **Formato JSON próprio** do projeto; para a engine, use o JSON por idioma, o CSV ou o PO.
- **Biblioteca e autosave só neste navegador** (localStorage) — exporte o JSON do projeto para guardar/compartilhar de verdade.
- O conjunto **“Textos de Aurel” é um exemplo genérico, não-cânone**, feito só para demonstrar os recursos (inclusive os problemas plantados no francês).

---

Feito com 💜 pela família Forge — arquivo único `index.html`, zero dependências.
