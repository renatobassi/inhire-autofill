# InHire Autofill

Extensão Chrome (Manifest V3) que guarda um perfil neste navegador e preenche as etapas Information e Diversity das vagas em `*.inhire.app` quando a pessoa pede.

Publicada na Chrome Web Store em 02/10/2026 (v0.2.3): [InHire Autofill](https://chromewebstore.google.com/detail/inhire-autofill/mfhnebhmjainjpakfjbhhmjikngkigkp). Site: [https://inhire-autofill.vercel.app/](https://inhire-autofill.vercel.app/).

O comportamento fechado está em [docs/PRD.md](docs/PRD.md). Este arquivo é a porta de entrada do repositório.

## Para quem é

Quem se candidata no próprio Chrome e repete os mesmos campos em cada vaga do InHire.

## O que entra

- Perfil salvo só neste Chrome, depois de confirmar que nada é enviado a um servidor.
- Preenchimento só no clique: botão flutuante na página ou botão no popup.
- Etapas Information e Diversity, inclusive o currículo PDF ou DOCX salvo no perfil. O aceite da privacidade da vaga e o envio do formulário ficam de fora.

## Como instalar

1. Abra a [ficha na Chrome Web Store](https://chromewebstore.google.com/detail/inhire-autofill/mfhnebhmjainjpakfjbhhmjikngkigkp) e instale a extensão.
2. Abra as opções da extensão, preencha o perfil e confirme o aviso de dados locais.
3. Abra uma vaga em `https://*.inhire.app` e clique em preencher.
4. Confira os campos antes de enviar a candidatura. A extensão não envia o formulário.

## Uso local e desenvolvimento

1. Em `chrome://extensions`, ativar o modo do desenvolvedor.
2. Carregar sem compactação e escolher esta pasta.
3. Seguir os mesmos passos de perfil e preenchimento acima.

## Privacidade

O perfil fica em `chrome.storage.local`. A extensão não envia esses dados a um servidor. O cadastro só salva depois da confirmação de que nada é enviado a um servidor. O texto público está em [privacy.html](privacy.html) e em [https://inhire-autofill.vercel.app/privacy.html](https://inhire-autofill.vercel.app/privacy.html).

## Chrome Web Store

Publicada. ID `mfhnebhmjainjpakfjbhhmjikngkigkp`. O print de 1280×800 está em [store/screenshot-como-funciona.jpg](store/screenshot-como-funciona.jpg). O texto para atualizar a ficha está em [store/chrome-web-store-listing.md](store/chrome-web-store-listing.md).

![Cadastro do perfil e o preenchimento na vaga](store/screenshot-como-funciona.jpg)

## Documentação

| Documento | Papel |
| --- | --- |
| [docs/PRD.md](docs/PRD.md) | Requisitos, escopo, fluxo, critérios de liberação e decisões |
| [docs/BACKLOG.md](docs/BACKLOG.md) | O que ainda está aberto |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Branch, pull request e o que atualizar antes do merge |
| [docs/SEO.md](docs/SEO.md) | O que do checklist de Product SEO se aplica a este produto |
| [docs/features/site-landing.md](docs/features/site-landing.md) | Site público da extensão |
| [privacy.html](privacy.html) | Política de privacidade |
| [index.html](index.html) | Página inicial do site |

## Repositório

Não há commit direto na `main`. O fluxo está em [docs/WORKFLOW.md](docs/WORKFLOW.md).

Não há licença open source publicada. Até existir um arquivo `LICENSE`, o código permanece com todos os direitos reservados.
