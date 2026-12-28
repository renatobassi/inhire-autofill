# Resposta a incidentes de segurança e privacidade

A extensão InHire Autofill é 100% local. O perfil fica em `chrome.storage.local`, neste Chrome. Não há backend, conta nem servidor do autor. O site público (`index.html` e `privacy.html`) é estático.

Contato de privacidade: [renatodbassi@gmail.com](mailto:renatodbassi@gmail.com), o mesmo e-mail da ficha na Chrome Web Store.

## O que conta como incidente relevante

- Código ou pacote da extensão alterado sem autorização, ou publicação indevida na loja.
- Falha que exponha o perfil local a outra origem, a outra extensão ou a um script da página.
- Vazamento, perda ou uso indevido de dados pessoais, inclusive os dados sensíveis de diversidade.
- Comprometimento da conta de desenvolvedor, do repositório ou do site da política.

Um perfil que a própria pessoa apaga, ou dados que ela envia ao formulário do InHire, não é incidente desta extensão.

## Contenção e investigação

1. Registrar data, hora, quem detectou e o que foi observado. Não copiar perfis de usuários.
2. Se a conta da loja, o GitHub ou o site estiver em risco, trocar senha, revogar sessões e tokens, e pausar novas publicações.
3. Se a versão publicada puder causar dano, retirar ou substituir o item na Chrome Web Store e avisar no repositório.
4. Reproduzir o problema só com dados fictícios, neste ambiente. Comparar o pacote publicado com o código da `main`.
5. Corrigir em branch, abrir PR contra a `main` e publicar a versão corrigida.
6. Guardar o registro do incidente, a causa, o impacto e o que foi feito. Sem dados pessoais de candidatos.

## Atualização na Chrome Web Store

1. Gerar o ZIP a partir do código corrigido na `main`.
2. Enviar a nova versão no [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole), item `mfhnebhmjainjpakfjbhhmjikngkigkp`.
3. Atualizar a ficha e `https://inhire-autofill.vercel.app/privacy.html` se o texto público mudar.
4. Confirmar que a loja já oferece a versão nova.

## Notificação

Se o incidente puder acarretar risco ou dano relevante aos titulares, comunicar a ANPD e as pessoas afetadas em até **3 dias úteis** a partir do conhecimento do fato.

A comunicação diz, em linguagem simples: o que ocorreu, quais dados podem ter sido afetados, o risco, o que já foi feito e o contato `renatodbassi@gmail.com`. Como não há cadastro nem servidor, o aviso às pessoas usa a ficha da loja, o site e o repositório, salvo se houver outro canal já conhecido.

Incidente sem risco relevante fica só no registro interno, com a justificativa.
