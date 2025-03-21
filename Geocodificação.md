# Geocodificação no QueroPlaces

## Introdução

A geocodificação é um processo crucial no QueroPlaces que converte endereços em coordenadas geográficas e vice-versa.

## Componentes Principais

### Serviços de Geocodificação
- **Geocodificação Direta**: Endereço para Coordenadas
- **Geocodificação Reversa**: Coordenadas para Endereço
- **Precisão**: Baseada no Diretório Nacional de Endereços (DNE)

## Estratégias de Geocodificação

### 1. Fontes de Dados
- Banco de dados dos Correios
- Tabelas geoespaciais do PostgreSQL
- Coordenadas aproximadas por UF

### 2. Métodos de Conversão
- **Exato**: Uso de coordenadas registradas
- **Aproximado**: Interpolação baseada em localidade/UF
- **Fallback**: Coordenadas do centro da UF

## Implementação Técnica

### Conversão de Coordenadas
- Biblioteca: NetTopologySuite
- Sistema de Referência: SRID 4326 (WGS84)
- Métodos:
  - Conversão de Lat/Long para Ponto
  - Cálculo de distâncias (Haversine)

### Caching
- Redis para armazenamento de resultados
- Chave: Hash das coordenadas/endereço
- Tempo de expiração: 30 dias

## Casos de Uso

### Geocodificação Direta
```csharp
var coordenadas = await _geocodingService.GeocodeAddress(endereco);
```

### Geocodificação Reversa
```csharp
var endereco = await _geocodingService.ReverseGeocode(latitude, longitude);
```

## Limitações e Precisão

- Precisão varia conforme disponibilidade de dados
- Áreas rurais podem ter menor precisão
- Coordenadas são aproximadas quando não há dados exatos

## Melhorias Futuras

- Integração com APIs de geocodificação externas
- Técnicas avançadas de interpolação
- Suporte a mais detalhes geográficos

## Considerações de Performance

- Cache distribuído
- Consultas otimizadas
- Processamento assíncrono
- Limites de requisições