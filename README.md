# Projeto: Cálculo de Desconto em JavaScript

Este projeto demonstra o uso de **funções em JavaScript** com **parâmetros padrão** para calcular o valor final de um produto após aplicar um desconto percentual.

---

## Código

```javascript
function calcularDesconto(preco, desconto = 10) {
    const valorFinal = preco - (preco * desconto / 100);
    return valorFinal;
}

console.log(calcularDesconto(100, 20));
console.log(calcularDesconto(100));
a
