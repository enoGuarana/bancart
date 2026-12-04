# 🍔 Bancart - Cardápio Digital com Inteligência de Vendas

> Um sistema de cardápio digital leve, focado em conversão e retenção de clientes para bares e restaurantes. Integrado diretamente ao WhatsApp.

## 🎯 Sobre o Projeto

O **Bancart** é um protótipo de cardápio digital responsivo para pequenos restaurantes: o cliente filtra itens, monta um carrinho e prepara o pedido em uma mensagem de WhatsApp. Este repositório também contém módulos experimentais de caixa, estoque e comandas; consulte `requisitos.md` para separar o que está implementado do que ainda é necessário. O projeto não mede aumento de vendas ou ticket médio.

### ✨ Principais Funcionalidades

* **⚡ Ultra Leve:** Feito em HTML/CSS/JS puro (Vanilla). Não requer backend complexo nem banco de dados. Carrega instantaneamente em qualquer celular.
* **🛒 Carrinho Dinâmico:** Adição e remoção de itens em tempo real com cálculo automático de subtotal.
* **📲 Pedido via WhatsApp:** O cliente monta o pedido e o sistema gera uma mensagem formatada pronta para enviar ao garçom/balcão.
* **🔍 Busca Inteligente:** Filtro instantâneo de produtos por nome.
* **🏷️ Categorias Navegáveis:** UX otimizada com scroll suave entre seções (Cervejas, Drinks, Petiscos).
* **📢 Pop-ups de Marketing:** Modais configuráveis para "Quem Somos", Promoções ou Avisos importantes.

## 🚀 Estratégias de Vendas Embutidas

Este sistema foi desenvolvido com base no manual *"7 Estratégias para Retenção"*, incluindo:

1.  **Gatilhos de Escassez e Urgência:** Destaque visual para ofertas.
2.  **Facilitador de Decisão:** Fotos grandes e descrições apetitosas.
3.  **Fricção Zero:** Não exige login ou cadastro do cliente para ver o menu.

## 🛠️ Como Usar (Instalação e Configuração)

Este projeto é **"Plug & Play"**. Para utilizar em seu comércio ou de um cliente:

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/enoGuarana/bancart.git](https://github.com/enoGuarana/bancart.git)
    ```

2.  **Personalize o Cardápio:**
    Abra o arquivo `index.html` e edite a constante `cardapio` no final do arquivo:
    ```javascript
    const cardapio = [
        {
            categoria: "Cervejas",
            id_cat: "cervejas",
            itens: [
                { nome: "Heineken", preco: 15.00, descricao: "600ml" },
                // Adicione seus itens aqui
            ]
        }
    ];
    ```

3.  **Configure o WhatsApp:**
    Na função `enviarWhatsApp()`, altere o número de telefone para o do estabelecimento:
    ```javascript
    const tel = "5561999999999"; // Seu número aqui
    ```

4.  **Hospede Gratuitamente:**
    Basta arrastar a pasta do projeto para o [Netlify Drop](https://app.netlify.com/drop) ou ativar o GitHub Pages.

## 📱 Screenshots

<img width="933" height="886" alt="image" src="https://github.com/user-attachments/assets/1ef38535-c04d-4d28-ac49-e50dd8b32a31" />
<img width="1088" height="712" alt="image" src="https://github.com/user-attachments/assets/db5cdab7-12b0-476e-84e3-42e88a85779e" />
<img width="1078" height="682" alt="image" src="https://github.com/user-attachments/assets/d638b118-c3e8-49e4-92e2-6cb5870cd638" />
