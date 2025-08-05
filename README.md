# Explorando Banco de Dados Relacional, Não-Relacional e Normalização
### O que é um banco de dados relacional e um exemplo de uso:
Um banco de dados relacional (SQL) funciona de maneira semelhante a uma biblioteca super organizada: os dados são separados em tabelas, e cada uma delas atua como uma prateleira, enquanto as linhas e colunas são as etiquetas que ajudam a encontrar as informações rapidamente.
No geral, bancos de dados desse tipo são mais requisitados para privilegiar a estruturação e integridade das informações digitais. 

Por exemplo: em um sistema de gestão de vendas, você pode ter uma tabela para clientes, outra para produtos e outra para pedidos — e todas estão interligadas por meio de chaves primárias e estrangeiras.

### O que é um banco de dados não relacional e um exemplo de uso:
O banco de dados não relacional (noSQL) tem a característica principal de armazenar os dados de forma flexível, sem a necessidade de uma estrutura rígida de tabelas.

Eles são muito úteis, por exemplo, para lidar com grandes volumes de dados não estruturados ou semiestruturados, como Posts em redes sociais, Logs de sistemas e Dados de sensores. 
#### RESUMINDO: Os bancos relacionais organizam os dados em tabelas e escalam verticalmente (aumentando o hardware). Já os não relacionais usam formatos como documentos, chave-valor ou grafos e escalam horizontalmente (distribuindo a carga em vários servidores).

### O que é normalização e qual seu objetivo:
A normalização é focada na prevenção de problemas com repetição e atualização de dados, assim como o cuidado com a integridade dos dados. Este modelo resultou em um processo flexível e menos custoso para o armazenamento e processamento de dados.

Mediante a decomposição das relações presentes no banco de dados, este processo busca anomalias, isto é, repetições e redundâncias entre os dados. Ao identificar anomalias, o conjunto de regras da normalização tentará eliminá-las e redefinir as relações afetadas, para que tudo se encaixe em seu devido lugar depois das alterações.

### Tabela Não Normalizada:
|        |                 |               |                   |                    |             |
|--------|-----------------|---------------|-------------------|--------------------|-------------|
| Código | Nome Passageiro | Código de Voo | Origem            | Destino            | Distância   |
| 1      | Larissa         | 100           | Prudente, SP      | Porto Seguro, BA   | 1\.442 km   |
| 2      | Giovanna        | 103           | Florianópolis, SC | Rio de Janeiro, RJ | 1\.895,6 km |


### Normalização da tabela:
#### 1ª FORMA NORMAL (1FN)
Não são permitidos valores duplicados, tampouco campos possuindo mais de um valor simultaneamente. 
| Código | Cidade Origem | Estado Origem  | Cidade Destino | Estado Destino |
|--------|---------------|----------------|----------------|----------------|
| 1      | Prudente      | São Paulo      | Porto Seguro   | Bahia          |
| 2      | Florianópolis | Santa Catarina | Rio de Janeiro | Rio de Janeiro |

| Código | Nome passageiro | Código do Voo | Distância  |
|--------|-----------------|---------------|------------|
| 1      | Larissa         | 100           | 1.442 km   |
| 2      | Giovanna        | 103           | 1.895,6 km |

#### 2ª FORMA NORMAL (2FN)
Remove dependências parciais.
| Código de Voo | Origem        | Destino        |
|---------------|---------------|----------------|
| 100           | Prudente      | Porto Seguro   |
| 103           | Florianópolis | Rio de Janeiro |

| Código | Nome passageiro | Código de Voo |
|--------|-----------------|---------------|
| 1      | Larissa         | 100           |
| 2      | Giovanna        | 103           |

#### 3ª FORMA NORMAL (3FN)
Remove dependências transitivas.
| Código | Código de Voo |
|--------|---------------|
| 1      | 100           |
| 2      | 103           |

### Estrutura Não Relacional

```
[
  {
    "Código": "1",
    
    "Nome do Passageiro": "Larissa",
    "Código de Voo": "100",
    "Origem": "Prudente, SP",
    "Destino": "Porto Seguro, BA",
    "Distância": "1.442 km"
  },
  {
    "Código": "2",
    "Nome do Passageiro": "Giovanna",
    "Código de Voo": "103",
    "Origem": "Florianópolis, SC",
    "Destino": "Rio de Janeiro, RJ",
    "Distância": "1.895,6 km"
  }
]
```
