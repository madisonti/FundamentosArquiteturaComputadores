# FundamentosArquiteturaComputadores
# 💻 MAPA - Fundamentos e Arquitetura de Computadores

## 📄 Descrição do Projeto

Este repositório contém a resolução da Atividade de Estudos - MAPA (Material de Avaliação Prática de Aprendizagem) da disciplina de **Fundamentos e Arquitetura de Computadores**.

A atividade visa aplicar os conceitos de **conversões numéricas** e **circuitos digitais**, utilizando como base os últimos quatro dígitos do R.A. (Registro Acadêmico) do aluno. O trabalho inclui as etapas de conversão de base (decimal para binário), análise de circuito lógico e conversão final para hexadecimal.

## 👤 Acadêmico

* **Acadêmico:** MADISON SANTOS OLIVEIRA
* **R.A.:** 1760558-5
* **Disciplina:** Fundamentos e Arquitetura de Computadores

---

## 🎯 Etapas da Atividade

A atividade foi dividida nas seguintes etapas:

1.  **Identificação do Número Base:** Utilização dos quatro últimos números do R.A. (ignorando o dígito) .
2.  **Conversão para Binário (16 bits):** Conversão do número base para sua representação binária de 16 dígitos, incluindo a apresentação dos cálculos.
3.  **Análise de Circuito Digital:** Aplicação dos 16 dígitos binários (da conversão anterior) nas entradas do circuito fornecido para determinação das 4 saídas (S1, S2, S3, S4).
4.  **Conversão para Hexadecimal:** Conversão do binário de 4 dígitos resultante das saídas (S) para o valor em hexadecimal.

## 🔢 Resolução (Exemplo com R.A.: 1760558-5)

### 1. Número Base

Quatro últimos dígitos do R.A. (ignorando o dígito):
> **0558**

### 2. Conversão para Binário (16 bits)

O número base (0558) foi convertido para binário com 16 bits.

**Cálculos da Conversão (Decimal para Binário - Método das Divisões Sucessivas por 2):**
_(Os cálculos devem ser incluídos aqui, conforme a resolução. Exemplo parcial do documento: )_

* $0558 / 2 = 0279$ resto $(0)$
* $0279 / 2 = 0139$ resto $(1)$
* $0139 / 2 = 69$ resto $(1)$
* $69 / 2 = 34$ resto $(1)$
* $34 / 2 = 17$ resto $(0)$
* $17 / 2 = 8$ resto $(1)$
* $8 / 2 = 4$ resto $(0)$
* $4 / 2 = 2$ resto $(0)$
* $2 / 2 = 1$ resto $(0)$

**Resultado Binário de 16 dígitos:**
> **0000 0010 0010 1110** (Completado com zeros à esquerda para 16 bits)

### 3. Análise do Circuito Digital

O resultado binário de 16 bits foi aplicado nas entradas (1 a 16) do circuito lógico fornecido.

**Entradas ($E_1$ a $E_{16}$):**
> 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1, 1, 1, 0

**Saídas Finais (S1, S2, S3, S4):**
_(As 4 saídas devem ser preenchidas aqui após a análise do circuito)._

<img width="577" height="199" alt="Image" src="https://github.com/user-attachments/assets/cf31a6ac-77ca-4250-8601-e87dfda83228" />
 <br>
<img width="473" height="177" alt="Image" src="https://github.com/user-attachments/assets/78300205-f09e-4660-a2cc-2534ab200340" />
    </br>
    <br>
<img width="512" height="180" alt="Image" src="https://github.com/user-attachments/assets/8184f3dc-5b53-4473-9ca4-0e048f8f049d" />
         </br>

<img width="517" height="195" alt="Image" src="https://github.com/user-attachments/assets/fde79fd2-fe98-4449-a8e2-44602fa9dba7" />

**Binário das Saídas (S):**
> **[S1=1 S2=0 S3=0 S4=1]**

### 4. Conversão para Hexadecimal

O número binário de 4 algarismos (resultado das saídas S) foi convertido para hexadecimal.

**Exemplo do Documento:**
> O binário `1001` equivale a `9` em hexadecimal.

**Resultado Final (Hexadecimal):**
> **1001 - 9**

---

## 📚 Referências

* NOEL, Andr Abdala. **Fundamentos e Arquitetura de Computadores**. UNICESUMAR, 2019.
* Wikilivros. Eletrônica digital/Circuitos Digitais. Online. Disponível em: < https://pt.wikibooks.org/wiki/Eletr%C3%B4nica_Digital/Circuitos_Digitaisl >. Acesso em: 23 jan. 2019.
