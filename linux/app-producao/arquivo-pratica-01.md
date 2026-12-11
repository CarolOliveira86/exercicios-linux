### Atividade 1: Navegação, Inspeção e Deploy Atômico (Requisito 01 e 03)

### Análise Crítica (registre no arquivo pratica-01.md):

1- Qual é a diferença entre a saída de um comando ls comum e o comando ls -la? Que tipo de arquivos a flag -a tornou visíveis?
Resposta: O comando ls simples lista os itens visíveis dentro da pasta atual, enquanto o ls -la também exibe arquivos ocultos (como os iniciados por ponto) e traz detalhes adicionais de cada item, como permissões, tamanho, data e hora da última alteração. Cheguei a essa conclusão após testar os comandos no terminal e comparar visualmente os resultados obtidos na atividade.

2-O que o comando ln -s realizou? Por que a criação de links simbólicos para apontar para a versão ativa de uma aplicação (current-api) é uma prática padrão na indústria para atualizações e deploys atômicos (zero downtime)?
Resposta: O comando ln -s criou um link simbólico (atalho) apontando para current-api. Além de economizar espaço, essa abordagem garante que alterações feitas no alvo original sejam refletidas automaticamente onde o link é utilizado, o que torna o processo de deploy mais simples e otimiza o tempo do desenvolvedor. Cheguei a essa conclusão após testar o comando no terminal, pesquisar sobre o tema e compreender seu papel na troca rápida de versões e no impacto direto sobre as aplicações após o deploy.

## Atividade 2: Desafio Prático — Limpeza de Resíduos e Governança (Requisito 01 e 02)

1- Elaborar e executar no terminal um comando (ou sequência de comandos) para localizar e remover com segurança todos os arquivos .tmp presentes no projeto;
Iniciei o processo localizando todos os diretórios por meio do comando ls -lah. Em seguida, passei a identificar e excluir os arquivos individualmente utilizando find (nome do diretório) -name "_.tmp" para listar os itens com extensão .tmp. Como eu queria evitar uma remoção imediata sem aviso, pesquisei uma alternativa que solicitasse confirmação e utilizei o comando rm -ri (diretório do projeto). Quando o terminal perguntou se eu realmente desejava remover o item indicado, digitei apenas y (yes, "sim" em inglês), concluindo a exclusão.
Outro ponto que me chamou a atenção foi a possibilidade de excluir diversos arquivos .tmp de forma mais abrangente. Após pesquisar sobre isso, descobri que o comando find . -type f -name "_.tmp" lista todos os arquivos com essa extensão a partir do diretório atual. Depois disso, basta executar find . -type f -name "\*.tmp" -ok rm {} \; para que o sistema exiba cada arquivo .tmp encontrado e solicite a confirmação com y antes de removê-lo.

2-Copiar o modelo oficial config/env.template para o local de configuração ativa backend/.env;
Resposta: Primeiramente listei todos os arquivos que estavam no diretório principal app-producao e digitei o comando cp config/env.template (diretório o qual o arquivo está) backend/.env (diretório para o arquivo que deve ser feito a cópia) e para conferência digitei o comando ls -la backend e ele me mostrou todos os arquivos dentro deste diretório.

3- Criar ou ajustar o arquivo .gitignore para assegurar que arquivos temporários (_.tmp), logs de execução (logs/_.log) e o arquivo sensível de credenciais (backend/.env) não sejam incluídos no controle de versão.
Resposta: Como são apenas poucos padrões de arquivos para o Git ignorar no controle de versão, decidi adicioná-los um por um. Primeiramente, executei o comando echo "\*.tmp" >> .gitignore para ignorar arquivos temporários e fiz o mesmo para os arquivos .log e .env. Para conferir se as regras foram realmente gravadas, pesquisei e utilizei o comando cat .gitignore no terminal, o que listou todos os itens configurados para serem ignorados ao enviar novas versões da aplicação. Como há dados sensíveis envolvidos, executar esses comandos é fundamental.
