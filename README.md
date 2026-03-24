# Agentes para buscar artigos

## Requisitos
 
É necessário ter linux ou mac e ter instalado o omni e o genie:

```bash
curl -fsSL https://raw.githubusercontent.com/automagik-dev/omni/main/install-client.sh | bash
```

```bash
curl -fsSL https://raw.githubusercontent.com/automagik-dev/genie/main/install.sh | bash
```

## Configurar omni

Será necessário estabelecer conexão com o WPP pelo omni e salvar a api key que ele retornará, pois ela só é mostrada uma vez:

```bash
# Authenticate
omni auth login --api-key <your-key>

# WhatsApp — scan QR
omni instances create --name "my-whatsapp" --channel whatsapp-baileys

# Pegar Id da instancia do wpp criado
omni instances list

# Adicionar o id no <id>
omni instances qr <id> --watch

```

Basta escanear o qr code que aparecerá na tela para adicionar dispositivo

## Configurar genie

Altere toda chave do "x-api-key:" para a chave que foi gerada na criação do omni dentro do arquivo do phone-agent, salve o arquivo.

O Genie roda em uma pasta que tenha versionamento com o git, assim que clonar o projeto é possivel adicionar os agentes para ele fazendo:

```bash
genie dir add phone-agent --dir /path/phone-agent
genie dir add research-agent --dir /path/phone-agent
genie dir add keyword-agent --dir /path/keyword-agent
genie dir add ranker-agent --dir /path/ranker-agent
```

O Summary agent não está sendo utilizado para economizar token, porém, caso queira utilizá-lo, basta adicioná-lo no genie e alterar o agente research-agent adicionando uma etapa 3 onde ele irá chamar o summary-agent semelhante ao que é feito na etapa 2

## Últimos passos

Com os agentes adicionados, o whatsapp configurado, basta inicializar o phone-agent:

```bash
genie spawn phone-agent
```

Enviar qualquer mensagem e ele irá pegar a última mensagem do WPP via curl do omni, chamar o research-agent que chama os demais agentes conforme necessário, e, por fim, chamará os outros agentes especializados