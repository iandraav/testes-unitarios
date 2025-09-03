# Automatização da Geração de Testes Unitários com LangChain e Azure ChatGPT

## 📖 Sobre o Projeto

Este projeto, desenvolvido para o Desafio de Projeto da DIO, demonstra como automatizar a criação de testes unitários para código Python utilizando o poder dos Grandes Modelos de Linguagem (LLMs). A solução emprega o framework **LangChain** para orquestrar a interação com um modelo **ChatGPT** hospedado no **Azure OpenAI Service**.

A ideia central é fornecer um script Python como entrada e, como saída, receber um arquivo de teste completo e funcional, acelerando o ciclo de desenvolvimento e garantindo a qualidade do software.

---

## 🎯 Objetivo

O objetivo principal é construir uma ferramenta de linha de comando que lê um arquivo de código-fonte em Python e gera automaticamente os testes unitários correspondentes, cobrindo as funcionalidades e casos de borda (edge cases) daquele código.

---

## 🧠 Conceitos Chave

-   **LLMs para Geração de Código:** Utilização de modelos de linguagem treinados em vastos conjuntos de dados de código para entender a lógica de uma função ou classe e criar código novo e relevante (neste caso, testes).
-   **LangChain:** Um framework que simplifica a criação de aplicações com LLMs, permitindo "encadear" componentes como modelos de linguagem, templates de prompt e parsers de saída.
-   **Azure OpenAI Service:** A plataforma da Microsoft que fornece acesso a modelos de linguagem poderosos da OpenAI (como GPT-4 e GPT-3.5) de forma segura e escalável.
-   **Testes Unitários:** Testes que verificam a menor parte testável de um software (uma função ou um método) de forma isolada para garantir que ela opere como esperado.

---

## 🛠️ Tecnologias Utilizadas

-   **Python 3.10+**
-   **LangChain & LangChain OpenAI:** Para orquestração e conexão com o LLM.
-   **Azure OpenAI Service:** Como provedor do modelo de linguagem.
-   **python-dotenv:** Para gerenciar as chaves de API de forma segura.
-   **unittest:** Biblioteca padrão do Python para a estrutura dos testes.

---

## ⚙️ Configuração do Ambiente

Para executar este projeto, siga os passos abaixo.

### Pré-requisitos

-   Python 3.10 ou superior instalado.
-   Git instalado.
-   Uma conta no Azure com acesso ao **Azure OpenAI Service** e um modelo GPT implementado (deployment). Você precisará das seguintes informações:
    -   `AZURE
