# atividade-6
algoritmo "CashbackProgressivo"

// Disciplina  : Lógica de Programação
// Descrição   : Calcula cashback baseado no valor da compra
// Autor(a)    : Nome do Programador
// Data        : 22/05/2024

var
   valorCompra, valorCashback : real

   inicio
      // Entrada de dados
         escreva("Digite o valor total da compra (R$): ")
            leia(valorCompra)

               // Lógica do sistema progressivo
                  se valorCompra > 500 entao
                        valorCashback <- valorCompra * 0.10
                           senao
                                 se (valorCompra >= 200) e (valorCompra <= 500) entao
                                          valorCashback <- valorCompra * 0.05
                                                senao
                                                         valorCashback <- 0
                                                               fimse
                                                                  fimse

                                                                     // Saída de resultados
                                                                        escreval("----------------------------")
                                                                           escreval("Valor da Compra: R$ ", valorCompra:2:2)
                                                                              
                                                                                 se valorCashback > 0 entao
                                                                                       escreval("Cashback Gerado: R$ ", valorCashback:2:2)
                                                                                          senao
                                                                                                escreval("Esta compra não atingiu o valor mínimo para cashback.")
                                                                                                   fimse
                                                                                                      escreval("----------------------------")

                                                                                                      fimalgoritmo
                                                                                                      