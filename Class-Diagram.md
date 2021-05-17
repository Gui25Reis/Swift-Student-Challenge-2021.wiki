# GUIA

<table align="center" style="margin: 0px auto;">
    <tr>
        <th colspan="2">GUIA</th>
    </tr>
    <tr>
        <th colspan="2"><a href="https://github.com/Gui25Reis/Swift-Student-Challenge-2021/wiki/Class-Diagram#diagrama">1. Diagrama</a></th>
    </tr>
    <tr>
        <td><b>Diagrama</b></td>
        <td>Relacionamento entra cada uma das classes.</td>
    </tr>
    <tr>
        <th colspan="2"><a href="https://github.com/Gui25Reis/Swift-Student-Challenge-2021/wiki/Class-Diagram#dicion%C3%A1rio">2. Dicionário</a></th>
    </tr>
    <tr>
        <th>Classe</th>
        <th>Objetivo</th>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/Swift-Student-Challenge-2021/wiki/Class-Diagram#classe-particle">Particle</a></td>
        <td>Cria cada partícula usada no programa.</td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/Swift-Student-Challenge-2021/wiki/Class-Diagram#classe-gamescene">GameScene</a></td>
        <td>Cena e toda a lógica do jogo.</td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/Swift-Student-Challenge-2021/wiki/Class-Diagram#classe-gameviewcontroller">GameViewController</a></td>
        <td>Controle da cena.</td>
    </tr>
</table>


# Diagrama
![class-diagram-png](https://github.com/Gui25Reis/Swift-Student-Challenge-2021/blob/main/Files/documentation/class-diagram/class-diagram-%5B1.2.0%5D.png)

# Dicionário
## Classe Particle
**Objetivo:** Cria todas as partículas do jogo.

<table>
    <tr>
        <th colspan="3">Entidade: Particle</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="6">Atributos</td>
        <td>node</td>
        <td>A bolinha em si.</td>
    </tr>
    <tr>
        <td>radius</td>
        <td>Raio da bolinha.</td>
    </tr>
    <tr>
        <td>initialTime</td>
        <td>Momento (em segundos) da criação da bolinha.</td>
    </tr>
    <tr>
        <td>lifeTime</td>
        <td>Quanto tempo está durando/viva. </td>
    </tr>
    <tr>
        <td>specialNode</td>
        <td>Caso seja uma bolinha especial. </td>
    </tr>
    <tr>
        <td>scale</td>
        <td>Escala em relação ao raio.</td>
    </tr>
    <tr>
        <td rowspan="15">Métodos</td>
        <td>getNode()</td>
        <td>Retorna a bolinha (node).</td>
    </tr>
    <tr>
        <td>setPositions()</td>
        <td>Define a posição da bolinha.</td>
    </tr>
    <tr>
        <td>getPositions()</td>
        <td>Retorna a posição da bolinha.</td>
    </tr>
    <tr>
        <td>setSpecialNode()</td>
        <td>Define se é uma bolinha especial (verde).</td>
    </tr>
    <tr>
        <td>isSpecialNode()</td>
        <td>Verifica se é uma bolinha especial (verde).</td>
    </tr>
    <tr>
        <td>setUserColor()</td>
        <td>Define a cor da bolinha do usuário.</td>
    </tr>
    <tr>
        <td>setSpecialColor()</td>
        <td>Define a cor da bolinha especial..</td>
    </tr>
    <tr>
        <td>getRadius()</td>
        <td>Retorna o tamanho do raio da bolinha.</td>
    </tr>
    <tr>
        <td>setInitialTime()</td>
        <td>Define o segundo em que ela nasceu.</td>
    </tr>
    <tr>
        <td>getInitialTime()</td>
        <td>Retorna o segundo em que ela nasceu.</td>
    </tr>
    <tr>
        <td>setLifeTime()</td>
        <td>Define quanto tempo ela está durando ("viva").</td>
    </tr>
    <tr>
        <td>getLifeTime()</td>
        <td>Retorna quanto tempo ela esta durando ("viva").</td>
    </tr>
    <tr>
        <td>isReady()</td>
        <td>Verifica se está pronta para uso.</td>
    </tr>
    <tr>
        <td>setScale()</td>
        <td>Define a escala.</td>
    </tr>
    <tr>
        <td>getScale()</td>
        <td>Retorna a escala.</td>
    </tr>
</table>



## Classe GameScene
Classe filha de [SKScene](https://developer.apple.com/documentation/spritekit/skscene) da biblioteca [SpriteKit](https://developer.apple.com/spritekit/).

**Objetivo:** Criação da cena e toda a lógica e funcionamento do jogo.

<table>
    <tr>
        <th colspan="12">Entidade: GameScene</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="12">Atributos</td>
        <td>allParticles</td>
        <td>Lista com todas as partículas vermelhas.</td>
    </tr>
    <tr>
        <td>specialParticle</td>
        <td>Lista com todas as partículas verdes (especiais).</td>
    </tr>
    <tr>
        <td>userNode</td>
        <td>Partícula que o usuário controla.</td>
    </tr>
    <tr>
        <td>gameOn</td>
        <td>Verifica se o jogo já começou.</td>
    </tr>
    <tr>
        <td>gameStart</td>
        <td>Incialização do jogo.</td>
    </tr>
    <tr>
        <td>lbClock</td>
        <td>Label do cronômetro.</td>
    </tr>
    <tr>
        <td>lbNotification</td>
        <td>Label da notificação de início e final de jogo.</td>
    </tr>
    <tr>
        <td>renderTime</td>
        <td>Tempo de renderização do fps.</td>
    </tr>
    <tr>
        <td>gameTime</td>
        <td>Cronômetro.</td>
    </tr>
    <tr>
        <td>specialTime</td>
        <td>Momento de criação das bolinhas especiais.</td>
    </tr>
    <tr>
        <td>isDragging</td>
        <td>Verifica se está movendo a bolinha do usuário.</td>
    </tr>
    <tr>
        <td>speedNode</td>
        <td>Velocidade das boolinhas vermelhas.</td>
    </tr>
    <tr>
        <td rowspan="9">Métodos</td>
        <td>didMove()</td>
        <td>Configurações de quando a cena é carregada.</td>    
    </tr>
    <tr>
        <td>didChangeSize()</td>
        <td>Configurações da tela.</td>
    </tr>
    <tr>
        <td>update()</td>
        <td>Configuração e ação de cada frame (fps).</td>
    </tr>
    <tr>
        <td>createNode()</td>
        <td>Criação e configuração inicial de uma partícula.</td>
    </tr>
    <tr>
        <td>moveParticles()</td>
        <td>Movimentação das partículas.</td>
    </tr>
    <tr>
        <td>getDistance()</td>
        <td>Cálculo da distância entre dois pontos.</td>
    </tr>
    <tr>
        <td>startDrag()</td>
        <td>Ação de quando clica na tela.</td>
    </tr>
    <tr>
        <td>drag()</td>
        <td>Ação de quando arrasta com o click pressionado.</td>
    </tr>
    <tr>
        <td>drop()</td>
        <td>Ação de quando solta o click.</td>
    </tr>
</table>


## Classe GameViewController
Classe filha de [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller) da biblioteca [UIKit](https://getuikit.com/).

**Objetivo:** Controla a cena.

<table>
    <tr>
        <th colspan="3">Entidade: GameViewController</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="1">Atributos</td>
        <td>scene</td>
        <td>Funcionalidades do jogo e da cena.</td>
    </tr>
    <tr>
        <td rowspan="4">Métodos</td>
        <td>viewDidLoad()</td>
        <td>Configurações de quando a cena é carregada.</td>
    </tr>
    <tr>
        <td>touchesBegan()</td>
        <td>Ação de quando clica na tela.</td>
    </tr>
    <tr>
        <td>touchesMoved()</td>
        <td>Ação de quando arrasta na tela.</td>
    </tr>
    <tr>
        <td>touchesEnded()</td>
        <td>Ação de quando para de clicar na tela.</td>
    </tr>
</table>