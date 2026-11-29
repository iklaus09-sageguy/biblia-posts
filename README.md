# biblia-posts

Mídias dos posts do Instagram **100% Bíblia** (histórias e curiosidades da Bíblia, contadas em ordem). Os arquivos daqui são públicos, porque o Instagram baixa os vídeos por link na hora de publicar.

## Estrutura

- `videos/NN-<serie>-<slug>/video.mp4`: vídeo vertical 1080x1920, de 37 a 50 s.
- `videos/NN-<serie>-<slug>/legenda.txt`: texto do post, com hashtags e créditos das obras.
- `carrosseis/NNN-<slug>/01.jpg` … `10.jpg`: imagens do carrossel, de 2 a 10, em JPG de 1080x1350 (4:5). A ordem dos slides segue o nome do arquivo.
- `carrosseis/NNN-<slug>/legenda.txt`: texto do post do carrossel. Cada legenda precisa ser diferente das outras (o começo é usado para saber o que já foi postado).
- Os carrosséis têm numeração própria, com 3 dígitos (`001`, `002`…), separada da dos vídeos.
- A ordem de postagem é a ordem do número `NN`. A sequência segue a Bíblia: Gênesis 1 a 22, depois Êxodo...

## Quem faz o quê

- **Produção:** uma rotina diária no PC do Klaus gera 1 vídeo novo por dia e faz push de uma pasta nova aqui.
- **Postagem:** é configurada separadamente (outro chat). Esta parte ainda não existe neste repositório.

Todas as obras usadas são de domínio público (Wikimedia Commons), e os créditos vão no fim de cada legenda.
