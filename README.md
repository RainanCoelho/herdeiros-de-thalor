# Herdeiros de Thalor

*(antes chamado SummonWrights e Xeque-Mago)*

Batalhas por turnos em **campo aberto**, com criaturas de fantasia. Você voa sobre o mapa-múndi, escolhe um lugar,
monta um time de até **6 figuras** e luta ali mesmo contra o computador. Não há casas no chão: cada figura anda para
onde quiser dentro do alcance dela, e os golpes pegam uma **área**.

![Mapa-múndi](imagens/v010_02_mapa.jpg)

## Baixar e jogar (Windows)

1. Abra a aba **[Releases](../../releases/latest)** e baixe `HerdeirosDeThalor-v0.10-windows.zip`.
2. Extraia o zip numa pasta.
3. Abra o `HerdeirosDeThalor.exe`. Os dois arquivos (`.exe` e `.pck`) precisam ficar na mesma pasta.

Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**
(o jogo ainda não é assinado digitalmente).

Requisitos: Windows 10 ou 11 (64 bits) e placa de vídeo com Vulkan.
Se o jogo pesar no seu PC, vá em **Opções** e escolha a qualidade **Baixa** ou **Média**.

## Novo na v0.10

- **O tabuleiro saiu.** O jogo agora é só a batalha em campo aberto e o mapa-múndi.
- **11 personagens refeitos em 3D**, com esqueleto e golpes animados: Minotauro, Golem, Lobo Sombrio, Goblin Catapulta,
  Arqueira Élfica, Geomante, Medusa (personagem nova), Salamandra, Verme das Dunas, Fantasma e Árvore Anciã.
- **Golpes que mudam o território ficaram muito maiores**: Chão Escaldante, Tempestade de Areia, Bomba de Espinhos,
  Cuspe de Veneno, Parede de Pedra e Muro de Tronco.
- **Golem e Goblin Catapulta** andam mais por turno.
- **Arenas variadas**: cada lugar do mapa tem mais de um canto onde a luta pode acontecer.

![Chão Escaldante da Salamandra](imagens/v010_12_chao.jpg)

![Abraço da Serpente da Medusa](imagens/v010_13_abraco.jpg)

## Como se joga

1. No **Mapa-Mundi**, clique num lugar e em **Travar batalha**. A **Batalha Rápida**, no menu, vai direto para a luta.
2. **Monte o time**: até 6 figuras, e pode repetir. O computador entra com um time sorteado, que você pode trocar.
3. No seu turno, cada figura pode **andar** uma vez e usar **um golpe**, na ordem que você quiser.
4. Vence quem derrubar todas as figuras do outro time.

![Montar o time](imagens/v010_10_time.jpg)

![A batalha](imagens/v010_11_batalha.jpg)

- **Energia.** Cada golpe gasta energia, e cada figura recupera 3 no começo do seu turno.
- **Área.** O golpe aparece no chão antes de confirmar: um cone à frente, um círculo em volta ou um ponto longe.
- **Chance de acertar.** Aparece em cima de cada alvo. Pelas costas é +20%, pelo lado +10%, e no fim do alcance do
  golpe é -10%. Às vezes sai um crítico, com 50% a mais de dano.
- **Terreno.** Brasa, veneno e espinhos ferem quem fica em cima; a areia atrapalha a mira; paredes barram a
  passagem e os golpes.

## Personagens

| Personagem | Classe | Vida | Anda | Golpes |
|---|---|---|---|---|
| Minotauro | Tanque | 14 | 4 m | Chifrada, Pisão, Balanço de Machado, Giro de Machado, Golpe Preciso |
| Golem | Tanque | 18 | 4 m | Pisão, Soco Forte, Soco Energizado, Pancada de Espinhos, Parede de Pedra |
| Lobo Sombrio | Assassino | 9 | 5,5 m | Bote, Rasgar, Garras Giratórias, Espreitar, Uivo da Matilha |
| Salamandra | Assassino | 9 | 6 m | Bola de Fogo, Cauda Ardente, Chão Escaldante, Salto Ígneo, Aumento de Temperatura |
| Verme das Dunas | Assassino | 9 | 6 m | Mordida, Mergulho, Tempestade de Areia, Carapaça Resistente, Esmagar |
| Goblin Catapulta | Atirador | 8 | 3,5 m | Lançamento Preciso, Lançamento em Área, Bomba de Espinhos, Reparo |
| Arqueira Élfica | Atirador | 8 | 4 m | Flechada, Leque de Flechas, Flecha Perfurante, Flecha Potente, Recuo, Meditação |
| Geomante | Suporte | 12 | 3 m | Punho de Rocha, Chute de Pedregulho, Pilar Ascendente, Órbita de Pedras, Mão da Terra |
| Medusa | Suporte | 11 | 3,5 m | Olhar Petrificante, Bote das Serpentes, Chicote de Cauda, Cuspe de Veneno, Abraço da Serpente |
| Fantasma | Suporte | 7 | 6 m | Mãos Penumbrais, Proteção Espiritual, Lanterna Ofuscante, Último Desejo, Toque da Alma |
| Árvore Anciã | Suporte | 18 | 2 m | Ataque de Galho, Muro de Tronco, Pólen Atordoante, Raízes Devastadoras, Drenagem |
| Yeti * | Tanque | 16 | 4 m | Bola de Neve, Soco Forte |
| Titã de Lava * | Tanque | 22 | 2 m | Soco de Lava, Fragmentação Vulcânica |
| Maga das Marés * | Suporte | 20 | 4 m | Jato d'Água, Maré Gelada |

\* Ainda com o visual antigo e menos golpes; vão ser refeitos.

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

![Painel de um lugar](imagens/v010_07_painel.jpg)

## Outros modos

![Menu principal](imagens/v010_01_menu.jpg)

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
| **Botão direito ou Esc** | cancelar |

| No mapa-múndi | |
|---|---|
| **Arrastar** ou **W A S D** | andar pelo mapa |
| **Botão direito** | girar |
| **Roda do mouse** | aproximar |
| **Clique num lugar** | abrir o painel |

## Feedback

Jogou? Conte na aba **[Issues](../../issues)** (precisa de conta no GitHub) ou direto para quem te passou o jogo:

- Algum personagem ou golpe ficou **forte ou fraco demais**? O equilíbrio ainda não foi ajustado.
- Algum golpe ficou **confuso**, sem dar para entender a área ou quem seria atingido?
- O jogo **travou ou pesou**? Diga o seu PC e a placa de vídeo.

---

Versão 0.10 (protótipo). Feito com Godot 4.5. Este repositório traz apenas o jogo para download;
o código-fonte não está público.
