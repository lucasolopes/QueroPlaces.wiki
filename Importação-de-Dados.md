# Importação de Dados DNE

## Método de Conversão

O projeto utiliza um script SQL único na raiz para converter dados do formato MDB (Microsoft Access) para tabelas PostgreSQL.

## Pré-requisitos

- Arquivo MDB original do DNE
- Ferramentas de conversão MDB para PostgreSQL
- Acesso ao banco de dados PostgreSQL

## Processo de Conversão

1. Extração de dados do arquivo MDB
2. Transformação para formato PostgreSQL
3. Carga direta via script SQL
4. Validação dos registros importados

## Considerações Importantes

- Script localizado na raiz do projeto
- Conversão direta de tabelas MDB
- Suporta estrutura do Diretório Nacional de Endereços
- Importação ocorre na inicialização do container

## Tabelas Convertidas

- Localidades
- Logradouros
- Bairros
- Grandes Usuários
- Unidades Operacionais
- Caixas Postais

## Limitações Atuais

- Importação única na inicialização
- Sem suporte a atualizações incrementais
- Dependência de arquivo MDB pré-configurado

## Recomendações

- Manter arquivo MDB atualizado
- Verificar integridade dos dados antes da importação
- Realizar backup do banco de dados
- Validar registros após importação