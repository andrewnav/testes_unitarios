# Agente de IA para Geração de Testes Unitários

## Descrição do Projeto

Este repositório documenta um projeto de **agente de Inteligência Artificial** que, a partir de um código-fonte em Python, gera automaticamente **testes unitários** com a biblioteca **pytest**. O projeto demonstra a aplicação de **IA generativa** para auxiliar no desenvolvimento de software e no controle de qualidade.

Devido à flexibilidade do desafio, esta entrega foca na documentação detalhada dos conceitos, refletindo sobre a arquitetura da solução e os aprendizados.

---

### Tecnologias-Chave

* **LangChain:** Framework utilizado para orquestrar o agente de IA, facilitando a comunicação com os modelos de linguagem.
* **Azure OpenAI:** Plataforma que hospeda o modelo de IA (Azure ChatGPT), responsável por analisar o código e gerar os testes.
* **Pytest:** Biblioteca de testes unitários do Python, usada para a criação e execução dos testes gerados.

---

### A Jornada do Agente

O fluxo de trabalho do agente pode ser dividido em três etapas lógicas:

1.  **Entrada do Código-Fonte:** O agente recebe um trecho de código Python como entrada.
2.  **Engenharia de Prompt:** Esta é a etapa mais crítica. Um prompt cuidadosamente elaborado é enviado à IA, instruindo-a a atuar como um engenheiro de software e a gerar testes unitários com base no código fornecido. O prompt especifica que os testes devem cobrir casos de sucesso e de falha, e que a saída deve ser em um formato de arquivo Python puro, usando a sintaxe do `pytest`.
3.  **Saída dos Testes:** A IA retorna o código dos testes, que pode ser salvo em um arquivo `test_<nome_do_arquivo>.py` e executado automaticamente.

### Exemplos de Uso

Para demonstrar o funcionamento do agente, foram criadas duas funções simples que seriam usadas como entrada.

* **Código-fonte de Exemplo (`src_code/operacoes.py`)**
    ```python
    def soma(a, b):
        """Retorna a soma de dois números."""
        return a + b

    def divisao(a, b):
        """Retorna a divisão de a por b. Lança um erro se b for zero."""
        if b == 0:
            raise ValueError("Não é possível dividir por zero.")
        return a / b
    ```

* **Teste Gerado pelo Agente (`tests/test_operacoes.py`)**
    ```python
    import pytest
    from src_code.operacoes import soma, divisao

    def test_soma_casos_sucesso():
        assert soma(2, 3) == 5
        assert soma(-1, 1) == 0
        assert soma(0, 0) == 0

    def test_divisao_casos_sucesso():
        assert divisao(10, 2) == 5.0
        assert divisao(5, 2) == 2.5
        assert divisao(-6, 3) == -2.0

    def test_divisao_casos_falha():
        with pytest.raises(ValueError, match="Não é possível dividir por zero."):
            divisao(10, 0)
    ```

### Próximos Passos

Esta entrega documenta minha compreensão dos conceitos. No futuro, pretendo implementar a solução completa, integrando a **LangChain** e o **Azure OpenAI** para que o agente seja totalmente funcional.

---

### Autor

* Andrew Navarro - (https://www.linkedin.com/in/navarroandrew/)