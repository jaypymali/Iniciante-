# Iniciante-
código que verifica certos dados de um determinado banco de dados(fiz como acho que funciona o IBO Vespa em questão de dados), sou totalmente iniciante e um código muito simples 

algoritmo "Primeiro Programa"

var
   A, B, C, D: caractere

procedimento IBO__VESPA1(var n1, n2, n3, n4: caractere)
inicio
escreval("--------------------------------------------------")
escreval("ultiize: dado em alta caso o valor for alto -- ultilize dado em bom estado caso for estiver em bom estado---ultilie dado mediano caso ele for medio----ultilize dado em baixa se ele estiver em alta ")
escreval("e veja a confirmação do valor se esta como da ultima vez o dado")
escreval("--------------------------------------------------")
   escreval("Digite o dado 1: ")
   leia(n1)
   escreval("Digite o dado 2: ")
   leia(n2)
   escreval("Digite o dado 3: ")
   leia(n3)
   escreva("Digite o dado 4: ")
   leia(n4)

   se n1 = "dado em alta" entao
      escreval("dado correspondente A")
   senao
      escreval("não correspondente a A, deve ser revisto")
   fimse

   se n2 = "dado em bom estado" entao
      escreval("dado correspondente B")
   senao
      escreval("não correspondente a B, deve ser revisto")
   fimse

   se n3 = "dado mediano" entao
      escreval("dado correspondente C")
   senao
      escreval("não correspondente a C, deve ser revisto")
   fimse

   se n4 = "dado em baixa" entao
      escreval("dado correspondente D")
   senao
      escreval("não correspondente a D, deve ser revisto")
   fimse

   se (n1 = n2) e (n2 = n3) e (n3 = n4) entao
      escreval("dados iguais")
   senao
      se (n1 <> n2) e (n1 <> n3) e (n1 <> n4) e (n2 <> n3) e (n2 <> n4) e (n3 <> n4) entao
         escreval("são todos diferentes")
      fimse
   fimse
fimprocedimento

inicio
   IBO__VESPA1(A, B, C, D,)
   escreval("valor final de A: ", A)
   escreval("valor final de B: ", B)
   escreval("valor final de C: ", C)
   escreval("valor final de D: ", D)
   
     G: caractere
  escreval("diga o resulado da ultima atualização:", G)
  
fimalgoritmo

