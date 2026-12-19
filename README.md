# Monitor de Risco de Queimadas — NASA FIRMS

Projeto web para explorar focos de calor e estimar indicadores de risco local com base em registros históricos do NASA FIRMS.

## Visão geral
A interface apresenta um mapa interativo, permite selecionar uma região e ajustar parâmetros de análise, como raio e janela de tempo.

O servidor Python consulta dados do FIRMS, organiza registros por células geográficas e período, e armazena o histórico local em arquivo JSON.

## Tecnologias
- HTML, CSS e JavaScript.
- Leaflet e Leaflet.heat para visualização geográfica.
- Python (biblioteca padrão).
- NASA FIRMS API.

## Pré-requisitos
- Python 3.
- Chave de acesso da API NASA FIRMS (FIRMS_MAP_KEY).

## Preparar os dados
Defina a variável de ambiente com sua chave e execute:

```bash
# Linux / macOS
export FIRMS_MAP_KEY="SUA_CHAVE"

# Windows PowerShell
$env:FIRMS_MAP_KEY="SUA_CHAVE"

python server.py fetch 3
```

A coleta pode levar algum tempo. O script foi preparado para retomar lotes já processados.

## Executar
Com o histórico disponível:

```bash
python server.py
```

Abra http://localhost:8000.

## Arquivos principais
| Arquivo | Finalidade |
| --- | --- |
| index.html | Interface do mapa e controles |
| server.py | Coleta, armazenamento e disponibilização dos dados |

## Interpretação e limitações
As estimativas dependem da cobertura, qualidade, período e disponibilidade dos dados históricos. Não devem ser interpretadas como previsão oficial, alerta operacional ou substituto de informações das autoridades.

## Segurança
Não publique sua chave FIRMS. Mantenha-a em variável de ambiente e nunca a inclua no código ou em commits.

Projeto de **iMarcia360**.