# Mundo das Descobertas - MVP

Jogo educativo de aventura para tablet, protagonizado pela princesa Marina e seu mascote Pipo.

<img width="1347" height="527" alt="image" src="https://github.com/user-attachments/assets/4607779b-14e5-4963-a7a5-3692fb7fc6e9" />


## Requisitos

- Node.js 20.19+ ou 22.12+
- npm
- Angular CLI 20 (opcional; o script usa o CLI local apÃ³s instalar)

## Executar

```bash
npm install
npm start
```

Abra `http://localhost:4200`.

## Ãudio e uso offline

- Os controles de Ã¡udio no cabeÃ§alho ativam ou desativam narraÃ§Ã£o e efeitos separadamente. A narraÃ§Ã£o usa a voz `pt-BR` disponÃ­vel no dispositivo; a atividade oferece o botÃ£o â€œOuvir instruÃ§Ã£oâ€. Efeitos curtos sÃ£o sintetizados pelo navegador e nÃ£o exigem arquivos de som.
- O manifesto e o Service Worker ficam em `public/`. O navegador registra o worker em `localhost` ou em uma origem HTTPS. Depois da primeira visita com conexÃ£o, a interface e os assets carregados ficam disponÃ­veis no cache para abrir offline.
- A instalaÃ§Ã£o e a disponibilidade offline devem ser conferidas no navegador/dispositivo de destino depois de servir o build em `localhost` ou HTTPS.

## Gerar build

```bash
npm run build
```

## Regras de jogo implementadas

- SÃ¡bado Ã© sempre bloqueado.
- Domingo a sexta sÃ£o dias de funcionamento.
- Uma missÃ£o por vez, em ordem sequencial.
- A missÃ£o sÃ³ avanÃ§a apÃ³s conclusÃ£o.
- Ao concluir uma missÃ£o, o restante do dia fica bloqueado.
- Se sair antes de concluir, a atividade atual fica salva e pode ser retomada em outro dia permitido.
- Se nÃ£o jogar em um dia, a missÃ£o continua disponÃ­vel no prÃ³ximo dia permitido.
- Progresso salvo em `localStorage`.

## ObservaÃ§Ãµes importantes

1. O projeto Ã© um MVP front-end. O bloqueio diÃ¡rio Ã© uma regra de experiÃªncia familiar, nÃ£o um controle inviolÃ¡vel: limpar os dados do navegador ou alterar o relÃ³gio do dispositivo pode contornar o limite.
2. O sÃ¡bado Ã© calculado pelo calendÃ¡rio local do dispositivo. Para garantir o fuso horÃ¡rio de forma centralizada e impedir adulteraÃ§Ã£o, serÃ¡ necessÃ¡rio um backend.
3. Os desenhos de Marina e Pipo nesta primeira versÃ£o sÃ£o placeholders em CSS/emoji. Devem ser substituÃ­dos por ilustraÃ§Ãµes originais consistentes antes de uma versÃ£o final.
4. O MVP nÃ£o contÃ©m Ã¡udio ainda. A estrutura visual jÃ¡ reserva espaÃ§o para incorporar narraÃ§Ã£o e efeitos sonoros.
5. A tipografia Ã© carregada do Google Fonts. Para funcionamento totalmente offline, baixe e hospede a fonte localmente.

## Fluxo de telas

- `/` â€” inÃ­cio e status diÃ¡rio
- `/map` â€” mapa e sequÃªncia de missÃµes
- `/adventure` â€” atividade atual
- `/closed` â€” aviso de sÃ¡bado

## PrÃ³ximas melhorias recomendadas

- IlustraÃ§Ãµes finais de Marina e Pipo.
- NarraÃ§Ã£o em portuguÃªs brasileiro.
- PWA com cache de arquivos e instalaÃ§Ã£o na tela inicial.
- Painel dos pais com progresso por habilidade.
- Mais missÃµes e regiÃµes.
- Testes automatizados para virada de dia, sÃ¡bado e retomada.

### Painel dos pais

- A rota `/parents` pede uma conta parental e volta a bloquear o painel quando se navega para fora dele.
- O histórico é criado no momento da conclusão da missão; os dados antigos são preservados e não recebem eventos históricos inventados.
- Tentativas e acertos por habilidade passam a ser registrados a partir desta versão. O resumo não reconstrói desempenho anterior que não era armazenado.
- O tempo de uso é contado enquanto a página permanece visível, salvo localmente e limitado a 60 segundos por gravação para não inflar períodos de suspensão do dispositivo.
- A barreira parental é uma proteção de navegação em cliente local, não autenticação forte: os dados e o código continuam no dispositivo.
