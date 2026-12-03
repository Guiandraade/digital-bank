# ADR-0002: Banco de dados

- **Status:** Aceita
- **Data:** 2026-12-03 · **Issue:** #7

## Contexto
O sistema movimenta dinheiro: as informações precisam ser guardadas sem se perder, e uma
operação que falha não pode ficar pela metade. Restrição: quero aprofundar a stack que uso
no trabalho (ver ADR-0001).

## Opções consideradas
1. **SQL Server**: já domino e uso no trabalho; transações ACID. Contra: imagem Docker
   pesada (exige pelo menos 2 GB de RAM).
2. **PostgreSQL**: gratuito, imagem leve, comum em nuvem. Contra: seria uma ferramenta
   nova, e isso divide o foco do estudo.

## Decisão
SQL Server, porque é o banco que uso no trabalho e quero aprofundar.

## Consequências
- O que aprender aqui serve direto no trabalho.
- O ambiente local exige mais memória (o container do banco precisa de pelo menos 2 GB de RAM).

## Quando revisar
Se o objetivo do estudo mudar e deixar de ser aprofundar a stack do trabalho.