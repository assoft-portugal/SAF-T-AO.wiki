# Visão Geral

Este schema XML define a estrutura para o Ficheiro de Auditoria Standard para Fins Fiscais (SAF-T) para Angola. Foi concebido para padronizar o formato dos dados fiscais, facilitando a auditoria e a conformidade.

# Namespace

* **Namespace Alvo**: `urn:OECD:StandardAuditFile-Tax:AO_1.01_01`
* **Namespace do Esquema XML**: http://www.w3.org/2001/XMLSchema

# Estrutura

## AuditFile

O elemento raiz do esquema que contém os dados necessários para o ficheiro de auditoria.

* **Tipo**: `xs:complexType`
* **Descrição**: Este elemento encapsula todos os dados do ficheiro de auditoria, incluindo cabeçalho, dados mestres, contabilidade e documentos de faturação. 

### Subelementos: 

* Header
* MasterFiles
* GeneralLedgerEntries
* SourceDocuments

## Header

Contém metadados sobre o ficheiro de auditoria, como a versão, autor e data de criação.

* **Tipo**: `xs:complexType`
* **Descrição**: Este elemento fornece informações essenciais sobre o ficheiro de auditoria, incluindo detalhes da empresa e do software utilizado.

## MasterFiles

Contém dados mestre, como contas do livro razão, clientes, fornecedores, produtos e tabelas de imposto.

* **Tipo**: `xs:complexType`
* **Descrição**: Este elemento agrupa todos os ficheiros mestres necessários para a auditoria.

### Subelementos: 

* GeneralLedgerAccounts: Contas do livro razão.
* Customer: Clientes.
* Supplier: Fornecedores.
* Product: Produtos.
* TaxTable: Tabelas de imposto.

## GeneralLedgerEntries

Contém entradas para o livro razão geral, detalhando todas as transações financeiras.

* **Tipo**: `xs:complexType`
* **Descrição**: Este elemento regista todas as entradas do livro razão geral.

### Subelementos: 

* Journal: Diário.
* Transaction: Transações.

## SourceDocuments

Contém documentos de faturação, como faturas de vendas, faturas de compras e movimentação de mercadorias.

* **Tipo**: `xs:complexType`
* **Descrição**: Este elemento agrupa todos os documentos de origem necessários para a auditoria.

### Subelementos: 

* SalesInvoices: Faturas de vendas.
* PurchaseInvoices: Faturas de compras.
* MovementOfGoods: Movimentação de mercadorias.
* WorkingDocuments: Documentos de conferência.
* Payments: Pagamentos.

## Anotações

O esquema inclui anotações para fornecer informações adicionais sobre os elementos e o seu uso.

* Título: Ficheiro de Auditoria Standard - Angola
* Assunto: Ficheiro de Auditoria Standard - Angola
* Direitos de Autor: Copyright OECD
* Versão: 1.01_01
* Estado: Desenvolvimento
* Autor: AGT - Administração Geral Tributária
* Contribuidores: Vários contribuidores, incluindo ASSOFT, PRIMAVERA, Softpack, entre outros.

## Recursos

* [Tax Exemption Codes](https://github.com/assoft-portugal/SAF-T-AO/wiki/Tax-Exemption-Codes)