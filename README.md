# Automações em Python (Selenium)

Robôs que automatizam tarefas repetitivas no navegador e com documentos.

| Projeto | O que faz | Tecnologias |
|---|---|---|
| [`ProjetoLerPDFPlanilha`](automacoes/ProjetoLerPDFPlanilha) | Lê PDFs, extrai nome e valor, **confere com uma planilha Excel** e, se os valores baterem, preenche um formulário web automaticamente; se não baterem, reporta a divergência | Python · pdfplumber · pandas · Selenium |
| [`AutomacaoWebFormulario`](automacoes/AutomacaoWebFormulario) | Preenche e envia um formulário web automaticamente | Python · Selenium · webdriver-manager |
| [`Chatbot`](automacoes/Chatbot) | Esboço de chatbot (em desenvolvimento) | Python |

## Como rodar
```bash
pip install selenium webdriver-manager pdfplumber pandas openpyxl
cd automacoes/ProjetoLerPDFPlanilha
python automatizador.py
```
O `webdriver-manager` baixa o ChromeDriver correto automaticamente — não é preciso guardar o `.exe` no repositório.

## O que aprendi
Seletores (ID, NAME, XPath), esperas, leitura de PDF e planilhas, e **validação de dados antes de agir** — a mesma lógica de testes automatizados (comparar o esperado com o obtido).

## Próximos passos
- Trocar `time.sleep` por esperas explícitas (`WebDriverWait`)
- Testes automatizados com `pytest`
- Versão com Playwright
