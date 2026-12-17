# 🌤️ Chatbot de Clima no Telegram com n8n

Chatbot do Telegram, feito no n8n, que responde a temperatura atual de qualquer cidade do Brasil. O usuário manda o nome da cidade (ex.: `São Paulo,SP,BR`), o workflow consulta a API gratuita da OpenWeather e devolve uma mensagem curta:

```
🌤️ A temperatura em São Paulo é de 25°C.
```

Se a cidade não existir ou a API responder com erro:

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

## Arquivos

| Arquivo | O que é |
|---|---|
| `workflow-chatbot-telegram.json` | Workflow exportado do n8n (sem credenciais nem tokens) |
| `workflow-telegram-chatbot.json` | Cópia idêntica do mesmo workflow (o enunciado cita os dois nomes) |
| `docker-compose.yml` | Sobe o n8n localmente já com as variáveis de ambiente |
| `.env.example` | Modelo das variáveis. Copie para `.env` e preencha |

## Como o workflow funciona

```
Telegram Trigger → Formatar cidade (Set) → É /start ou /help? (IF)
                                            ├─ sim → Enviar boas-vindas (Telegram)
                                            └─ não → Consultar OpenWeather (HTTP Request) → Cidade encontrada? (IF)
                                                       ├─ true  → Montar mensagem (fallback) (Code) → Gemini - melhorar mensagem → Escolher mensagem (Code) → Enviar temperatura (Telegram)
                                                       └─ false → Enviar erro (Telegram)
```

1. **Telegram Trigger**: recebe as mensagens de texto enviadas ao bot.
2. **Formatar cidade** (Set): guarda o texto na variável `queue`, já normalizado:
   - tira os espaços das pontas, os espaços repetidos e os espaços em volta das vírgulas;
   - remove os acentos (`São Paulo` → `sao paulo`) e passa para minúsculas;
   - monta no formato que a API aceita, `cidade,br`. A OpenWeather só usa o código de estado para cidades dos EUA, então a UF é descartada e o país é sempre `br`. Exemplos: `São Paulo,SP,BR` → `sao paulo,br`; `  Belo   Horizonte , MG ` → `belo horizonte,br`; `Recife` → `recife,br`.
   - entende apelidos: a sigla de um estado sozinha vira a capital (`sp` → São Paulo, `df` → Brasília) e também `sampa`, `rio`, `bh`, `poa`, `bsb` e `floripa`. As 27 capitais foram conferidas na API;
   - também guarda `chat_id` (para responder na conversa certa) e `texto_original`.
3. **É /start ou /help?** (IF): quem abre o bot pela primeira vez recebe uma mensagem de boas-vindas com o formato esperado, em vez de um erro.
4. **Consultar OpenWeather** (HTTP Request): `GET https://api.openweathermap.org/data/2.5/weather` com **Send Query Parameters** ativado:

   | Parâmetro | Valor |
   |---|---|
   | `q` | `{{ $json.queue }}` (nome do parâmetro que a API lê) |
   | `queue` | `{{ $json.queue }}` (o nome pedido no enunciado; a API ignora parâmetros que não conhece) |
   | `units` | `metric` (graus Celsius) |
   | `lang` | `pt_br` (português brasileiro) |
   | `appid` | `={{ $env.OPENWEATHER_API_KEY }}` |

   O nó está com **Include Response Headers and Status** e **Never Error** ligados: assim um 404 da API não derruba a execução e chega ao IF com o `statusCode`.
5. **Cidade encontrada?** (IF): segue para o sucesso só se `statusCode` for 200, se `body.main.temp` existir e se `body.name` não estiver vazio. Qualquer outra resposta (cidade inexistente, chave inválida, mensagem vazia) vai para o ramo de erro.
6. **Montar mensagem (fallback)** (Code): extrai `body.name` e `body.main.temp`, arredonda com `Math.round` e monta a frase final de forma determinística: `🌤️ A temperatura em <cidade> é de <temp>°C.`
7. **Gemini - melhorar mensagem** (opcional, ver abaixo): reescreve a frase de forma mais natural.
8. **Escolher mensagem** (Code): usa o texto do Gemini só se ele vier no formato `{"message":"...","ok":true}`, citar a mesma temperatura e tiver até 200 caracteres. Em qualquer outro caso usa a mensagem do fallback. O campo `fonte` mostra qual foi usada (`gemini` ou `fallback`).
9. **Enviar temperatura / Enviar erro / Enviar boas-vindas** (Telegram Send Message): respondem no mesmo chat.

## Google Gemini (opcional) e fallback

O nó **Gemini - melhorar mensagem** fica entre **Montar mensagem (fallback)** e **Escolher mensagem**. Ele recebe a cidade, a temperatura e a condição do tempo e devolve a frase reescrita, por exemplo:

```
⛅ O dia em Brasília está agradável com nuvens dispersas e temperatura de 24°C.
```

Configuração usada:
- Modelo `models/gemini-flash-latest` (apelido que o Google mantém apontando para o Flash atual, para o nó não quebrar quando uma versão é aposentada), **temperatura 0.1** (respostas estáveis), até 300 tokens, sem "thinking".
- Mensagem de sistema e prompt pedem resposta em português e só em JSON: `{"message":"...","ok":true}`. O prompt proíbe mudar a cidade ou o número.
- **On Error: Continue**: se o Gemini estiver sem credencial, sem cota ou fora do ar, o fluxo segue e **Escolher mensagem** usa o fallback. O usuário sempre recebe resposta, e a correção automática funciona sem nenhuma chave do Gemini.

Como ativar:
1. Gere uma chave grátis em https://aistudio.google.com/apikey.
2. No n8n, abra o nó **Gemini - melhorar mensagem** → **Credential to connect with** → **Create new credential** (tipo "Google Gemini(PaLM) Api").
3. Em **Host** deixe `https://generativelanguage.googleapis.com` e em **API Key** cole a chave. Salve.

Sem a chave, há dois caminhos: criar a credencial com qualquer valor (o nó falha, e o fallback responde) ou clicar com o botão direito no nó e escolher **Deactivate** (o item passa direto e o fallback responde). O n8n não deixa publicar o workflow com um nó ativo sem credencial.

## Pré-requisitos

- Um bot do Telegram criado no [@BotFather](https://t.me/BotFather) (`/newbot`) e o token dele.
- Uma chave gratuita da OpenWeather: crie a conta em https://home.openweathermap.org/users/sign_up e copie a chave em https://home.openweathermap.org/api_keys. Chave nova pode levar até 2 horas para ativar.
- n8n em instância própria (Docker, npm ou VPS). O n8n Cloud não permite variáveis de ambiente personalizadas em `$env`.
- Uma URL pública HTTPS para o n8n. O Telegram Trigger usa webhook, e o Telegram só chama endereços HTTPS. Em máquina local, use um túnel (Cloudflare Tunnel ou ngrok).

## Variáveis de ambiente

| Variável | Para que serve |
|---|---|
| `OPENWEATHER_API_KEY` | Chave da OpenWeather, lida pelo nó HTTP Request com `{{ $env.OPENWEATHER_API_KEY }}` |
| `GEMINI_API_KEY` (opcional) | Chave do Google AI Studio, usada na credencial do nó Gemini |
| `TELEGRAM_BOT_TOKEN` | Token do bot, gerado pelo BotFather, usado na credencial "Telegram API" do n8n |
| `WEBHOOK_URL` | URL pública HTTPS do n8n (o endereço do túnel) |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` | Libera o acesso a `$env` nas expressões (já vem no `docker-compose.yml`) |

## Passo a passo

### 1. Subir o n8n com Docker

```bash
git clone https://github.com/<seu-usuario>/chatbot-telegram.git
cd chatbot-telegram
cp .env.example .env
```

Em outro terminal, abra um túnel para a porta 5678 e copie a URL `https://...trycloudflare.com` que aparecer:

```bash
cloudflared tunnel --url http://localhost:5678
# ou: ngrok http 5678
```

Preencha o `.env` com a chave da OpenWeather, o token do bot e a URL do túnel em `WEBHOOK_URL`. Depois:

```bash
docker compose up -d
```

Abra http://localhost:5678 e crie o usuário do n8n.

> Sem Docker: exporte as mesmas variáveis no terminal (`OPENWEATHER_API_KEY`, `WEBHOOK_URL` e `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`) antes de rodar `npx n8n`.

### 2. Importar o workflow

1. No n8n, clique em **Create Workflow**.
2. No menu `⋯` do canto superior direito, escolha **Import from File...** e selecione `workflow-chatbot-telegram.json`.

### 3. Cadastrar as credenciais

**Telegram** (`TELEGRAM_BOT_TOKEN`)
1. Abra o nó **Telegram Trigger**, em **Credential to connect with** clique em **Create new credential**.
2. Em **Access Token**, cole o token do BotFather (o valor de `TELEGRAM_BOT_TOKEN`) e salve.
3. Selecione a mesma credencial nos nós **Enviar temperatura**, **Enviar erro** e **Enviar boas-vindas**.

**Google Gemini** (opcional): veja a seção [Google Gemini (opcional) e fallback](#google-gemini-opcional-e-fallback).

**OpenWeather** (`OPENWEATHER_API_KEY`)
- Não precisa de credencial no n8n. O nó **Consultar OpenWeather** lê a chave da variável de ambiente com `={{ $env.OPENWEATHER_API_KEY }}`. Basta a variável estar no `.env` (ou no ambiente do servidor) antes de subir o n8n. Se mudar o `.env`, rode `docker compose up -d` de novo.

### 4. Executar

1. Salve o workflow e ative o botão **Active** (ou **Publish**, nas versões mais novas). Ao ativar, o n8n registra o webhook no Telegram.
2. No Telegram, abra o seu bot e mande uma cidade.

## Testes

| Mensagem enviada | Resposta esperada |
|---|---|
| `/start` | 👋 Olá! Eu informo a temperatura atual de qualquer cidade do Brasil. ... |
| `São Paulo,SP,BR` | 🌤️ A temperatura em São Paulo é de XX°C. |
| `Belo Horizonte,MG,BR` | 🌤️ A temperatura em Belo Horizonte é de XX°C. |
| `recife` | 🌤️ A temperatura em Recife é de XX°C. |
| `sp` | 🌤️ A temperatura em São Paulo é de XX°C. |
| `Cidadeinexistente,XX,BR` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |

A temperatura sai arredondada para inteiro e o nome da cidade vem da própria OpenWeather, com acento. Com o Gemini ativo, a frase sai reescrita (ex.: `⛅ O dia em Brasília está agradável com nuvens dispersas e temperatura de 24°C.`), sempre com a mesma cidade e temperatura.

## Segurança

- O JSON do workflow não tem token nem chave: o token do Telegram e a chave do Gemini ficam nas credenciais do n8n, que não são exportadas, e a chave da OpenWeather vem de `$env`.
- O `.env` está no `.gitignore`. No repositório só existe o `.env.example`, com valores de exemplo.
