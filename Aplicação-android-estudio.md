# **Play store, Xbox e Steam - base dos aplicativos**
<br>

_Como criaremos o nosso:_

### Tela inicial - cadastro:
* LinearLayout: onde vai ser a base para todos as opções abaixo;
* Button: onde o usuário vai digitar seu nome;
* View: layout do login;
* Textview: vai mostrar na tela o que o usuário está digitando.

### Tela principal - conteúdo:
* TableLayout:  é um ViewGroup que exibe elementos filhos de View em linhas e colunas;
* TableRow: permite rolar a TableLayout pata esquerda e direita; passar os aplicativos para um lado para o outro;
* Tab Layout: serve para criar abas dentro do aplicativo.

### Categoria:
* RecyclerView: Ele nos permite a criação de listas mais dinâmicas e sem bugs. Eles são organizados por uma classe LayoutManager. 
* LayoutManager: dentro dele existe três gerenciadores de layout e o que seria ideia para listar as categorias uma embaixo da outra seria o GridLayoutManeger

### Biblioteca:
* RecyclerView: para criação da lista onde podemos apresentar os app instalados
* LayoutManager: usado para organizar a nossa biblioteca junto com o...             
* GridLayoutManager para organizar a grade de jogos variando apenas o tamanho dependendo das necessidades do aplicativo.
* Button: cada jogo ou app instalado poderia ser um botão próprio, usando o... 
* ImageButton para estilizar a imagem de cada item e facilitar a interação com o mesmo.



### Amigos online:
* players.get(me): utilizado para pegar o ID do usuário por meio da play games
* loadFriends: função para carregar os amigos do ID adquirido e assim precisamos apenas organizá los
* RecyclerView: para criação da lista 
* LayoutManager: usado para organizar o estilo da lista 
* LinearLayoutManager: para tratar a lista de maneira unidimensional e não como grid


## Xbox e Steam - funções semelhantes deles 
### Instalar jogos em outros dispositivos: 
* PackageManager: é uma das principais funções na hora de instalação recursos 
* NEARBY_WIFI_DEVICES: para pedir a permissão para analisar dispositivos conectados à mesma rede.
* getScanResults: mostrará os dispositivos encontrados ao usuário.
* connect(): para conectar ao outro dispositivo e por meio dessa conexão com o uso novamente do PackageManager a instalação poderia ser feita.

## Principais diferenças:
### Steam
### Jornal de notícias:
* funcionando de maneira parecida com a vitrine de aplicativos entretanto não sendo necessário caracterizá los pelo fato das notícias serem apresentadas com base nos lançamentos mais recentes
* RecyclerView: cria lista.
* LayoutManager: organizar lista por meio de
* LinearLayoutManager: lista linear que mostra as notícias.


### Play store
### Aba somente de livros online - E-book: 
* Sua organização funciona igual a aba de categoria e a tela principal de conteúdos ao mesmo tempo, pois possui suas próprias abas. Sendo assim, seria necessário aplicar estes comandos: 
* TableLayout:  é um ViewGroup que exibe elementos filhos de View em linhas e colunas;
* TableRow: permite rolar a TableLayout pata esquerda e direita; passar os aplicativos para um lado para o outro;
* Tab Layout: serve para criar abas dentro do aplicativo.
* RecyclerView: Ele nos permite a criação de listas mais dinâmicas e sem bugs. Eles são organizado por uma classe LayoutManager. 
* LayoutManager: dentro dele existe três gerenciadores de layout e o que seria ideia para listar as categorias uma em baixo da outra seria o GridLayoutManeger.
