# Mundo das Descobertas — MVP

Jogo educativo de aventura para tablet, protagonizado pela princesa Marina e seu mascote Pipo.

![alt text](image.png)

## Requisitos

- Node.js 20.19+ ou 22.12+
- npm
- Angular CLI 20 (opcional; o script usa o CLI local após instalar)

## Executar

```bash
npm install
npm start
```

Abra `http://localhost:4200`.

## Áudio e uso offline

- Os controles de áudio no cabeçalho ativam ou desativam narração e efeitos separadamente. A narração usa a voz `pt-BR` disponível no dispositivo; a atividade oferece o botão “Ouvir instrução”. Efeitos curtos são sintetizados pelo navegador e não exigem arquivos de som.
- O manifesto e o Service Worker ficam em `public/`. O navegador registra o worker em `localhost` ou em uma origem HTTPS. Depois da primeira visita com conexão, a interface e os assets carregados ficam disponíveis no cache para abrir offline.
- A instalação e a disponibilidade offline devem ser conferidas no navegador/dispositivo de destino depois de servir o build em `localhost` ou HTTPS.

## Gerar build

```bash
npm run build
```

## Regras de jogo implementadas

- Sábado é sempre bloqueado.
- Domingo a sexta são dias de funcionamento.
- Uma missão por vez, em ordem sequencial.
- A missão só avança após conclusão.
- Ao concluir uma missão, o restante do dia fica bloqueado.
- Se sair antes de concluir, a atividade atual fica salva e pode ser retomada em outro dia permitido.
- Se não jogar em um dia, a missão continua disponível no próximo dia permitido.
- Progresso salvo em `localStorage`.

## Observações importantes

1. O projeto é um MVP front-end. O bloqueio diário é uma regra de experiência familiar, não um controle inviolável: limpar os dados do navegador ou alterar o relógio do dispositivo pode contornar o limite.
2. O sábado é calculado pelo calendário local do dispositivo. Para garantir o fuso horário de forma centralizada e impedir adulteração, será necessário um backend.
3. Os desenhos de Marina e Pipo nesta primeira versão são placeholders em CSS/emoji. Devem ser substituídos por ilustrações originais consistentes antes de uma versão final.
4. O MVP não contém áudio ainda. A estrutura visual já reserva espaço para incorporar narração e efeitos sonoros.
5. A tipografia é carregada do Google Fonts. Para funcionamento totalmente offline, baixe e hospede a fonte localmente.

## Fluxo de telas

- `/` — início e status diário
- `/map` — mapa e sequência de missões
- `/adventure` — atividade atual
- `/closed` — aviso de sábado

## Próximas melhorias recomendadas

- Ilustrações finais de Marina e Pipo.
- Narração em português brasileiro.
- PWA com cache de arquivos e instalação na tela inicial.
- Painel dos pais com progresso por habilidade.
- Mais missões e regiões.
- Testes automatizados para virada de dia, sábado e retomada.

### Painel dos pais

- A rota `/parents` pede uma conta parental e volta a bloquear o painel quando se navega para fora dele.
- O hist�rico � criado no momento da conclus�o da miss�o; os dados antigos s�o preservados e n�o recebem eventos hist�ricos inventados.
- Tentativas e acertos por habilidade passam a ser registrados a partir desta vers�o. O resumo n�o reconstr�i desempenho anterior que n�o era armazenado.
- O tempo de uso � contado enquanto a p�gina permanece vis�vel, salvo localmente e limitado a 60 segundos por grava��o para n�o inflar per�odos de suspens�o do dispositivo.
- A barreira parental � uma prote��o de navega��o em cliente local, n�o autentica��o forte: os dados e o c�digo continuam no dispositivo.
