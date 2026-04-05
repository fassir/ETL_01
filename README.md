
# ETL Santander Dev Week 2023

Bem-vindo ao projeto **ETL Santander Dev Week 2023**! Este repositório apresenta uma solução completa de pipeline ETL (Extract, Transform, Load) desenvolvida para ilustrar, na prática, como dados podem ser extraídos, enriquecidos com inteligência artificial e carregados de volta em sistemas modernos. O contexto simula um desafio real de Data Science no setor bancário, onde a personalização e o uso de IA são diferenciais competitivos.

Neste projeto, você irá:
- Aprender a estruturar e automatizar um fluxo ETL robusto, utilizando as bibliotecas Python mais populares do mercado, como `pandas` e `requests`.
- Integrar APIs REST para consumir e atualizar dados de clientes, demonstrando como conectar diferentes sistemas de forma segura e eficiente.
- Explorar o potencial da IA Generativa (OpenAI/ChatGPT) para criar mensagens de marketing personalizadas, agregando valor ao relacionamento com o cliente.
- Aplicar boas práticas de tratamento, validação e documentação de dados, essenciais para garantir a qualidade e a rastreabilidade das informações.

O pipeline proposto é modular, didático e pode ser facilmente adaptado para outros cenários de negócio, servindo como referência para profissionais e estudantes que desejam dominar as etapas fundamentais de projetos de dados modernos.

Ao final, você terá uma visão clara de como construir pipelines ETL inteligentes, desde a extração de dados brutos até a entrega de insights personalizados, utilizando o que há de mais atual em tecnologia e metodologias de dados.

## Sumário
- [Visão Geral](#visão-geral)
- [Metodologia ETL](#metodologia-etl)
- [Execução do Projeto](#execução-do-projeto)
- [Boas Práticas de ETL](#boas-práticas-de-etl)
- [Como Rodar](#como-rodar)
- [Referências](#referências)

---

## Visão Geral

O pipeline ETL deste projeto segue as etapas:
1. **Extract (Extração):**
   - Leitura de IDs de usuários a partir de um arquivo CSV (`SDW2023.csv`).
   - Consumo de uma API REST (GET) para obter dados detalhados de cada usuário.
2. **Transform (Transformação):**
   - Integração com a API do ChatGPT (OpenAI) para gerar mensagens personalizadas de marketing para cada cliente.
   - Enriquecimento dos dados dos usuários com as mensagens geradas.
3. **Load (Carregamento):**
   - Atualização dos dados dos usuários via API REST (PUT) ou salvamento local dos resultados (CSV/JSON), caso a API esteja indisponível.

## Metodologia ETL

- **Extração:**
  - Utilizar `pandas` para ler dados estruturados (CSV).
  - Utilizar `requests` para consumir APIs REST de forma robusta (tratamento de erros, timeouts, etc).
- **Transformação:**
  - Utilizar IA Generativa para personalização de conteúdo.
  - Garantir que os dados estejam no formato esperado antes de enviar para a próxima etapa.
- **Carregamento:**
  - Preferir APIs REST para integração, mas garantir fallback para persistência local.
  - Validar o sucesso das operações e registrar logs.

## Execução do Projeto

### 1. Pré-requisitos
- Python 3.8+
- Bibliotecas: `pandas`, `requests`, `openai`
- (Opcional) Conta e chave de API OpenAI

### 2. Instalação das Dependências
```bash
pip install pandas requests openai
```

### 3. Estrutura dos Dados
- `SDW2023.csv`: Arquivo com IDs dos usuários.
- API de entrada: [Santander Dev Week 2023 API](https://github.com/digitalinnovationone/santander-dev-week-2023-api)

### 4. Execução do Pipeline

#### Extração
```python
import pandas as pd
import requests

df = pd.read_csv('SDW2023.csv')
user_ids = df['UserID'].tolist()

API_URL = 'https://sdw-2023-prd.up.railway.app'

def get_user(user_id):
    response = requests.get(f'{API_URL}/users/{user_id}')
    if response.status_code == 200:
        return response.json()
    return None

users = [user for user_id in user_ids if (user := get_user(user_id)) is not None]
```

#### Transformação
```python
import openai
openai.api_key = 'SUA_OPENAI_API_KEY'

def generate_ai_news(user):
    completion = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "Você é um especialista em marketing bancário."},
            {"role": "user", "content": f"Crie uma mensagem para {user['name']} sobre a importância dos investimentos (máximo de 100 caracteres)"}
        ]
    )
    return completion.choices[0].message.content.strip('"')

for user in users:
    news = generate_ai_news(user)
    user['news'].append({
        "icon": "https://digitalinnovationone.github.io/santander-dev-week-2023-api/icons/credit.svg",
        "description": news
    })
```

#### Carregamento
```python
def update_user(user):
    response = requests.put(f"{API_URL}/users/{user['id']}", json=user)
    return response.status_code == 200

for user in users:
    success = update_user(user)
    print(f"User {user['name']} updated? {success}!")
```

> **Nota:** Caso a API esteja fora do ar, salve o resultado em um arquivo local:
```python
import json
with open('users_enriched.json', 'w', encoding='utf-8') as f:
    json.dump(users, f, ensure_ascii=False, indent=2)
```

## Boas Práticas de ETL
- **Validação de Dados:** Sempre valide os dados extraídos antes de transformar ou carregar.
- **Tratamento de Erros:** Implemente tratamento de exceções para falhas de rede, API ou dados inconsistentes.
- **Logs:** Registre logs das operações para auditoria e troubleshooting.
- **Modularização:** Separe as funções de extração, transformação e carregamento para facilitar manutenção e testes.
- **Documentação:** Comente o código e mantenha um README atualizado.
- **Segurança:** Nunca exponha chaves de API em repositórios públicos.

## Como Rodar
1. Clone este repositório e navegue até a pasta do projeto.
2. Instale as dependências.
3. Adicione sua chave da OpenAI no código.
4. Execute o pipeline ETL conforme os exemplos acima.

## Referências
- [Santander Dev Week 2023 API](https://github.com/digitalinnovationone/santander-dev-week-2023-api)
- [OpenAI API Docs](https://platform.openai.com/docs/api-reference/introduction)
- [Pandas Documentation](https://pandas.pydata.org/)
- [Requests Documentation](https://docs.python-requests.org/)

---

Este projeto é um exemplo educacional e pode ser adaptado para diferentes cenários de ETL e integração com IA.