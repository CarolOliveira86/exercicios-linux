## Atividade 1: Hardening de Permissões e Análise Crítica (Requisito 04)

1- O que significa a máscara octal 600 em termos de permissões de leitura, escrita e execução para o dono, grupo e outros?
Resposta: A permissão octal 600 concede leitura e escrita apenas ao proprietário do arquivo e bloqueia qualquer acesso para os demais usuários. Na prática, isso garante que somente o usuário responsável (ou master) possa realizar alterações críticas capazes de impactar a aplicação. Para os outros usuários, não ocorre modificação efetiva do arquivo, qualquer tentativa de escrita é interrompida antes da conclusão, restando no máximo a leitura ou um início de alteração sem efeito real.

2- Por que o arquivo backend/.env exige estritamente essa restrição (600) em um servidor real?
Resposta: Porque esse arquivo contém dados sensíveis como senhas de banco de dados, chaves de API, tokens de autenticação e chaves criptográficas que, se expostos facilmente, podem comprometer a aplicação. Por isso, aplicar essa restrição é essencial: ela garante que apenas o usuário master possa acessar e alterar o conteúdo.

3- Por que conceder permissão chmod 777 em diretórios de aplicação web é considerado uma falha crítica de segurança pela comunidade de infraestrutura?
Resposta: A permissão chmod 777 libera o acesso para todos os grupos de usuários aos dados sensíveis da aplicação web, permitindo que qualquer pessoa com acesso ao sistema modifique, crie ou exclua itens dentro do diretório. Do ponto de vista da segurança, trata-se de uma falha crítica, pois dados sensíveis nunca devem ficar expostos dessa forma.

## Atividade 2: Edição de Configurações no Terminal (Requisito 05)

Descreva resumidamente os passos e atalhos de teclado que você utilizou dentro do editor de terminal para editar, salvar e sair do arquivo.

Resposta: No terminal bash, dentro já da pasta backend, iniciei digitando o comando nano backend /.env para entrar no terminal nano. Após isto entrei com o comando PORT=8080 (este comando é utilizado para alterar a porta do linux para não gerar conflito com a porta padrão de um servidor web principal). Após esta modificação realizei o fechamento da terminal nano com crtl+O, enter e crtl+X e apliquei o comando cat backend /.env para verificar a porta modificada e a linha colocada como MAX_REQUEST_LIMIT=100 limita a quantidade máxima de requisições permitidas a serem feitas.

## Atividade 3: Desafio Prático — Mineração Forense de Logs (Requisito 06)

Descrição dos comandos utilidados:
1- Iniciei no terminal retornando a pasta principal com o comando cd ..
2- apliquei o comando cd logs para entrar dentro do diretório logs
3- Com isto apliquei o comando ls -lah para verificar como estavam as permissões dos arquivos acess.log e error.log
4-Para eu fazer a identificação dos IP's e da contagem de vezes que a invasão foi frustrada eu entrei com o comando $head -n 5 acess.log (ele detalha os IP's utilizados, as rotas que ele utilizou, e os status HTTP visiveis que tantaram invadir).
5- Usando a ordem de comando no bash (grep "/api/v1/login" logs/access.log | grep " 401 " | awk '{print $1}' | sort | uniq -c | sort -nr | head -n 1), realizado através de pesquisas, consegui descobrir que usando o grep "401" na pipeline ele extrai todas as repetições que um determinando IP tentou realizar a invasão, ordenando do maior para o menor e printa eles.
6- Depois foi utilizado a linha de comando awk '$(NF-1) == 500' logs/access.log | wc -l o qual identifica o número de requisições com código 500 que foi realizado.
7- Por ultimo foi realizado a exportação deste relatório de invasões através do comando awk '$(NF-1) ~ /^[45][0-9]{2}$/ {print $1}' logs/access.log | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt. O qual o 4 e o 5 são linhas de código HTTP que começam com 4 ou 5, a extração do IP ocorre pela requisição $1 agrupando e ordenando por frequência e salva o arquivo em .txt
8- Com a finalização deste relatório, caso você tenha o desejo de verificar como ficou o comando cat relatorio-incidentes.txt digitado no terminal bash irá mostrar a quantidade de tentativas e o o IP's que fizeram esta tentativa.

## Atividade 4: [Pesquisa Autônoma - Além da Disciplina] Edição em Lote com Sed (Requisito 06)

1- Como você utilizaria o comando sed com a flag -i para alterar diretamente a linha PORT=8080 para PORT=3000 no arquivo backend/.env sem precisar abrir um editor interativo?
Resposta: Como o comando "sed" lê apenas o fluxo de texto linha por linha e o -i é uma opção que faz o o resultado sobrescrever o próprio arquivo de entrada em vez de apenas imprimir na tela eu iniciaria no bash com a linha de comando "sed -i 's/^PORT=8080$/PORT=3000/' backend.env" para a alteração da porta de 8080 para 3000. Assim não necessito abrir um editor interativo para realizar esta modificação.

2-Por que o uso de sed em pipelines de automação (CI/CD) é preferível à edição manual em editores visuais?
Resposta: O sed é preferivel porque executa alterações em lote em ambientes efêmeros, isto é um ambiente criado sob demanda para uma tarefa específica e destruido após a sua conclusão do processo (ele nasce, executa e desaparece após conclusão do trabalho) sem intervenção humana e em lote. O seu destaque em pipelines de automação (CI/CD) se deve, além da execução não interativa e da velocidade e baixo consumo ele se conecta facilmente a outros comandos Unix (cat, grep, awk, envsubst) dentro de scripts .sh, Dockerfile e arquivos YAML.

## Atividade 5: Experimentação com Inteligência Artificial

Analise a recomendação técnica fornecida e sintetize suas conclusões no relatório.

Após o questionamento ser replicado na IA para uma análise e recomendação técnica, segue abaixo as minhas observações sobre a leitura realizada:
Usar o chmod777 em um diretório de uploads é dar permissão a qualquer usuário o direito de ler, escrever e executar. Isto é abre uma brecha para execução remota de qualquer tipo de código dentro da sua aplicação até os mais maliciosos. O que podemos fazer para evitar isto é realizar as permissões octais de usuário e grupos com os diretórios de upload 750 ou 770 e para arquivo enviado 640 ou 660.
A aplicação deve ser feita no bash com comandos que definem o dono do grupo da pasta de upload e bloqueie a execução de scripts dentro do diretório de upload.
Essas medidas são essenciais para que pessoas mal intencionadas não realizem invasões a sua aplicação dando assim mais segurança a sua aplicação e evitando futuros contratempos.
