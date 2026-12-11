## Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting (Requisito 09)

Explique com suas próprias palavras:

1- O significado das principais informações retornadas pelo cabeçalho HTTP do curl -I (código de status HTTP, tipo de conteúdo MIME e servidor);
Resposta:As informações retornadas pelo cabeçalho do servidor HTTP indica o resultado feita pelo servidor. Se o código foi 200 o recurso foi localizado com sucesso o que não ocorre quando é exibido o código 404 que significa erro.

2-Para que serve o arquivo ~/.bashrc e por que é necessário executar o comando source ~/.bashrc para que os novos aliases tenham efeito imediato na sessão atual.
Resposta: O arquivo ~/.bashrc é um scriot de configuração que executa automaticamente toda vez que abre uma nova sessão. Já o source ~./bashrc faz a recarga dessa sessão para aplicar as alterações sem precisar abrir outro terminal.

## Atividade 2: Desafio Prático — Governança Criptográfica SSH (Requisito 10)

Nesta atividade, você não receberá comandos prontos. O objetivo é formular os comandos necessários no terminal para configurar a autenticação por chaves com segurança defensiva.

Cenário do Problema: Você precisa preparar a máquina para receber deploys automatizados de CI/CD via SSH sem uso de senhas vulneráveis. Para garantir a integridade do servidor, o serviço OpenSSH recusa conexões caso arquivos de credenciais possuam permissões abertas demais.

Resposta:
Passo 1: Criei um usuario especifico para CI/CD - comando: sudo adduser --disabled-password --gecos "" deploy
Passo 2: Preparei o diretório ~/.ssh com permissão 700 - comando: sudo -u deploy mkdir -p /home/deploy/.ssh
sudo -u deploy chmod 700 /home/deploy/.ssh
Passo 3: Gerei par de chaves e chave publica adicionei - comando: ssh-keygen -t ed25519 -C "cicd-deploy" -f ~/.ssh/id_ed25519_deploy
ajustei permissão. Comando: sudo -u deploy touch /home/deploy/.ssh/authorized_keys
sudo -u deploy chmod 600 /home/deploy/.ssh/authorized_keys
Colei a chave pública e garanti a posse dos arquivos.
Comando: sudo chown -R deploy:deploy /home/deploy/.ssh
Passo 4: Configurei o servidor ssh para a chave publica
comando:sudo sshd -t && sudo systemctl reload ssh
Passo 5: Testando a conexaão e guardando a chave privada no CI/CD
Comando: ssh -i ~/.ssh/id_ed25519_deploy -o IdentitiesOnly=yes deploy@SEU_SERVIDOR "echo OK"

## Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Hardening do Daemon OpenSSH

Consulte a documentação técnica ou referências oficiais sobre o arquivo /etc/ssh/sshd_config e responda no arquivo pratica-04.md:

1-Quais são e o que fazem as 3 diretivas de segurança fundamentais recomendadas para proteger servidores expostos à internet (PasswordAuthentication no, PermitRootLogin no e PubkeyAuthentication yes)?
PubkeyAuthentication yes: Validação de acessos usando pares de chaves criptografadas
PasswordAuthentication no: Bloquei login via senha tradicional no SSH
PermitRootLogin no: Impede o login direto via ssh na conta adminstrativa root

2-Por que manter a autenticação tradicional por login e senha aberta na porta 22 torna o servidor vulnerável a ataques automatizados de força bruta e dicionário?
Resposta: Qualquer endereço de IP na internet pode tentar adivinhar suas credenciais usando scripts.

## Atividade 4: Experimentação com Inteligência Artificial

Resposta: Porque a viola o principio do menor privilégio e expoe a chave criptografada a leitura e adulteração local. Na autenticação por chave assimétrica a chave privada é igual a própria credencial secreta. Usuários locais podem lê-la ou alterá-la, a segurança criptografica do protocolo falha na ponta do cliente.
