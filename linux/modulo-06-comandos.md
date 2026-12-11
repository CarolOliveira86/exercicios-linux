# Comandos Práticos - Módulo 06: Agentes de IA no Terminal com Claude Code

Guia de execução passo a passo dos comandos apresentados nas aulas práticas do módulo. Compatível com o Ubuntu 24.04 LTS.

> **💡 Sem plano Claude Pro?** O Claude Code exige um plano pago (Pro, Max, Team ou Enterprise) ou uma conta de API com cobrança. Todo este módulo pode ser feito com o **OpenCode**, um agente de código aberto e gratuito, usando um dos modelos gratuitos oferecidos por ele.
>
> - Instalação: `curl -fsSL https://opencode.ai/install | bash`
> - Escolha do modelo: dentro do OpenCode, digite `/models` e selecione um modelo marcado como gratuito (*free*)
> - Equivalências:
>
> | Claude Code | OpenCode |
> |---|---|
> | `claude` | `opencode` |
> | `claude -p "..."` | `opencode run "..."` |
> | `CLAUDE.md` | `AGENTS.md` |
> | `.claude/settings.json` | `opencode.json` |
>
> ⚠️ Modelos gratuitos podem reter os dados enviados para melhorar o serviço. Nunca envie código da empresa, senhas ou chaves para eles.

---

## Tópico 1: Instalando e Conversando com o Claude Code

### Preparação do Cenário:
```bash
mkdir -p ~/cenario-ia && printf '%s\n' '192.168.0.10 - - [13/Oct/2026:09:01:12 -0300] "GET / HTTP/1.1" 200 512' '192.168.0.15 - - [13/Oct/2026:09:01:40 -0300] "GET /produtos HTTP/1.1" 200 2048' '192.168.0.22 - - [13/Oct/2026:09:02:05 -0300] "POST /api/login HTTP/1.1" 500 128' '192.168.0.10 - - [13/Oct/2026:09:02:33 -0300] "GET /api/pedidos HTTP/1.1" 200 1024' '192.168.0.37 - - [13/Oct/2026:09:03:10 -0300] "POST /api/pedidos HTTP/1.1" 500 256' '192.168.0.15 - - [13/Oct/2026:09:03:41 -0300] "GET /favicon.ico HTTP/1.1" 404 0' '192.168.0.22 - - [13/Oct/2026:09:04:02 -0300] "POST /api/login HTTP/1.1" 500 128' '192.168.0.41 - - [13/Oct/2026:09:04:55 -0300] "GET /produtos HTTP/1.1" 200 2048' '192.168.0.37 - - [13/Oct/2026:09:05:20 -0300] "POST /api/pedidos HTTP/1.1" 500 256' '192.168.0.10 - - [13/Oct/2026:09:06:01 -0300] "GET /contato HTTP/1.1" 200 640' > ~/cenario-ia/access.log && clear && echo "=== Cenário M06-T01 Criado com Sucesso ==="
```

### Sequência de Comandos:

#### 1. Inspecionando o Instalador Antes de Executar
```bash
curl -fsSL https://claude.ai/install.sh | less
```
*(Leia o script e pressione `q` para sair)*

#### 2. Instalando o Claude Code
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
- Se o terminal responder `claude: command not found`, adicione a pasta ao PATH:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

#### 3. Verificando a Instalação
```bash
claude --version
```
```bash
claude doctor
```
```bash
ls -l ~/.local/bin/claude
```

#### 4. Primeira Sessão Interativa
```bash
cd ~/cenario-ia
```
```bash
claude
```
- Na primeira execução: escolha o tema, faça o login pelo navegador e confirme que confia na pasta.
- Prompt sugerido:
  > *"Analise o arquivo access.log. Quantas requisições retornaram erro 500 e em quais rotas? Não altere nenhum arquivo."*
- Para sair da sessão:
```text
/exit
```

#### 5. Comparando com o grep
```bash
grep -c '" 500 ' access.log
```
```bash
grep '" 500 ' access.log | awk '{print $7}' | sort | uniq -c
```

#### 6. Criando as Regras do Projeto no CLAUDE.md
```bash
nano CLAUDE.md
```
- Digite ou cole o conteúdo abaixo:
```markdown
# Regras deste projeto

- Responda sempre em português.
- Esta pasta contém logs de um servidor web.
- Nunca altere nem apague arquivos .log; apenas leia.
- Ao sugerir comandos, prefira utilitários padrão do Linux (grep, awk, sort, uniq).
```
- Salve com `Ctrl + O`, tecle `Enter` e saia com `Ctrl + X`
```bash
claude
```
- Prompt sugerido:
  > *"Quais IPs estão gerando erros e que comando eu usaria para acompanhar isso?"*

---

## Tópico 2: O Claude como Mais um Comando Unix

### Preparação do Cenário:
```bash
mkdir -p ~/cenario-ia && printf '%s\n' '192.168.0.10 - - [13/Oct/2026:09:01:12 -0300] "GET / HTTP/1.1" 200 512' '192.168.0.15 - - [13/Oct/2026:09:01:40 -0300] "GET /produtos HTTP/1.1" 200 2048' '192.168.0.22 - - [13/Oct/2026:09:02:05 -0300] "POST /api/login HTTP/1.1" 500 128' '192.168.0.10 - - [13/Oct/2026:09:02:33 -0300] "GET /api/pedidos HTTP/1.1" 200 1024' '192.168.0.37 - - [13/Oct/2026:09:03:10 -0300] "POST /api/pedidos HTTP/1.1" 500 256' '192.168.0.15 - - [13/Oct/2026:09:03:41 -0300] "GET /favicon.ico HTTP/1.1" 404 0' '192.168.0.22 - - [13/Oct/2026:09:04:02 -0300] "POST /api/login HTTP/1.1" 500 128' '192.168.0.41 - - [13/Oct/2026:09:04:55 -0300] "GET /produtos HTTP/1.1" 200 2048' '192.168.0.37 - - [13/Oct/2026:09:05:20 -0300] "POST /api/pedidos HTTP/1.1" 500 256' '192.168.0.10 - - [13/Oct/2026:09:06:01 -0300] "GET /contato HTTP/1.1" 200 640' > ~/cenario-ia/access.log && clear && echo "=== Cenário M06-T02 Criado com Sucesso ==="
```

### Sequência de Comandos:

#### 1. Modo Não Interativo com Pipe
```bash
cd ~/cenario-ia
```
```bash
cat access.log | claude -p "Resuma em até 3 linhas os problemas deste log de acesso"
```

#### 2. Redirecionando Entrada e Saída
```bash
claude -p "Liste apenas as rotas com erro 500, uma por linha, sem explicações" < access.log > rotas-com-erro.txt
```
```bash
cat rotas-com-erro.txt
```

#### 3. Limite de Tempo e Código de Saída
- Execução dentro do limite (retorna 0):
```bash
timeout 120s claude -p "Quantos erros 500 existem? Responda só o número" < access.log; echo "Codigo de saida: $?"
```
- Execução interrompida pelo limite (retorna 124):
```bash
timeout 2s claude -p "Explique em detalhes o protocolo HTTP"; echo "Codigo de saida: $?"
```

#### 4. Criando o Script de Relatório
```bash
nano analisar-logs.sh
```
- Digite ou cole o conteúdo abaixo:
```bash
#!/usr/bin/env bash

PASTA="$HOME/cenario-ia"
LOG="$PASTA/access.log"
RELATORIO="$PASTA/relatorio-$(date +%F).txt"
CLAUDE="$HOME/.local/bin/claude"

if [ -f "$LOG" ]; then
    timeout 120s "$CLAUDE" -p "Resuma os erros deste log de acesso em ate 5 linhas" \
        --permission-mode dontAsk < "$LOG" > "$RELATORIO"
    echo "Relatorio gerado em $RELATORIO (codigo de saida: $?)"
else
    echo "Erro: o arquivo $LOG nao foi encontrado!"
fi
```
- Salve com `Ctrl + O`, tecle `Enter` e saia com `Ctrl + X`
```bash
chmod +x analisar-logs.sh
```
```bash
./analisar-logs.sh
```
```bash
cat relatorio-*.txt
```

#### 5. Agendando o Relatório Diário no Cron
```bash
crontab -e
```
- Adicione a linha abaixo no final do arquivo (todo dia às 07:00):
```bash
0 7 * * * $HOME/cenario-ia/analisar-logs.sh >> $HOME/cenario-ia/cron.log 2>&1
```
- Salve com `Ctrl + O`, tecle `Enter` e feche com `Ctrl + X`
```bash
crontab -l
```

---

## Tópico 3: Limites e Segurança do Agente

### Preparação do Cenário:
```bash
mkdir -p ~/cenario-ia && printf '%s\n' '192.168.0.10 - - [13/Oct/2026:09:01:12 -0300] "GET / HTTP/1.1" 200 512' '192.168.0.22 - - [13/Oct/2026:09:02:05 -0300] "POST /api/login HTTP/1.1" 500 128' '192.168.0.37 - - [13/Oct/2026:09:03:10 -0300] "POST /api/pedidos HTTP/1.1" 500 256' > ~/cenario-ia/access.log && printf 'DB_PASSWORD=senha-ficticia-123\nAPI_KEY=chave-ficticia-abc\n' > ~/cenario-ia/.env && rm -rf ~/cenario-ia/.claude ~/cenario-ia/backup && clear && echo "=== Cenário M06-T03 Criado com Sucesso ==="
```

### Sequência de Comandos:

#### 1. Iniciando no Modo Manual (Com Pedido de Aprovação)
```bash
cd ~/cenario-ia
```
```bash
claude --permission-mode default
```
- Prompt sugerido (o Claude pede aprovação antes de rodar `mkdir` e `cp`):
  > *"Crie uma pasta chamada backup e copie o access.log para dentro dela."*
- Prompt sugerido (a leitura dentro da pasta não pede aprovação):
  > *"Mostre o conteúdo do arquivo .env."*
- Pressione `Shift + Tab` para ver os modos de permissão na barra de status
```text
/exit
```

#### 2. Criando Regras de Bloqueio no Projeto
```bash
mkdir -p .claude
```
```bash
nano .claude/settings.json
```
- Digite ou cole o conteúdo abaixo:
```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Bash(rm *)",
      "Bash(sudo *)"
    ]
  }
}
```
- Salve com `Ctrl + O`, tecle `Enter` e saia com `Ctrl + X`

#### 3. Testando os Bloqueios
```bash
claude --permission-mode default
```
- Liste as regras ativas:
```text
/permissions
```
*(Pressione `Esc` para fechar)*
- Prompts sugeridos (ambos devem ser bloqueados):
  > *"Mostre o conteúdo do arquivo .env."*

  > *"Apague a pasta backup."*
```text
/exit
```

---

### Limpeza dos Cenários (Opcional):
```bash
crontab -l 2>/dev/null | grep -v analisar-logs.sh | crontab -
rm -rf ~/cenario-ia
```
- Para desinstalar o Claude Code (opcional):
```bash
rm -f ~/.local/bin/claude && rm -rf ~/.local/share/claude
```
