# Comandos Práticos - Módulo 01: Terminal e Sistema de Arquivos

Guia de execução passo a passo dos comandos apresentados nas aulas práticas do módulo. Compatível com o Ubuntu 24.04 LTS.

---

## Tópico 1: Primeiros Comandos e Produtividade

### Preparação do Ambiente:

```bash
clear && echo "=== Ambiente de Gravação M01-T01 Pronto ==="
```

### Sequência de Comandos:

#### 1. Identificando Usuário, Máquina e Sistema

```bash
whoami
```

```bash
hostname
```

```bash
uname -s
```

```bash
uname -a
```

#### 2. Executando Comandos com Opções (Flags)

```bash
date
```

```bash
date +"%Y-%m-%d"
```

```bash
date --iso-8601
```

#### 3. Atalhos de Produtividade no Terminal

- **Autocompletar:** Digite `whoa` e pressione `Tab`
- **Interromper comando:** Execute `sleep 20` e pressione `Ctrl + C`
- **Limpar a tela:** Pressione `Ctrl + L`

#### 4. Consultando o Histórico Recente

```bash
history 5
```

---

## Tópico 2: Navegação no Sistema de Arquivos

### Preparação do Cenário:

```bash
mkdir -p ~/cenario-web/projeto-legado/{public,src,logs} && touch ~/cenario-web/projeto-legado/src/index.js ~/cenario-web/projeto-legado/public/index.html ~/cenario-web/projeto-legado/.env.example && clear && echo "=== Cenário M01-T02 Criado com Sucesso ==="
```

### Sequência de Comandos:

#### 1. Verificando a Localização Atual

```bash
pwd
```

#### 2. Listando Arquivos e Pastas com Detalhes e Ocultos

```bash
ls
```

```bash
ls -la
```

```bash
ls -lah
```

#### 3. Navegando entre Diretórios (Absoluto e Relativo)

```bash
cd ~/cenario-web/projeto-legado
```

```bash
pwd
```

```bash
ls -lah
```

```bash
cd ..
```

```bash
pwd
```

```bash
cd ~
```

```bash
cd -
```

---

## Tópico 3: Manipulação de Arquivos e Pastas

### Preparação do Cenário:

```bash
mkdir -p ~/cenario-projeto/templates && echo "PORT=3000" > ~/cenario-projeto/templates/env.example && touch ~/cenario-projeto/app.temp.js && clear && echo "=== Cenário M01-T03 Criado com Sucesso ==="
```

### Sequência de Comandos:

#### 1. Acessando a Pasta de Trabalho

```bash
cd ~/cenario-projeto
```

#### 2. Criando a Estrutura de Pastas do Site em Cascata

```bash
mkdir -p meu-site/src meu-site/public/css
```

#### 3. Criando, Copiando e Movendo Arquivos

```bash
touch meu-site/README.md
```

```bash
cp templates/env.example meu-site/.env
```

```bash
ls -la meu-site
```

```bash
mv app.temp.js meu-site/src/server.js
```

```bash
ls -la meu-site/src
```

#### 4. Exclusão Consciente e Localização

```bash
rm meu-site/README.md
```

```bash
find meu-site -name "*.js"
```

```bash
find meu-site -type f
```

---

### Limpeza dos Cenários (Opcional):

```bash
rm -rf ~/cenario-web ~/cenario-projeto
```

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
Resposta:
