

# 📝 Manual de Utilização – Contador de Bytes COBOL  
**Autor:** Rafael Matos (Bruxo)  

---

## 📌 Descrição  
Este utilitário permite analisar um **copybook COBOL** e gerar:  
- O tamanho em bytes de cada variável.  
- O mock string correspondente.  
- A soma total de bytes.  
- Uma string final unindo todos os mocks.  

---

## 🚀 Modo de uso  

### Sintaxe  
```
contador.exe <arquivo_copybook> [-v]
```

### Argumentos  
- `<arquivo_copybook>` → Caminho do copybook a ser analisado.  
- `-v` *(opcional)* → Inclui **barras (`/`)** na string final gerada, separando cada mock.  

---

## 📊 Exemplos  

### 1. Rodar sem separador de barras  
```
contador.exe CLIENTE.cpy
```
Saída final da string mock (sem barras):  
```
XXXXX99999ABC123
```

---

### 2. Rodar com separador de barras  
```
contador.exe CLIENTE.cpy -v
```
Saída final da string mock (com barras):  
```
XXXXX/99999/ABC123/
```

---

## 📋 Saída detalhada no terminal  
O programa mostra uma tabela com:  

- Nome da variável  
- Cláusula PIC  
- Quantidade de bytes  
- Se possui REDEFINES  
- Mock gerado  

E ao final:  
- **TOTAL de bytes**  
- **STRING MOCK final**  

---

## ⚠️ Observações  
- Caso haja `REDEFINES`, o campo é exibido mas não entra na string mock final.  
- O programa suporta **alfanuméricos (X)** e **numéricos (9, S9, V9)**.  
- Literais `VALUE` definidos no copybook são respeitados, quando presentes.

## ⚠️ Limitações Conhecidas
- Não interpreta OCCURS expandindo os mocks, apenas conta bytes. 
- Não trata COMP, COMP-3 e outros tipos binários
- Não gera estrutura hierárquica, apenas string linear 

