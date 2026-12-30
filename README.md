# Herdeiros de Thalor

*(antes chamado SummonWrights e Xeque-Mago)*

Batalhas por turnos em **campo aberto**, com criaturas de fantasia. Você voa sobre o mapa-múndi, escolhe um lugar,
monta um time de até **8 criaturas** e um **baralho de 19 cartas**, e luta ali mesmo contra o computador. Cada lado
defende uma **orbe de invocação**: vence quem quebrar a do outro ou derrotar todas as criaturas dele. Não há casas no chão: cada criatura anda para onde
quiser dentro do alcance dela, e os golpes pegam uma **área**.

![Mapa-múndi](imagens/v010_02_mapa.jpg)

## Baixar e jogar (Windows)

1. Abra a aba **[Releases](../../releases/latest)** e baixe `HerdeirosDeThalor-v0.14-windows.zip`.
2. Extraia o zip numa pasta.
3. Abra o `HerdeirosDeThalor.exe`. Os dois arquivos (`.exe` e `.pck`) precisam ficar na mesma pasta.

Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**
(o jogo ainda não é assinado digitalmente).

Requisitos: Windows 10 ou 11 (64 bits) e placa de vídeo com Vulkan.
Se o jogo pesar no seu PC, vá em **Opções** e escolha a qualidade **Baixa** ou **Média**.

## Baixar e jogar (Linux, em teste)

1. Na mesma aba **[Releases](../../releases/latest)**, baixe `HerdeirosDeThalor-v0.14-linux.zip` e extraia.
2. Abra um terminal na pasta extraída e rode:

   ```bash
   chmod +x HerdeirosDeThalor.x86_64
   ./HerdeirosDeThalor.x86_64
   ```

   O arquivo `.pck` precisa ficar na mesma pasta.

É a **primeira versão para Linux**. Ela abriu e rodou no Ubuntu 24.04, mas ainda não foi testada com placa de vídeo.
Se algo sair errado, conte na aba [Issues](../../issues) qual é a sua distribuição e a sua placa.

Requisitos: Linux de 64 bits (x86_64) e placa de vídeo com Vulkan.

## Novo na v0.14

- **Campanha, capítulo 1.** Você sai de casa, atravessa a Capital a pé, escolhe uma das quatro guildas, treina e parte
  para a primeira missão. Os textos e os personagens da cidade ainda são provisórios.
- **A Capital para andar por dentro**, em vista isométrica: rua de paralelepípedos em 3D, grama que balança com o vento,
  árvores, gente, pombos e fumaça nas chaminés.
- **O mapa-múndi tem névoa.** Você só vê os lugares por onde já passou.
- **A orbe anda (teste).** Ela agora flutua, e você pode levá-la pelo campo: cada 3 m custam 1 de mana. As criaturas e
  construções nascem em volta de onde ela estiver, mas ela fica mais exposta. Dá para desligar em **Opções → Orbe**.
- **Dois jeitos de vencer:** quebrar a orbe inimiga ou derrotar todas as criaturas do adversário. A orbe agora tem 16 de vida.
- **Treino novo**, no campo ao lado da Guilda, com bonecos de palha. Também dá para testar qualquer carta.
- **Clique duplo** não escolhe mais dois botões de uma vez.

![A Grande Guilda](imagens/v014_02_guilda.jpg)

![A escolha da guilda](imagens/v014_03_guildas.jpg)

![A praça da Capital](imagens/v014_06_praca.jpg)

![Movendo a orbe: a distância, o preço e até onde daria para invocar](imagens/v014_05_orbe.jpg)

![O campo de treino](imagens/v014_04_treino.jpg)

![A lista com a ordem dos ataques, à esquerda](imagens/v013_01_ordem.jpg)

![Planejando o turno: as sombras mostram onde cada criatura vai parar](imagens/v012_03_ordens.jpg)

![As cartas](imagens/v012_08_cartas.jpg)

![Montar o baralho](imagens/v012_04_baralho.jpg)

## Como se joga

1. Comece pela **Campanha**. Ou, no **Mapa-Mundi**, clique num lugar e em **Travar batalha**. A **Batalha Rápida**, no menu, vai direto para a luta.
2. **Monte o time**: até 8 criaturas, e pode repetir. O computador entra com um time sorteado, que você pode trocar.
3. **Ponha até 4 criaturas** em volta da sua esfera e clique em **Começar a luta**.
4. No seu turno, cada criatura pode **andar** uma vez e usar **um golpe**, na ordem que você quiser. Uma
   sombra mostra onde ela vai parar, e o botão direito desfaz. Você também pode
   **invocar** (tecla Q), usar até **3 cartas** (tecla E) e **mover a orbe** (tecla R), pagando com mana.
5. Clique em **Executar ordens** (ou aperte Espaço): todas andam juntas e depois os golpes saem na ordem que você
   escolheu na lista **Ordem dos ataques**.
6. Vence quem **quebrar a orbe** do outro ou **derrotar todas as criaturas** dele. A partir da rodada 15 as duas começam a rachar sozinhas.

![Montar o time](imagens/v012_02_time.jpg)

- **Mana.** São 4 no começo e mais 3 por turno, até 10.
- **Energia.** Cada golpe gasta energia, e cada criatura recupera 3 no começo do seu turno.
- **Área.** O golpe aparece no chão antes de confirmar: um cone à frente, um círculo em volta ou um ponto longe.
- **Chance de acertar.** Aparece em cima de cada alvo. Pelas costas é +20%, pelo lado +10%, e no fim do alcance do
  golpe é -10%. Às vezes sai um crítico, com 50% a mais de dano.
- **Terreno.** Brasa, veneno e espinhos ferem quem fica em cima; a areia atrapalha a mira; muros barram a
  passagem e todos os ataques.

## Personagens

| Personagem | Classe | Vida | Anda | Golpes |
|---|---|---|---|---|
| Minotauro | Tanque | 14 | 4 m | Chifrada, Pisão, Balanço de Machado, Giro de Machado, Golpe Preciso |
| Golem de Lava | Tanque | 18 | 2,5 m | Soco de Lava, Fragmentação Vulcânica, Armadura de Obsidiana, Território Vulcânico, Muro de Obsidiana |
| Yeti | Tanque | 16 | 3,5 m | Bola de Neve, Temperatura Congelante, Soco Forte, Muro de Gelo, Rugido Gélido |
| Golem | Tanque | 18 | 4 m | Pisão, Soco Forte, Soco Energizado, Pancada de Espinhos, Parede de Pedra |
| Sapo | Tanque | 11 | 3,5 m | Golpe de Lança, Cuspe de Lama, Escudada, Salto Preciso, Restauração |
| Lobo Sombrio | Assassino | 9 | 5,5 m | Bote, Rasgar, Garras Giratórias, Espreitar, Uivo da Matilha |
| Salamandra | Assassino | 9 | 6 m | Bola de Fogo, Cauda Ardente, Chão Escaldante, Salto Ígneo, Aumento de Temperatura |
| Verme das Dunas | Assassino | 9 | 6 m | Mordida, Mergulho, Tempestade de Areia, Carapaça Resistente, Esmagar |
| Louva-a-deus | Assassino | 9 | 5,5 m | Ataque em X, Giro de Lâminas, Pinça, Voo Rasante, Postura de Ameaça, Camuflagem |
| Goblin Catapulta | Atirador | 8 | 3,5 m | Lançamento Preciso, Lançamento em Área, Bomba de Espinhos, Reparo |
| Arqueira Élfica | Atirador | 8 | 4 m | Flechada, Leque de Flechas, Flecha Perfurante, Flecha Potente, Recuo, Meditação |
| Geomante | Suporte | 12 | 3 m | Punho de Rocha, Chute de Pedregulho, Pilar Ascendente, Órbita de Pedras, Mão da Terra |
| Medusa | Suporte | 11 | 3,5 m | Olhar Petrificante, Bote das Serpentes, Chicote de Cauda, Cuspe de Veneno, Abraço da Serpente |
| Fantasma | Suporte | 7 | 6 m | Mãos Penumbrais, Proteção Espiritual, Lanterna Ofuscante, Último Desejo, Toque da Alma |
| Árvore Anciã | Suporte | 18 | 2 m | Ataque de Galho, Muro de Tronco, Pólen Atordoante, Raízes Devastadoras, Drenagem |
| Maga das Marés | Suporte | 14 | 3,5 m | Jato d'Água, Maré Gelada, Véu de Névoa, Águas Curativas, Bolha d'Água |
| Espantalho | Suporte | 10 | 4 m | Ataque dos Corvos, Duplicação Falsa, Olhar do Medo, Palha ao Vento, Fincado no Chão, Costurar |
| Caracol | Suporte | 15 | 2,5 m | Toque do Sino, Toque Curador, Bloqueio de Gosma, Recolher na Concha, Santuário, Investida da Igreja |

![Evoluir as criaturas](imagens/v012_05_criaturas.jpg)

![A arena transformada em neve](imagens/v011_04_arena_neve.jpg)

![A arena transformada em vulcão](imagens/v011_05_arena_vulcao.jpg)

![Tempestade de Areia, um evento da arena](imagens/v011_06_tempestade.jpg)

![Retorno de Vidro: a criatura caída volta em vidro](imagens/v011_07_vidro.jpg)

![Muro de Tronco da Árvore Anciã](imagens/v010_15_muro.jpg)

![Tempestade de Areia do Verme das Dunas](imagens/v010_14_tempestade.jpg)

![Flechada da Arqueira Élfica](imagens/v010_17_arqueira.jpg)

![Mirando a Bomba de Espinhos da catapulta](imagens/v010_16_catapulta.jpg)

![Pancada de Espinhos do Golem](imagens/v010_18_golem.jpg)

## Mapa-múndi

O mundo é uma maquete vista de cima, com **48 lugares**, cada um com a sua arena:

| Região | Lugares |
|---|---|
| Grande Floresta | Estalagem da Encruzilhada, Vila dos Lenhadores, Vila Élfica, Ruínas do Golem, Lar da Árvore Anciã, Floresta das Fadas |
| Cidade Alta | Capital, Campos Vastos |
| Cidade Baixa | Capital dos Excluídos, Lar dos Rebeldes, Grande Coliseu |
| Floresta Cariada | Floresta Cinza, Castelo do Golem de Gemas |
| Pico dos Monges | Montanhas Budistas, Pico do Buda, Cidades Flutuantes |
| Ruínas Antigas | Campos Sombrios, Catedral Engolida, Catacumbas |
| Deserto | Dunas, Oásis, Cidade do Deserto, Toca dos Bandidos |
| Caverna | Minas, Cidade dos Mineradores |
| Terreno do Rei | Mansão do Primeiro Rei, Labirinto, Grande Biblioteca, Estufa de Vidro |
| Picos Gelados | Tribo da Neve, Floresta Congelada, Lago Congelado, Subida das Montanhas, Castelo do Golem de Gelo |
| Área Vulcânica | Vulcão, Caverna Misteriosa, Cidade da Forja, Fortaleza do Golem de Lava |
| Pântano | Pântano Claro, Templo do Rei Sapo, Pântano Sombrio, Lar das Bruxas |
| Baía da Névoa | Lar dos Ribeirinhos, Cemitério de Navios |
| Atlântida | Cidade Afundada, Reino de Atlântida |
| Reino da Medusa | Vila das Sereias, Palácio da Medusa |

![A Capital](imagens/v010_03_capital.jpg)

![Castelo do Golem de Gelo](imagens/v010_04_neve.jpg)

![Vulcão](imagens/v010_05_vulcao.jpg)

![Painel de um lugar](imagens/v012_06_mapa.jpg)

## Outros modos

![Menu principal](imagens/v014_01_menu.jpg)

- **Campanha**: o primeiro dia como invocador, andando pela Capital.
- **Batalha Rápida**: direto para a luta na floresta.
- **Campo de Treino**: teste os golpes de qualquer figura em alvos que não revidam.
- **Como Jogar**: as regras e os controles, em telas curtas.

## Controles

| Na batalha | |
|---|---|
| **W A S D** | mover a câmera |
| **Botão esquerdo + arrastar** | girar |
| **Roda do mouse** | aproximar |
| **Teclas de número** | escolher a ação do menu de baixo |
| **Q / E / R** | abrir a orbe, abrir as cartas, mover a orbe |
| **Espaço** | executar as ordens |
| **Botão direito ou Esc** | cancelar ou desfazer a ordem |

| Na cidade | |
|---|---|
| **W A S D** e **Shift** | andar e correr |
| **Q / E** ou **botão direito** | girar a vista |
| **F** | falar |
| **M** | abrir o mapa |

| No mapa-múndi | |
|---|---|
| **Arrastar** ou **W A S D** | andar pelo mapa |
| **Botão direito** | girar |
| **Roda do mouse** | aproximar |
| **Clique num lugar** | abrir o painel |

## Feedback

Jogou? Conte na aba **[Issues](../../issues)** (precisa de conta no GitHub) ou direto para quem te passou o jogo:

- Alguma criatura, golpe ou carta ficou **forte ou fraco demais**? O equilíbrio ainda não foi ajustado.
- Algum golpe ficou **confuso**, sem dar para entender a área ou quem seria atingido?
- O jogo **travou ou pesou**? Diga o seu PC e a placa de vídeo.

---

Versão 0.14 (protótipo). Feito com Godot 4.5. Este repositório traz apenas o jogo para download;
o código-fonte não está público.
