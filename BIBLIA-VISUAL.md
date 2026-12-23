# Bíblia visual — Mundo das Descobertas

Referência de direção de arte e consistência para o jogo. Os assets finais de Marina e Pipo serão fornecidos separadamente; até lá, usar somente placeholders identificados.

## Direção de arte

Fantasia infantil em estilo 3D cartoon, acolhedora e luminosa. Cenários mágicos, cores suaves e alegres, formas arredondadas e leitura clara em tablets, especialmente em paisagem. A interface deve dar prioridade ao conteúdo e aos alvos de toque grandes. Evitar realismo, sombras ameaçadoras, excesso de detalhe ou elementos que disputem atenção com instruções e atividades.

## Personagens oficiais

### Marina

- Princesa e exploradora criança, curiosa, gentil e confiante.
- Cabelo loiro escuro. O corte, comprimento, textura e penteado devem seguir o asset de referência oficial quando fornecido; não inventar variações entre telas.
- Vestido rosa e pequena tiara dourada, constantes em todas as aparições.
- Rosto, proporções, tom de pele, olhos, calçados e demais detalhes ficam definidos pela referência oficial. Não inferir esses traços a partir do placeholder atual.
- Variar pose e expressão conforme a ação, preservando rosto, cabelo, roupa, tiara e proporções.

### Pipo

- Mascote mágico e companheiro de Marina.
- Espécie, forma, cores, acessórios, proporções e traços serão definidos pela referência oficial fornecida.
- Não consolidar emoji ou desenho provisório como aparência canônica.
- Manter escala relativa, silhueta e detalhes iguais em todas as telas após aprovação do asset de referência.

## Paleta e tipografia

Paleta atual da interface, a preservar e ajustar com os assets oficiais:

| Uso | Nome | Hex |
|---|---|---|
| Rosa principal | Rosa pétala | `#E985AD` |
| Ênfase rosa | Rosa framboesa | `#C95F91` |
| Fundo suave | Rosa névoa | `#FFF0F6` |
| Magia | Lavanda | `#7865A8` |
| Texto principal | Ameixa escura | `#44384B` |
| Texto auxiliar | Malva acinzentado | `#817789` |
| Fundo quente | Creme | `#FFFAF5` |
| Natureza e sucesso | Verde folha | `#77AE8B` |
| Tiara e detalhes mágicos | Mel dourado | `#E5B74E` |

Fonte: Nunito, com fallback `system-ui, sans-serif`. Títulos em peso 800–900; instruções e textos em peso 400–700, com tamanho e espaçamento confortáveis. Manter contraste adequado e comunicar estados com texto e forma além da cor.

## Cenários e iluminação

- Fantasia 3D cartoon com luz difusa, quente e clara; sombras macias e contraste moderado.
- Usar cenários mágicos alegres, com camadas e formas simples para separar plano de fundo, personagens e objetos interativos.
- A região pode ter paleta complementar própria, sem perder a unidade geral do jogo.
- Brilhos mágicos devem ser discretos e nunca esconder personagens, textos ou pistas.

## Componentes visuais

- Botões grandes e fáceis de tocar, com rótulos claros e estados visíveis.
- Cartões e painéis com cantos arredondados, áreas de respiro e fundo de alto contraste com o texto.
- Layout prioritário para tablet em orientação paisagem; reorganizar conteúdo em telas estreitas sem reduzir áreas de toque.
- Animações, quando adicionadas, devem ser breves, suaves e não bloquear interação.

## Consistência e tom

1. Usar os mesmos assets de referência aprovados para todas as aparições de Marina e Pipo.
2. Não alterar identidade, figurino base, rosto, cores ou proporções para variar uma cena.
3. Não criar caminhos ou referências de arquivo antes de o asset correspondente existir.
4. Enquanto os assets não forem fornecidos, identificar claramente o placeholder na interface e na documentação.
5. Usar linguagem positiva e incentivadora. Erros orientam uma nova tentativa sem punição ou constrangimento.
6. Não incluir anúncios, compras ou links externos acessíveis à criança.
7. Manter a paleta, hierarquia tipográfica, cantos e iluminação coerentes entre todas as telas.

## Assets

Os arquivos fornecidos devem ser organizados em `public/assets/characters/marina/`, `public/assets/characters/pipo/`, `public/assets/worlds/` e `public/assets/ui/`. Usar nomes descritivos em minúsculas, separados por hífen, e preservar os arquivos originais. A configuração atual do Angular já copia `public/` para a saída de build.

## Estado atual e pendências

O projeto ainda usa uma figura CSS provisória para Marina e emojis para Pipo. Nenhum asset final foi recebido. A ficha oficial visual completa, incluindo detalhes físicos ainda não informados, dependerá das referências fornecidas. Quando recebidas, registrar nomes dos arquivos, dimensões, formato, transparência e usos previstos antes de substituir os placeholders.
