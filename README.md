# Gere Vendas: estudo de caso

Sistema de gestão para MEI e pequenos negócios, feito para quem nunca usou um sistema.

**[Acessar o site](https://gerevendas.com.br)** · O código-fonte é privado.

![Página inicial do Gere Vendas](assets/tela-inicial.png)

## O problema

Pequenos lojistas precisam controlar vendas, estoque, caixa e notas fiscais, mas costumam travar em termos técnicos e telas complexas.

## A solução

| Área | O que faz |
|---|---|
| Vendas | PDV com leitor de código de barras, Pix com valor no QR Code, troco e fiado |
| Estoque | Custo médio, alerta de mínimo, combos e entrada de compras por XML |
| Financeiro | Contas a pagar e receber, fluxo de caixa, DRE e conciliação OFX |
| Fiscal | Módulo para NFC-e, NF-e e NFS-e Nacional |
| Marketing | Artes de promoção prontas para redes sociais e impressão |
| Aprendizado | Aulas animadas, tour guiado na tela real e glossário em linguagem simples |

## Arquitetura

```mermaid
flowchart TD
    U[Lojista] --> R[Roteador e controllers]
    R --> S[Serviços de negócio]
    S --> D[(MySQL, dados separados por empresa)]
    S --> F[Módulo fiscal]
    S --> P[Pix e cobrança]
    F --> G[SEFAZ e NFS-e Nacional]
```

## Decisões técnicas

- **Multiempresa:** isolamento por empresa nas consultas, com planos e limites de uso.
- **Fiscal testável:** os testes assinam o XML da NF-e e da NFC-e e o validam no esquema oficial, sem depender de rede.
- **Segurança:** senha do certificado digital criptografada com AES-256-GCM, proteção CSRF, limite de tentativas de login e código fora da pasta pública.
- **Pouca dependência:** PHP sem framework pesado e gráficos em SVG próprio, para rodar em hospedagem simples.

## Tecnologias

PHP 8.1+, MySQL, SQLite, Alpine.js, NFePHP, AbacatePay.

---

Desenvolvido por [Marcos Costa](https://github.com/marcoscostaengineer).
