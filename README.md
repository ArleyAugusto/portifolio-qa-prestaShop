# Testes Manuais - PrestaShop Demo

Este repositório contém os testes manuais realizados no site **PrestaShop Demo**.

## 🔹 Objetivo

O objetivo foi **validar as principais funcionalidades e fluxos do e-commerce**, abrangendo os seguintes escopos:

- **Home**  
- **Autenticação** (Login, Cadastro e Logout)  
- **Catálogo (PLP)**  
- **Página de Produto (PDP)**  
- **Carrinho de Compras**  
- **Checkout**  
- **Painel da Conta do Usuário**  
- **Responsividade do Site**  
- **Tradução do Site**

---

## 🔹 Ferramentas utilizadas

- Excel: para registro dos **casos de teste**
- Prints/screenshots (ScreenPreeso): como evidência da execução dos testes

---

## 🔹 Estrutura do repositório

- **Test_Cases_PrestaShop.xlsx**  
  Contém todos os casos de teste documentados.

- **Evidências/**  
  Pasta com os prints organizados por escopo, mostrando o resultado esperado e o obtido.

---

## 🔹 Observação sobre automação

O site demo oficial (`https://demo.prestashop.com/#/en/front`) carrega o conteúdo **dentro de um iframe hospedado em outro domínio**, ou seja, **cross-origin**.  

Devido a **restrições de segurança do navegador (CORS)**, não foi possível automatizar os testes com Cypress ou outras ferramentas de E2E, porque:

- O Cypress **não consegue acessar elementos dentro de iframes cross-origin**.
- Comandos como `cy.get()` ou `cy.contains()` não funcionam neste cenário.

> Por esse motivo, todos os testes registrados neste repositório são **manuais**.

---

👤 **Arley Augusto**  
📧 E-mail: [arley.it@icloud.com](mailto:arley.it@icloud.com)  
🔗 LinkedIn: [www.linkedin.com/in/arleyaugusto](https://www.linkedin.com/in/arleyaugusto)