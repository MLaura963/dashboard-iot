# Dashboard de Monitoramento de Temperatura e Umidade

Este projeto é um dashboard web simples desenvolvido em Flask que consome dados de uma API pública do ThingSpeak e exibe gráficos interativos de temperatura e umidade.

## Funcionalidades

- Consulta dados do canal ThingSpeak via API (últimos 100 registros por padrão)
- Processa os dados recebidos e extrai informações de temperatura e umidade
- Exibe gráficos interativos usando Plotly para visualização dos dados ao longo do tempo
- Mostra os últimos valores registrados de temperatura e umidade

## Tecnologias Utilizadas

- Python 3
- Flask (para servidor web)
- Requests (para consumir API REST)
- Pandas (para manipulação dos dados)
- Plotly (para gráficos interativos)

## Configuração

1. Clone este repositório:
   ```bash
   git clone <url-do-repo>
   cd <nome-do-repo>
