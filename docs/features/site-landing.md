# Feature: Site da extensão

PRD da fatia. Preencher via processo [prd-feature](../processes/prd-feature.md). Status **pronto para build** é o gate de código.

- Status: pronto para build
- Dono: quem mantém a extensão
- Páginas: `index.html`, `privacy.html`
- Processos:

## Problema

Quem chega pelo repositório ou pela ficha da loja não encontra uma página pública que explique o produto. A raiz de `https://inhire-autofill.vercel.app/` responde 404. A política já está em `/privacy.html`.

## Quem usa e casos de uso

Pessoa que se candidata em `*.inhire.app` e quer instalar a extensão ou ler a política.

1. Abre o site, lê o que a extensão faz e instala pela Chrome Web Store.
2. Abre a política de privacidade a partir do site, das opções ou da ficha.

## Como é hoje

A extensão já está na Chrome Web Store (v0.2.3, 02/10/2026). A política já tem URL pública. A raiz do site na Vercel não tem página.

## Solução

Uma página inicial em HTML e CSS, em pt-BR, que explica o preenchimento, o armazenamento local e leva à instalação na loja.

## Sucesso

- A raiz do site mostra a página, o botão da loja e o link da política.
- A política continua no mesmo endereço, com canonical e Open Graph da URL pública.

## Requisitos

| ID | Pri | Requisito | Restrição |
|---|---|---|---|
| R1 | P0 | Página inicial em pt-BR com o que a extensão faz | Information, Diversity, currículo PDF/DOCX, só no clique, sem enviar o formulário |
| R2 | P0 | Destaque de privacidade | Dados em `chrome.storage.local`, sem servidor |
| R3 | P0 | CTA para a ficha da Chrome Web Store | URL `https://chromewebstore.google.com/detail/inhire-autofill/mfhnebhmjainjpakfjbhhmjikngkigkp` |
| R4 | P0 | Preview e links | `store/screenshot-como-funciona.jpg`, `/privacy.html` e o repositório GitHub |
| R5 | P0 | SEO básico em `index.html` e `privacy.html` | `lang="pt-BR"`, título, meta description, canonical em `https://inhire-autofill.vercel.app/`, Open Graph |
| R6 | P0 | Publicação no `vercel.json` atual | HTML e CSS puros, sem npm, bundler ou dependência |

## Fora de escopo (v1)

- Conta, analytics, formulário de contato e mudança no comportamento da extensão.
- Atualizar a ficha no dashboard da loja. O texto pronto fica em `store/chrome-web-store-listing.md`.

## Aceite

- Dado o site publicado, Quando a pessoa abre `https://inhire-autofill.vercel.app/`, Então vê a página em pt-BR, o CTA da loja, o preview e os links da política e do GitHub.
- Dado `privacy.html`, Quando a página é lida, Então tem `lang="pt-BR"`, título, meta description, canonical e Open Graph com a URL pública.

## Dados e regras

Sem dado novo. Sem permissão nova. Sem alteração em `src/`.

## Testes

- Arquivos: `index.html`, `privacy.html`
- Cenários cobertos: página inicial abre; CTA aponta para a loja; política e GitHub estão ligados; tags de SEO presentes.

## Histórico

- 2026-12-28: criado a partir do pedido de site público, com a extensão já publicada e a política já em `/privacy.html`.
