# Python AI Travel Agent

Agente de IA para planejamento de viagens desenvolvido com Python e LangChain durante o NLW Journey da Rocketseat.

## 🚀 Tecnologias

- **Python**: Linguagem principal
- **LangChain**: Framework para aplicações de IA
- **OpenAI**: API de IA para processamento de linguagem natural
- **Chroma**: Banco de dados vetorial
- **Docker**: Containerização da aplicação

## 📁 Estrutura do Projeto

```
python-ai-travel-agent/
├── travelAgent.py  # Agente principal de IA
├── requirements.txt # Dependências Python
├── Dockerfile      # Configuração Docker
└── try.curl       # Exemplos de uso da API
```

## ⚙️ Configuração

1. Configure as variáveis de ambiente:

```bash
export OPENAI_API_KEY="sua-chave-api-aqui"
```

2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Execute o agente:

```bash
python travelAgent.py
```

## 🎯 Funcionalidades

- **Research Agent**: Pesquisa informações sobre destinos
- **Document Loader**: Carrega dados relevantes da web
- **Supervisor Agent**: Coordena e sintetiza informações
- **Vector Store**: Armazena e recupera documentos relevantes

## 🌐 Endpoints

A aplicação pode ser executada como função Lambda da AWS para criar uma API de planejamento de viagens.

## 📝 Licença

Este projeto foi desenvolvido durante o NLW Journey da Rocketseat.
