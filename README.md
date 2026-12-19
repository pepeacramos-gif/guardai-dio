# 🛡️ GuardAI — Agente Inteligente de Análise de Vulnerabilidades (AppSec)

Projeto final desenvolvido durante o bootcamp **Santander Cibersegurança — Do Zero à Prática** na plataforma **DIO (Digital Innovation One)**. O **GuardAI** é um agente baseado em Inteligência Artificial Generativa desenvolvido em **Python** para auxiliar equipes de Segurança da Informação e Desenvolvimento (DevSecOps / AppSec) na identificação, classificação e remediação de vulnerabilidades em trechos de código, queries e logs.

---

## 🎯 Funcionalidades e Arquitetura

Utilizando o SDK oficial do Google Gemini (`google-genai`) e técnicas de **Prompt Engineering** direcionadas à segurança ofensiva e defensiva, o agente recebe uma entrada suspeita e gera um relatório técnico padronizado contendo:

1. **🔍 Identificação da Vulnerabilidade:** Diagnóstico técnico da falha encontrada (ex.: *SQL Injection*, *XSS*, *Hardcoded Secrets*).
2. **⚠️ Severidade e Impacto (Tríade CID):** Classificação de criticidade (Baixa, Média, Alta ou Crítica) com análise de impacto em **Confidencialidade**, **Integridade** e **Disponibilidade**.
3. **🛠️ Recomendação e Código Corrigido:** Refatoração segura aplicando boas práticas de desenvolvimento (como *Prepared Statements* / consultas parametrizadas).
4. **✅ Validação da Correção:** Estratégias práticas para testar e confirmar a mitigação (testes negativos e análise estática SAST com ferramentas como `bandit`).

---

## 📂 Estrutura do Repositório

* `guardai.py` — Código-fonte principal do agente em Python.
* `requirements.txt` — Dependência do projeto (`google-genai`).
* `images/` — Captura de tela demonstrando a execução real e o relatório gerado pelo GuardAI.

---

## 💻 Código-Fonte (`guardai.py`)

```python
import os
from google import genai
from google.genai import types

# A chave de API é carregada automaticamente via variável de ambiente GEMINI_API_KEY
client = genai.Client()

SYSTEM_PROMPT = """
Você é o GuardAI, um agente especialista em Cibersegurança Ofensiva e Defensiva (AppSec).
Ao receber um trecho de código, query, comando ou log, você deve analisar e responder estritamente neste formato estruturado:

1. 🔍 Vulnerabilidade(s) Identificada(s): Nome técnico (ex: SQL Injection, XSS, Hardcoded Secret) e explicação clara.
2. ⚠️ Severidade e Impacto (CID): Classifique (Baixa, Média, Alta ou Crítica) e explique o impacto na Confidencialidade, Integridade e Disponibilidade.
3. 🛠️ Recomendação e Código Corrigido: Mostre como corrigir a falha de forma segura.
4. ✅ Como Validar a Correção: Passos rápidos para testar se a falha foi mitigada.
"""

def analisar_alvo(entrada_usuario: str) -> str:
    response = client.models.generate_content(
        model="gemini-3.5-flash-lite",
        contents=entrada_usuario,
        config=types.GenerateContentConfig(
            system_instruction=SYSTEM_PROMPT,
            temperature=0.2,
        ),
    )
    return response.text

if __name__ == "__main__":
    print("=" * 60)
    print("🛡️  GuardAI - Agente Inteligente de Análise de Vulnerabilidades")
    print("=" * 60)

    codigo_teste = """
    def autenticar_usuario(cursor, usuario, senha):
        query = f"SELECT * FROM usuarios WHERE login = '{usuario}' AND senha = '{senha}'"
        cursor.execute(query)
        return cursor.fetchone()
    """

    print("\n[+] Analisando trecho de código suspeito...\n")
    print(codigo_teste)
    print("-" * 60)

    resultado = analisar_alvo(f"Analise o seguinte código Python:\n{codigo_teste}")
    print(resultado)
```

---

## 🚀 Como Executar Localmente

1. **Clone o repositório e instale a dependência:**
   ```bash
   git clone https://github.com
   cd GuardAI
   pip install google-genai
   ```

2. **Configure sua chave de API (sem expô-la no código):**
   * **Linux / macOS:** `export GEMINI_API_KEY="sua_chave_aqui"`
   * **Windows (PowerShell):** `$env:GEMINI_API_KEY="sua_chave_aqui"`

3. **Execute o agente:**
   ```bash
   python3 guardai.py
   ```

---

## 📊 Resultado Obtido em Laboratório

Na execução de teste, o **GuardAI** analisou uma função de autenticação em Python vulnerável a **SQL Injection** (devido à concatenação direta de variáveis via `f-string`), classificou o risco como **Crítico** e gerou a correção utilizando **Parameterized Queries** (`%s`):

<img width="1919" height="1035" alt="01-guardai-em-execucao" src="https://github.com/user-attachments/assets/5478e8da-3df5-4d88-8b4b-625c3f1c0d3e" />
