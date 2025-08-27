# Uma iniciativa Amazônia de Pé + IPAM

Para ampliar o acesso ao debate e aos dados sobre as Florestas Públicas Não Destinadas da Amazônia, a [Amazônia de Pé](https://www.amazoniadepe.org) e o [Instituto de Pesquisa Ambiental da Amazônia (IPAM)](https://ipam.org.br/pt/) desenvolveram o [Observatório de Florestas Públicas](https://deolhonasflorestaspublicas.org.br/).

A plataforma permite explorar mapas de forma simples, possibilitando que qualquer pessoa acompanhe a evolução das destinações dessas áreas.

Ao democratizar esse acesso, a sociedade brasileira passa a se apropriar melhor de um tema central: a proteção da floresta, a garantia dos direitos dos povos tradicionais e o enfrentamento da crise climática.

## Origem e destino dos dados

Todos os meses, o IPAM envia novos dados para a equipe técnica da Amazônia de Pé.  
Esses dados precisam passar por um processo de **ETL** (Extração, Transformação e Carga) para adequação ao formato exigido pelo banco de dados da aplicação.  

Após esse processamento, as informações são inseridas em três tabelas específicas:  

- `desmatamento`  
- `floresta_publica_nao_destinada`  
- `informacao`  

## Procedimento de atualização

Ao receber a planilha do IPAM, o primeiro passo é verificar se a quantidade de linhas da aba **FPND-AREA** corresponde ao número de registros na tabela `floresta_publica_nao_destinada`.  

- Se a planilha apresentar mais registros que o banco de dados, significa que **novas áreas foram adicionadas ou removidas**. Nesse caso, é necessário incluir ou excluir registros na tabela.  
- Por garantia, recomenda-se a **atualização completa da tabela**.  
- Caso a quantidade de registros coincida, não será necessário atualizar essa tabela.  

### Atualizando a tabela `floresta_publica_nao_destinada`

Essa tabela possui a seguinte estrutura de dados:  

- `codigo`  
- `nome`  
- `esfera`  
- `orgao`  
- `estagio`  
- `estado`  
- `ano`  
- `bioma`  
- `geom`  
- `uf`  

A maioria desses campos pode ser obtida diretamente na planilha **FPND-AREA**, onde:  

- `codigo <- ID_IPAM`  
- `esfera <- Governo (Estadual ou Federal)`  
- `geom <- MULTIPOLYGON da área`  
- os demais campos são autoexplicativos.  

Além da planilha, o IPAM também envia o [shapefile](https://en.wikipedia.org/wiki/Shapefile).  
Para visualizar ou conferir esses dados, é possível utilizar o software open-source [QGIS](https://qgis.org/), que permite a leitura do shapefile e a renderização do mapa.  

O shapefile será utilizado para gerar o `MULTIPOLYGON` armazenado na coluna `geom`.  
Para isso, uma alternativa é usar a ferramenta **`ogr2ogr`**, parte da biblioteca GDAL.  
A documentação completa está disponível [aqui](https://gdal.org/en/stable/programs/ogr2ogr.html).  

Exemplo de comando para importar os dados diretamente no PostgreSQL/PostGIS:  

```bash
ogr2ogr -f "PostgreSQL" PG:"host=localhost dbname=nome_do_banco user=usuario password=senha" \
FPND2024_bAmazonia_limpa_IPAM.shp -nln temp_import_geom -t_srs EPSG:4674 -lco GEOMETRY_NAME=geom \
-nlt PROMOTE_TO_MULTI -dim 2 -overwrite
```

Esse comando:

- importa o shapefile diretamente para o banco **PostgreSQL/PostGIS**;  
- cria (ou sobrescreve) a tabela temporária `temp_import_geom`;  
- garante que as geometrias sejam armazenadas como **MultiPolygon**;  
- converte as coordenadas para o sistema de referência **EPSG:4674**;  
- define a dimensão geométrica como **2D** (`-dim 2`).  

> ⚠️ É fundamental manter `-dim 2`. Caso contrário, a renderização do mapa pode não funcionar corretamente.  

Após criar a tabela temporária, verifique os dados importados e, em seguida, carregue-os na tabela original `floresta_publica_nao_destinada` a partir da tabela temporária.  

Exemplo de comando SQL para inserção:  

```sql
INSERT INTO ofpnd.floresta_publica_nao_destinada (
    codigo,
    nome,
    esfera,
    orgao,
    estagio,
    estado,
    ano,
    bioma,
    geom,
    uf
)
SELECT
    t.id_ipam AS codigo,
    t.nome AS nome,
    t.governo AS esfera,
    COALESCE(t.orgao, 'n/a') AS orgao,
    t.estagio AS estagio,
    t.uf AS estado,
    2024 AS ano,
    t.bioma AS bioma,
    t.geom,
    t.uf AS uf
FROM temp_import_geom t;

```

Após concluir a importação dos dados para a tabela principal, exclua a tabela temporária.