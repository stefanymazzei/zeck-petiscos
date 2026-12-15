<div align="center">

# 🐾 Zeck Petiscos - Nutrição Natural & Artesanal para Cães

**Comida saudável, limpa e sustentável feita sob medida para o seu melhor amigo viver mais.**

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript%20(ES6+)-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![ViaCEP API](https://img.shields.io/badge/API-ViaCEP-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![i18n](https://img.shields.io/badge/i18n-PT%20%7C%20EN%20%7C%20ES-132A1C?style=for-the-badge)

<br/>

[🔗 Ver Demonstração Online](#) • [✨ Funcionalidades](#-funcionalidades-principais) • [💻 Linguagens & Stack](#-linguagens-e-tecnologias-utilizadas) • [🧪 Guia de Teste](#-guia-rápido-para-testar)

</div>

---

## 📖 Sobre o Projeto

O **Zeck Petiscos** é uma aplicação web completa de e-commerce e experiência interativa desenvolvida com foco em **UI/UX Design**, **engenharia front-end moderna** e **arquitetura centrada no usuário**.

Inspirado na história real de cuidado e resgate do cãozinho Zeck, o projeto vai além de uma landing page institucional: ele oferece um **simulador interativo de receitas artesanais ("O Pote do Chef")**, cálculo nutricional em tempo real, checkout inteligente com consulta de CEP via API e uma área completa do cliente com **Diário do Pet** e histórico de pedidos.

> 💡 *Projeto desenvolvido originalmente na disciplina de Desenvolvimento de Sistemas e evoluído para portfólio profissional com recursos de produto real.*

---

## 💻 Linguagens e Tecnologias Utilizadas

O projeto foi construído **100% com tecnologias web nativas (Vanilla Stack)**, sem dependência de frameworks ou bibliotecas externas pesadas, demonstrando domínio sólido dos fundamentos da web, manipulação avançada do DOM e performance máxima:

| Linguagem / Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 (Semântico)** | Estruturação acessível das seções, formulários, modais interativos e atributos `data-i18n` para internacionalização. |
| **CSS3 (Moderno)** | Design System completo com variáveis (`:root`), Flexbox, CSS Grid, animações fluidas, efeitos *glassmorphism*, botões *squircle* e responsividade. |
| **JavaScript (ES6+)** | Lógica de negócio do simulador nutricional, gerenciamento de estado, persistência em `localStorage`, leitura de arquivos (`FileReader`), internacionalização dinâmica (`i18n`) e integração assíncrona (`fetch` / `async-await`). |
| **API REST (ViaCEP)** | Consumo de API externa para preenchimento automático de endereço e cálculo dinâmico de frete por CEP. |

---

## ✨ Funcionalidades Principais

### 🥣 1. Simulador Interativo — *"O Pote do Chef"*
* **Montagem Visual Dinâmica:** Adicione ou remova ingredientes naturais (*Cenoura Orgânica, Abóbora Cabotiá, Ovo Caipira, Batata-Doce, Espinafre Baby e Sardinha Fresca*) e visualize os itens aparecendo dentro da tigela em tempo real.
* **Equilíbrio Nutricional Inteligente:** Barras de progresso dinâmicas calculam instantaneamente os níveis de **Proteínas**, **Fibras** e **Energia**, concedendo o selo *"Aprovado pelo Chef Zeck"* quando a combinação atinge o equilíbrio ideal.
* **Cálculo Proporcional de Peso e Preço:** Cada porção adicionada atualiza automaticamente a gramatura total do pacote artesanal e o valor final da receita.
* **Alerta de Restrições Alimentares:** Integração direta com o perfil do cão — caso o pet tenha alergia cadastrada a algum ingrediente, o simulador exibe um alerta preventivo.

### 🛒 2. Checkout Inteligente & Experiência de Compra
* **Consulta de CEP Real (API ViaCEP):** Preenchimento automático de endereço (Rua, Bairro e Cidade/UF) ao digitar o CEP, com cálculo dinâmico de frete e prazo de entrega (incluindo regra de **Frete Grátis**).
* **Assinatura Mensal & Cupons:** Opção de recorrência com **15% OFF** e campo funcional de cupom de desconto (`ZECK10` para **10% OFF**).
* **Múltiplas Formas de Pagamento:** Suporte visual e seleção para **Pix**, **Cartão de Crédito**, **Cartão de Débito** e **Boleto para Empresas**.

### 🔐 3. Autenticação & Área do Cliente (*"Meu Perfil & Diário do Pet"*)
* **Login Ágil e Social:** Modal compacto com login tradicional, cadastro, botões de **Login Social (Google e Facebook)** e modo **Conta Demo (1 clique)** para testes rápidos.
* **Gestão do Tutor & Entrega:** Edição e persistência de dados pessoais e endereço completo no `localStorage`.
* **Ficha & Diário do Pet:** Upload de foto do cachorro, dados de nascimento, peso, clínica veterinária de referência, carteirinha de vacinação dinâmica, alergias alimentares e mural de fotos.
* **Histórico de Pedidos com "Repetir Receita":** Registro completo de todas as encomendas realizadas (data, endereço, ingredientes, peso, assinatura e valor) com botão de **1 clique** para recarregar a mesma receita no pote.

### 🌍 4. Internacionalização (`i18n`) & Design System
* **Suporte Multi-idiomas:** Alternância instantânea entre **Português (BR)**, **English** e **Español** diretamente na barra de navegação.
* **Direção de Arte Editorial:** Identidade visual artesanal combinando paleta verde-floresta (`#132a1c`), tons creme e terrosos, tipografia serifada elegante e micro-interações fluidas.

---

## 📁 Estrutura de Pastas

```text
zeck-petiscos/
├── index.html          # Estrutura principal, seções institucionais, simulador e modais
├── css/
│   └── style.css       # Design system, responsividade, animações e componentes
├── js/
│   ├── script.js       # Lógica do simulador nutricional, ViaCEP, checkout e localStorage
│   └── i18n.js         # Dicionário de traduções (PT-BR, EN, ES)
├── assets/
│   └── img/            # Imagens dos ingredientes, hero banner e avatares
└── README.md           # Documentação do projeto
```

---

## 🚀 Como Executar o Projeto

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/seu-usuario/zeck-petiscos.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd zeck-petiscos
   ```

3. **Execute no navegador:**
   * Abra o arquivo `index.html` diretamente no seu navegador favorito, ou utilize a extensão **Live Server** no VS Code para rodar em ambiente local (`http://127.0.0.1:5500`).

---

## 🧪 Guia Rápido para Testar (Recrutadores & Avaliadores)

1. Clique em **Login** no menu superior e selecione **"Entrar com Conta Demo"** (ou **Continuar com Google**) para acessar instantaneamente o perfil configurado.
2. Abra **Minha Conta** no topo para explorar a **Ficha do Pet**, cadastrar vacinas, alergias e visualizar pedidos anteriores.
3. Vá até **Montar Petisco**, adicione ingredientes ao pote até conquistar o selo **"Aprovado pelo Chef Zeck"** e clique em **Preparar este petisco**.
4. No checkout, teste o CEP (ex: `01310-100`), aplique o cupom **`ZECK10`**, ative a assinatura mensal e finalize o pedido para vê-lo salvo no **Histórico de Pedidos**.
5. Experimente alternar o idioma no canto superior direito entre **PT**, **EN** e **ES**.

---

<div align="center">

Desenvolvido com carinho e dedicação por **Stefany Mazzei**

[![Email](https://img.shields.io/badge/Email-stefanymsc64%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:stefanymsc64@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-(11)%2097486--6465-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/5511974866465)

</div>
