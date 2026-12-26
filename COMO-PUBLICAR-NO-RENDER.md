# MOTO TURBO 3D - Publicacao no Render

Este pacote contem a versao 22 do jogo web, com servidor Node.js e WebSocket.

## Publicar

1. Crie um repositorio GitHub e envie os arquivos deste ZIP **na raiz** do repositorio (nao envie apenas o ZIP).
2. Entre no painel do Render e escolha **New > Blueprint**; conecte seu repositorio GitHub.
3. O Render deve identificar `render.yaml`. Revise o nome e plano e confirme a criacao do servico.
4. Aguarde o build e a inicializacao. Abra a URL HTTPS fornecida pelo Render.
5. No celular, abra a URL em navegador compativel com WebGL. Use o modo horizontal.
6. Para experimentar o modo Online, abra o mesmo endereco em dois dispositivos, clique em **Online** e use o mesmo nome de sala.

## Configuracao alternativa sem Blueprint

Crie um **Web Service** Node no Render, conecte o repositorio e configure:
- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/`
- O servidor usa `process.env.PORT`, fornecida pelo Render.

## Testar localmente

```sh
npm install
npm start
```

Abra `http://localhost:3000` no computador. Para testar no celular pela mesma rede Wi-Fi, abra o IP local do computador na porta 3000.

## Limitacoes importantes

- O multiplayer da versao 22 e demonstrativo: as posicoes sao transmitidas, mas as regras de corrida e os resultados nao sao sincronizados integralmente entre os participantes.
- O servidor mantem salas em memoria. Reinicios apagam os dados das salas e desconectam os jogadores.
- No plano gratuito, o servico pode ficar inativo quando nao ha uso, causando demora ao reabrir e interrupcoes.
- Os graficos 3D dependem da biblioteca Three.js carregada pela internet.
- A publicacao exige uma conta Render e um repositorio GitHub do usuario; este pacote nao esta publicado automaticamente.
