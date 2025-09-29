# Sistema de Execução de APIs via Terminal

Este projeto é um **programa interativo em Python** que permite acessar e executar múltiplas APIs internas por meio de um menu no terminal.  
Ele organiza as chamadas de API em funções específicas, facilitando o suporte e automação de tarefas relacionadas a **domínios, e-mails e quotas**.

---

## 🚀 Funcionalidades
- Autenticação com **usuário e senha**.  
- Menu interativo para seleção de APIs disponíveis.  
- Execução de diferentes rotinas (consultas, alterações de quota, relatórios, etc.).  
- Modularização com bibliotecas auxiliares (`funções_suporte` e `funções_uteis`).  
- Validação de entrada do usuário para evitar erros de execução.  

---

## 📦 Pré-requisitos
- **Python 3.10+**  
- Módulos personalizados:
  - `suporte/funções_suporte.py`  
  - `uteis/funções_uteis.py`  

> ⚠️ Esses módulos devem estar presentes no mesmo diretório ou em pacotes separados para que o programa funcione corretamente.

---

## ⚙️ Instalação

1. Clone este repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/programa-api.git
   cd programa-api
