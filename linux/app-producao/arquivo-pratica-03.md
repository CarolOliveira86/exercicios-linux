## Atividade 1: Execução em Background e Encerramento Gracioso (Requisito 07)

1- O que os operadores & e > logs/api.log 2>&1 realizaram na linha de execução da aplicação?
Resposta: O operador & colocou em segundo plano o processo. E o comando logs/api.log 2>&1 enviou a saida padrão e os erros para o ficheiro logs/api.log

2- O que a variável especial $! capturou para ser salva dentro de pids/api.pid?
Resposta: Capturou o último comando enviado para execução em segundo plano. A variável especial $! foi com um número gravado para o arquivo pids/api.pid para permitir identificar, monitorar ou encessar este processo.

3-Qual é a diferença técnica essencial entre o sinal SIGTERM (kill -15) e o sinal SIGKILL (kill -9)? Por que na administração de servidores web é uma péssima prática iniciar o encerramento de serviços diretamente com kill -9?
Resposta: A diferença técnica é que Kill -15 solicita o encerramento, pode ser ignorado e é possivel a limpeza e gravação de dados antes de sair. O Kill -9 é mais comum de usar quando o processo travou e não responde a primeira tentativa (kill -15) pois encerra a força imediatamente mas não ocorre a limpeza e gravação de dados, o que pode ocasionar o risco de dados inconmpletos e arquivos temporários estarem no diretório.

## Atividade 2: Desafio Prático — Diagnóstico de Hardware e Portas de Rede (Requisito 08)

1- Auditoria de Memória RAM:
Resposta: Optei por não instalar pacotes com o sudo mas ao realizar uma pesquisa obtive o comando grep -E 'MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree' /proc/meminfo para obter estas mesmas informações da quantidade de mémória livre, total e usada até o momento no meu computador. O que foi mostrado é que tenho de memória estritamente livre 7749392 kb, memória total 13631488kb e memória livre 13598036.
2- Auditoria de Armazenamento:
Resposta: Primeiramente realizei uma pesquisa dentro do terminal bash para verificar o sistema de arquivos, tamanho total, usado e disponível. Para isto apliquei o comando df -hT para obter estes números. O resultado foi que tenho 218G usados de 238G ao todo e no campo use% aparece como 92% se analisarmos o número é relativamente alto de diretórios dentro do cpu.
3- Auditoria de Portas Ocupadas:
Resposta: Foi inicializado em background a API na porta 8080 e a comprovação do processo que está escutando
o número 1389 node

## Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Métricas de Memória no Top/Htop (Requisito 08)

1- Qual é a diferença conceitual entre as colunas VIRT (Virtual Image), RES (Resident Size) e SHR (Shared Memory)?
Resposta: A diferença conceitual é que enquanto o VIRT mostra o tamanho total o RES mostra a porção da memória que está atualmente carregando a memória ram e o SHR é a parcela da memória residente, isto é que ela pode ser compartilhada por outros processos. Sintetizando é enquanto o VIRT mostra tudo o RES mostra a memória ram ocupada pelo processo atual e o SHR mostra uma fração compartilhada com outros processos.

2-Ao monitorar um processo web em execução (Node.js ou Python), qual dessas três métricas reflete com maior precisão a quantidade real de memória física que o processo está ocupando na máquina?
Resposta: Segundo a pesquisa a métrica do RES é a que melhor reflete a a quantidade real da memória física que o processo está ocupando na máquina. Isto se deve ao fato dele indicar o quanto cada processo tem na RAM.

# Atividade 4: Experimentação com Inteligência Artificial

1- Analise a explicação técnica e adicione um resumo dos principais pontos aprendidos ao seu relatório.
Resposta: A aplicação de um interrupmento abrupto no processo gera o estado TIME_WAIT isto é algumas aplicações podem demorar 60 segundos para encerrar, mesmo após a execução do comando mais abrupto e outras podem deixar rastros, não terminar a conexão e achar ainda que está ativa. Gerando assim um excesso de rastros na aplicação que futuramente podem comprometer suas futuras atualizações e gerar um retrabalho para "limpar" os rastros deixados pela interrupção.
