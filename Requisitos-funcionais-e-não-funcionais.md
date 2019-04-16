# [RF001] Cadastro do usuário no sistema
 - Entrada: Email, senha, apelido, local 
 - Comportamento: O sistema deve salvar o cadastro do cliente
 - Saída: 

# [RF002] O sistema deverá permitir o usuário realizar login
 - Entrada: Email e Senha
 - Comportamento: O sistema permite o usuário a acessar sua conta
 - Saída: Usuário entra na conta

# [RF003] O sistema deverá permitir visitas a outros perfis
 - Entrada: Busca por apelido ou nome de usuário
 - Comportamento: O sistema busca pelo apelido fazendo-o com que se cadastrado o usuário possa efetuar a visita
 - Saída: Usuário entra como visitante em outro perfil

# [RF004] O sistema deverá ter um sistema de filtros
 - Entrada: Ano do filme, 3 gêneros principais da obra, ator, local de gravação e direção
 - Comportamento: O sistema busca os filmes referente aos filtros pesquisados
 - Saída: O sistema oferece uma lista de possíveis filmes sobre os filtros escolhidos

# [RF005] O sistema informará o cinema mais próximo (se o filme estiver em cartaz)
 - Entrada: Quando pesquisado o filme indicar o cinema mais próximo
 - Comportamento: Busca nos dados do sistema localidades de cinemas cadastrados e filmes que estão sendo exebidos
 - Saída: Mostrar ao usuário o cinema mais próximo fornecendo - ou o link para ele poder consultar horários dos filmes

# [RF006] O sistema deverá permitir o usuário listar filmes favoritos
 - Entrada: Usar uma supostamente estrelinha que esteja junto com a imagem do filme
 - Comportamento: O sistema salva os filmes favoritos
 - Saída: Os favoritos deverão estar já no perfil

# [RF007] O sistema deverá permitir o usuário dar nota aos filmes
 - Entrada: O usuário dará uma nota de 1 a 5 para o filme
 - Comportamento: O sistema salva essas notas e faz uma média das notas
 - Saída: Nota ao lado do banner do filme

# [RF008] O sistema deverá permitir pesquisa/busca pelo nome do filme
 - Entrada: Nome do filme deve ser pesquisado
 - Comportamento: Busca o filme 
 - Saída: O sistema fornece os possíveis filmes com aquele nome pesquisado ou semelhantes

# [RF009] O sistema deverá utilizar o mapa do Google Maps 
 - Entrada: - Local ao qual a pessoa está ou o filme 
 - Comportamento: - Busca na Google Maps cinemas e seus site 
 - Saída: - Oferece cinemas e suas localidades, já informando uma possível trajetória para tal

# [RF010] O usuário pode fazer comentários curtos sobre a obra em seu sistema
 - Entrada: No perfil do usuário deverá conter um texto sobre uma determinada obra
 - Comportamento: Salva o texto
 - Saída: Aperecerá em uma faixa de comentários separada da dos criticos 




# [RFN001] O sistema deve conseguir buscar filmes com o nome do principal ator
 - Entrada: Nome do ator principal deve ser pesquisado
 - Comportamento: O sistema busca através do nome os filmes em que participa
 - Saída: O sistema oferece uma lista de filmes em que o ator trabalhou como ator principal

# [RFN002] O sistema deverá fornecer informações geográficas: Pontos cardeais (Rosa dos ventos),

# [RFN003] O sistema exigirá uma idade mínima para o cadastro

# [RFN004] O sistema permitira adicionar uma imagem ao seu perfil

# [RFN005] O sistema deve oferecer uma lista lateral mostrando os principais filmes 





