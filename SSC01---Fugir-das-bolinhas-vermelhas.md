## Descrição
Usuário controla a bolinha azul e sistema verifica se encostou na bolinha vermelha.

## Atividades de negócio
* Usuário
  * Controla a bolinha

* Sistema
  * Verifica se encostou em alguma bolinha vermelha
  * Mostra para o usuário
  * Finaliza o jogo

## Diagrama
![Diagrama - Fugir das bolinhas vermelhas](https://github.com/Gui25Reis/Swift-Student-Challenge-2021/blob/main/Files/documentation/flowcharts/Fugir-das-bolinhas-vermelhas.png)

## Fluxos
### Fluxo Principal
<table>
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="3">1. Usuário controla a bolinha azul</td>
        <td>2. Sistema verifica se encostou em alguma bolinha vermelha</td>
    </tr>
    <tr>
        <td>3. Sistema mostra que encostou</td>
    </tr>
    <tr>
        <td>4. Sistema finaliza o jogo</td>
    </tr>
</table>

***
### Fluxos Alternativos
<table>
    <tr>
        <th colspan="2">01 Fluxo alternativo - Não encostou</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="2"></td>
        <td>3. Sistema verifica que não encostou</td>
    </tr>
    <tr>
        <td>4. Sistema atualiza o jogo e mantém</td>
    </tr>
</table>

***
### Resumo

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>SSC01</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Fugir das bolinhas vermelhas</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Usuário</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Usuário controla a bolinha e sistema verifica se encostou na vermelha./td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Fácil</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Jogo já inciado</td>
    </tr>
    <tr>
        <td><b>Pós-condição</b></td>
        <td>Sistema finaliza o jogo</td>
    </tr>
    <tr>
        <td><b>Pontos de Inclusão</b></td>
        <td>Não há</td>
    </tr>
    <tr>
        <td><b>Pontos de Extensão</b></td>
        <td>Não há</td>
    </tr>
</table>

